# Form login sessions never expire

## Risk to you

If you use form authentication with Trino Gateway, including LDAP, a session token that leaks stays valid indefinitely. It keeps working after logout and after a password change. A token can leak from a shared computer, a browser profile, or a log. Upgrade to Trino Gateway 23 or later. Users have to log in again after the upgrade.

## What we found

The session token that Trino Gateway issued at login had no expiration, and every login of a user returned the same token. The only way to invalidate it was to replace the key pair that Trino Gateway uses to sign the tokens. With OAuth 2.0 authentication, the token arrives in a session cookie, and logout did not clear it.

Trino Gateway 23 adds an issue time and an expiration to form login tokens. The new `authentication.form.sessionTimeout` property sets the expiration, 30 minutes by default. Tokens without an expiration are rejected, and logout clears the session cookie.

## Discovery and disclosure

Chainguard's vulnerability hunting harness found the issue in hunts on Trino Gateway 22 by Manfred Moser in late October and early November 2026. The findings went to the Trino Gateway maintainers in a private report in mid-November.

Trino Gateway 23 shipped the fix on December 14, 2026, and the project published its advisory the same day. All releases before Trino Gateway 23 are affected, starting with the first release, Trino Gateway 3. The advisory credits Manfred Moser as finder, and Sugata Ghosh for developing the session timeout.

The blog posts cover the other findings and the hardening work from the same hunt.

[OSV record](GHSA-6q26-x7jg-7f5v.json) · [Trino Gateway advisory](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-6q26-x7jg-7f5v) · [Upstream PR #718](https://github.com/trinodb/trino-gateway/pull/718) · [Upstream PR #1443](https://github.com/trinodb/trino-gateway/pull/1443) · [Trino Gateway 23 release notes](https://trinodb.github.io/trino-gateway/release-notes/#23) · [Form authentication documentation](https://trinodb.github.io/trino-gateway/security/#formbasic-authentication) · [Trino blog post](https://trino.io/blog/2026/12/16/trino-gateway-23) · [Chainguard write-up](https://www.chainguard.dev/unchained/this-shit-is-hard-finding-and-fixing-vulnerabilities-with-frontier-ai) · [LinkedIn post](https://lnkd.in/p/g57WAYXX)
