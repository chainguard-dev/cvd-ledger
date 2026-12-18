# Unauthenticated request can exhaust the Trino Gateway heap

## Risk to you

If you run Trino Gateway where untrusted clients can reach it, a single request to the statement endpoint can exhaust its heap memory. With the JVM option `-XX:+ExitOnOutOfMemoryError`, Trino Gateway exits, and the Trino clusters behind it are unreachable until it restarts. Rate limiting does not help, since one request is enough. Upgrade to Trino Gateway 23 or later.

## What we found

The statement endpoint `/v1/statement` does not use Trino Gateway authentication, and two kinds of request body exhausted the heap. A compressed body was decompressed and buffered in full before its size was checked, so a small body could expand to several gigabytes. A statement with deeply nested expressions used memory that grows with the nesting depth when the request analyzer is switched on.

Trino Gateway 23 rejects request bodies larger than `proxyRequestConfiguration.requestSize`, 4MB by default, measured after decompression. The request analyzer skips statements nested more than 1,000 levels deep. The new limit is a breaking change for clients that send statements larger than 4MB.

## Discovery and disclosure

Chainguard's vulnerability hunting harness found the issue in a follow-up run on Trino Gateway 22 by Dan Lorenc, in a lab with several Trino clusters. That run built on the hunts by Manfred Moser in late October and early November 2026. The findings went to the Trino Gateway maintainers in a private report in mid-November.

Trino Gateway 23 shipped the fix on December 14, 2026, and the project published its advisory the same day. All releases before Trino Gateway 23 are listed as affected, and the earliest affected release was not determined. The advisory credits Manfred Moser and Dan Lorenc as finders.

The blog posts cover the other findings and the hardening work from the same hunt.

[OSV record](GHSA-rh72-hm43-2hjw.json) · [Trino Gateway advisory](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-rh72-hm43-2hjw) · [Upstream PR #1441](https://github.com/trinodb/trino-gateway/pull/1441) · [Trino Gateway 23 release notes](https://trinodb.github.io/trino-gateway/release-notes/#23) · [Request size documentation](https://trinodb.github.io/trino-gateway/installation/#configure-the-maximum-request-size) · [Trino blog post](https://trino.io/blog/2026/12/16/trino-gateway-23) · [Chainguard write-up](https://www.chainguard.dev/unchained/this-shit-is-hard-finding-and-fixing-vulnerabilities-with-frontier-ai) · [LinkedIn post](https://lnkd.in/p/g57WAYXX)
