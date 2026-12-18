# Session cookie overrides the Authorization header and allows cross-site requests

## Risk to you

If your users log in to the Trino Gateway web UI with OAuth 2.0, a website they visit can submit a request to Trino Gateway with their session. With the `ADMIN` role, that request can add a Trino cluster or change an existing one, including the URL that queries are routed to. A cluster changed this way can point to a server of the attacker, which then receives the routed queries with the credentials that clients send. Upgrade to Trino Gateway 23 or later.

## What we found

The web UI keeps the OAuth 2.0 session token in a `token` cookie. The cookie had no `SameSite` attribute, and Trino Gateway has no other protection against cross-site requests. A cross-site form submission reached the endpoints that accept a content type other than `application/json`, which add, change, activate, and deactivate Trino clusters.

The cookie also took precedence over the `Authorization` header, with every authentication type. A request with both was authenticated as the user of the cookie. Requests routed to Trino clusters do not use the cookie and are not affected.

Trino Gateway 23 sets `SameSite=Lax` on the session cookie, and the `Authorization` header takes precedence over the cookie.

## Discovery and disclosure

Chainguard's vulnerability hunting harness found the issue in hunts on Trino Gateway 22 by Manfred Moser in late October and early November 2026. The findings went to the Trino Gateway maintainers in a private report in mid-November.

Trino Gateway 23 shipped the fix on December 14, 2026, and the project published its advisory the same day. All releases before Trino Gateway 23 are affected, starting with the first release, Trino Gateway 3. The advisory credits Manfred Moser as finder.

The blog posts cover the other findings and the hardening work from the same hunt.

[OSV record](GHSA-8g9x-j7h6-q74h.json) · [Trino Gateway advisory](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-8g9x-j7h6-q74h) · [Upstream PR #1377](https://github.com/trinodb/trino-gateway/pull/1377) · [Upstream PR #1451](https://github.com/trinodb/trino-gateway/pull/1451) · [Trino Gateway 23 release notes](https://trinodb.github.io/trino-gateway/release-notes/#23) · [Trino blog post](https://trino.io/blog/2026/12/16/trino-gateway-23) · [Chainguard write-up](https://www.chainguard.dev/unchained/this-shit-is-hard-finding-and-fixing-vulnerabilities-with-frontier-ai) · [LinkedIn post](https://lnkd.in/p/g57WAYXX)
