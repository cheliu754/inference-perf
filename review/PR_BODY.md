Fixes #685

**Old behavior.** Per-request entries carry no request identifier, so a request can be matched to server logs only by timestamp, and a request that timed out or never got a response has nothing to match on.

**New behavior.** Every request sends a client-generated ID under `api.request_id_header_key` (default `x-request-id`, which vLLM builds its own request ID from) and reports it as `request_id`, with or without a response. When the server reports an ID of its own, the entry also carries it as `server_request_id`. Both are top-level fields next to `session_id`, so they are written with `info` off.

Changes:
- `api.request_id_header_key`; an empty string sends no ID. The ID is generated once before the attempt loop, so retries reuse it, and an ID already set in `api.headers` or the data's headers is kept.
- `server_request_id` is the response body's top-level `id` (`message.id` for Anthropic's `message_start`), else the `x-request-id` response header. A streamed body is parsed one event at a time, by the rules `_SSEStreamParser` follows, until the first event with an ID. A body nested too deeply for the JSON parser counts as having no ID, so the request is still recorded. It is read once in `process_request`, so every API type and the replay datagen get it without parser changes. A numeric ID is kept as a string; a bool or blank one counts as none, per the #686 review.
- `RequestLifecycleMetric.request_id` and `server_request_id`, written by `build_per_request_lifecycle_entry` when set.
- `docs/reports.md`, `docs/config.md` and the generated `docs/cli_flags.md` row.
- 22 client tests, 4 SSE integration tests and 4 report tests. No existing test changed; the shared `mock_client` fixture sets the new field's default, as #1026 and #1085 did for theirs.

`x-request-id` is now sent by default. `MockModelServerClient` sends no request, so it reports neither field.

Not here: the IDs on the OTEL span (a follow-up from the #686 review), and SGLang `/generate`'s `meta_info.id`.

Testing at 7687c61:
- `pdm run validate` passes with no rise in type escapes; `pdm run test`: 4796 passed, 26 skipped.
- `pdm run test:e2e` with llm-d-inference-sim v1.0.0 on the previous base: 164 passed, 45 skipped; `test_forkserver_mp` fails on main too, and one replay test failed once under parallel load and passes on rerun.
- Against llm-d-inference-sim, streamed and not, every entry had both IDs; with `--enable-request-id-headers` the server ID contains `request_id`.

CI's mutation job is advisory since #1023 and may run past its budget here, as on #859, which also changes `process_request`.
