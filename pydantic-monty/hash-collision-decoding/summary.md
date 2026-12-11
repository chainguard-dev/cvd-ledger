# Hash collisions stall host decoding

## What we found

Decoding sandboxed dictionaries or sets could take disproportionately long when their keys collided in the host runtime. In Python, this could hold the global interpreter lock and delay other work in the host process. Monty 1.7.0 limits the work spent resolving collisions.

## When and how

Chainguard Harness recorded this on September 25, 2026, at 22:09 UTC. Harness traced host container decoding and measured its effect on responsiveness.

## Where in the code

Host-side dictionary and set decoding, including `crates/monty-proto/src/python/decode.rs`.

[x_CGP-34a47568](x_CGP-34a47568.json) · [Upstream PR #1309](https://github.com/pydantic/monty/pull/1309) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
