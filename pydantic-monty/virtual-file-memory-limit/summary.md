# Unbounded virtual file memory

## Risk to you

If you expose writable in-memory files to untrusted Monty code, the sandbox's memory limit does not bound all of the host memory those files can consume on affected versions. Host memory exhaustion can take your service offline. Upgrade to Monty 1.5.0 or later for a shared byte limit on virtual file contents.

## What we found

Sandboxed code with access to writable virtual files could exhaust host memory even when the sandbox had a memory limit. That could make the host service unavailable. Chainguard rated the finding High. Monty 1.5.0 added a shared byte limit for in-memory file contents.

## When and how

Chainguard Harness recorded this on September 25, 2026, at 22:40 UTC. Harness traced virtual file writes to memory retained by the Python host.

## Where in the code

`OSAccess._write_file()` and the append path in `crates/monty-python/python/pydantic_monty/os_access.py`.

[x_CGP-e5b545ba](x_CGP-e5b545ba.json) · [Upstream PR #1188](https://github.com/pydantic/monty/pull/1188) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
