# Empty paths resolve to the working directory

## Risk to you

If your application exposes mounted filesystems or host filesystem callbacks to sandboxed code, an empty path can be treated as the working directory. A filesystem operation can then reach a location the caller did not intend. Upgrade to Monty 1.5.0 or later.

## What we found

An empty string passed to a filesystem operation could reach a mount or host callback and be interpreted as the working directory. This could direct an operation at an unintended location. Monty 1.5.0 handles empty paths inside the sandbox using CPython’s filesystem semantics.

## When and how

Chainguard Harness recorded this on September 25, 2026, at 22:56 UTC. Harness found the issue while testing filesystem calls.

## Where in the code

VM path dispatch before mount resolution or calls to the host’s OS callback.

[x_CGP-a4727a16](x_CGP-a4727a16.json) · [Upstream PR #1190](https://github.com/pydantic/monty/pull/1190) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
