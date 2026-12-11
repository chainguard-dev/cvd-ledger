# Result conversion exposes host exceptions

## What we found

A sandbox result the Python host could not convert could raise a raw host exception, exposing a traceback and bypassing handlers for `MontyError`. Monty 1.5.0 reports conversion failures through `MontyRuntimeError`, so callers can handle them through Monty’s normal error interface.

## When and how

Chainguard Harness recorded this on September 25, 2026, at 22:52 UTC. Harness found the issue while testing Python result conversion.

## Where in the code

Python result conversion in `feed_run` and `MontyComplete.output`.

[x_CGP-abc8b171](x_CGP-abc8b171.json) · [Upstream PR #1191](https://github.com/pydantic/monty/pull/1191) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
