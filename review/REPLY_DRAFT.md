# Draft reply on kubernetes-sigs/inference-perf#1022 (not posted)

To Bslabe123, after the rebased branch is pushed:

```
Rebased onto main. I also made reading the server ID more robust: it now follows the same SSE rules as the response parser, so a valid stream with CR line endings, multi-line data or comments between data lines no longer loses it. New integration tests run the real client through those cases and the four replay paths from the #686 review, and the description is updated to match. The workflows on the new head need approval to run.
```
