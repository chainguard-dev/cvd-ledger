# Host memory growth during namedtuple decoding

## Risk to you

If your Python host decodes namedtuples returned by untrusted Monty code, the host can allocate memory outside the sandbox budget. If that memory is exhausted, requests sharing the host process can fail. Upgrade to Monty 1.7.0 or later.

## What we found

Monty’s Python host decoder allocated a separate Python class for each distinct namedtuple type it decoded. The allocations occurred outside the sandbox’s memory budget and could exhaust host memory. Monty 1.7.0 uses a shared `MontyNamedTuple` class.

## When and how

Chainguard Harness recorded this on September 25, 2026, at 22:29 UTC. Harness followed sandbox results into the Python host decoder.

## Where in the code

`DecodedArena` in `crates/monty-proto/src/python/decode.rs`.

[x_CGP-163f72d4](x_CGP-163f72d4.json) · [Upstream PR #1308](https://github.com/pydantic/monty/pull/1308) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
