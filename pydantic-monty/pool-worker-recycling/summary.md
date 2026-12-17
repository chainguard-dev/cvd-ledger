# Pool workers lack a default recycling limit

## Risk to you

If you run a long-lived Monty worker pool and a worker leaks memory or other resources, older defaults let the same worker keep serving requests as the leak accumulates. That can degrade service over time. Monty 1.5.0 or later recycles workers after 1,000 checkouts by default, which limits resource buildup across successive checkouts.

## What we found

By default, Monty workers could serve checkouts for the entire lifetime of a pool. A slow leak could accumulate in the same worker. Monty 1.5.0 defaults to recycling workers after 1,000 checkouts as a defense-in-depth measure.

## When and how

Chainguard Harness recorded this on September 26, 2026, at 01:16 UTC. Harness identified the gap while reviewing the worker pool.

## Where in the code

Default checkout limit in `monty-pool` and the Python and JavaScript pool configuration.

[x_CGP-250c3fa9](x_CGP-250c3fa9.json) · [Upstream PR #1189](https://github.com/pydantic/monty/pull/1189) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
