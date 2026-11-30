# Review guide: request_id / server_request_id (inference-perf #685, PR #1022)

This branch exists only for review. It is the PR code plus this `review/` directory,
which is never pushed to the PR branch.

## What is under review

| Commit | Content |
|---|---|
| `ec9e3ca` | Send a client-generated request ID and report it per request |
| `5750e76` | Report the server's own request ID per request |
| last commit on this branch | this `review/` directory only, not part of the PR |

- Base: kubernetes-sigs/inference-perf `main` at `1df61c1`.
- The PR (#1022) currently shows `ff2d074`. Since then, after the first external review
  (`review/request-id`, `7a1f22f`):
  - The three server-ID helpers moved below `_strip_embeddings_vectors`, and
    `_iter_response_objects` returns early instead of using `try/except/else`.
  - SSE events are split off lazily, so finding an ID in the first event no longer
    splits the whole body. This is about 4x faster for a 1000-event stream.
  - `RecursionError` is caught alongside `ValueError`, so a body nested too deeply for
    the JSON parser no longer escapes `process_request` and drops the metric.
  - The shared `mock_client` fixture sets `request_id_header_key`, as #1026 and #1085 did
    for their fields, and the repeated per-test lines were removed.
  - The multi-line SSE cases now use a usage event without an id, so they can only pass
    by joining the data lines.
  - New tests cover a configured header name, a JSON body that is not an object, and
    deeply nested JSON, both unary and streamed.
  - `docs/config.md` lists the field, and `docs/reports.md` is clarified.
- After the second external review (`review/request-id-v2`, `7687c61`): rebased onto
  `1df61c1`, and comments, docstrings, docs and the PR body were shortened to match the
  surrounding code and recent merged PRs. The code is unchanged (identical ASTs once
  docstrings are dropped).
- Files: `inference_perf/apis/base.py`, `inference_perf/client/modelserver/openai_client.py`,
  `inference_perf/config/apis/config.py`, `inference_perf/reportgen/base.py`,
  `docs/reports.md`, `docs/config.md`, `docs/cli_flags.md` (generated), and the tests
  `tests/required/client/modelserver/test_openai_client.py`,
  `tests/required/integration/test_server_request_id.py` and
  `tests/required/reportgen/test_per_request_fields.py`.

## How to get the diff

```bash
git remote add upstream https://github.com/kubernetes-sigs/inference-perf.git   # if missing
git fetch upstream
git diff --stat 1df61c1..5750e76
git show ec9e3ca
git show 5750e76
```

Web compare once this branch is on the fork:
https://github.com/kubernetes-sigs/inference-perf/compare/1df61c1...cheliu754:inference-perf:review/request-id-v3

## Project rules to check against (AGENTS.md)

- Match the surrounding style: naming, comment density and idioms of the file being edited.
- No new `Any`, `cast`, `# type: ignore` or mypy overrides. `pdm run validate` counts them.
- No existing test edited or deleted.
- Every test has a 1-3 line `#` comment directly above the `def`, giving concrete inputs and outputs.
- Changes stay engine-agnostic. `docs/cli_flags.md` is regenerated, not edited by hand.
- PR body: `Fixes #N`, then old behavior, new behavior, `Changes:` bullets, under 600 words.

## Questions for the reviewer

1. Is the code correct? Check retries, timeouts, broken streams, in-band errors, the
   embeddings body strip, and IDs set through `api.headers` or the data's headers.
2. Does `_iter_response_objects` split SSE the way `_SSEStreamParser`
   (`inference_perf/apis/streaming_parser.py`) does? That means CR/CRLF line endings,
   an optional space after `data:`, multi-line data, and comments or other fields
   between data lines.
3. Does the code read like the rest of `openai_client.py`, and is anything over- or
   under-split?
4. Is each new test needed, and is any condition untested?
5. Is `review/PR_BODY.md` accurate against the code, and is it about as long and as
   detailed as recent merged PRs (#1107, #1109, #1111, #1120)?

## Already run (at `5750e76`)

- `pdm run validate`: pass. Type-escape counts are unchanged against main.
- `pdm run test`: 4803 passed, 26 skipped.
- `pdm run test:e2e` with llm-d-inference-sim v1.0.0 on `5b2bf85` (same code as
  `5750e76`, only comments differ): 166 passed, 45 skipped. `test_forkserver_mp` fails
  twice, as it does on main on this machine.

## Known, intentionally out of scope

- SGLang `/generate` reports its ID under `meta_info.id`, which is not read.
- Anthropic's `request-id` response header and the `request_id` in its error bodies are
  not read. The maintainer called this moot in the #686 review.
- Putting either ID on the OTEL span is left as a follow-up.
- CI's mutation job is advisory since #1023 and may run past its budget, as on #859.
