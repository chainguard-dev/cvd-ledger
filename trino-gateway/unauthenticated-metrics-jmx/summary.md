# Metrics and JMX endpoints are readable without authentication

## Risk to you

If you run Trino Gateway with authentication configured, anyone who can reach it can still read its metrics and JMX endpoints. They expose the JVM command line and system properties, file system paths, internal addresses, thread dumps, and the names and health of your Trino clusters. This information helps an attacker plan further attacks. Upgrade to Trino Gateway 23 or later, and add credentials to your monitoring systems.

## What we found

Trino Gateway served the metrics endpoint `/metrics` and the JMX endpoints under `/v1/jmx` without authentication. The endpoints are read-only, and no credentials were found in their output in a default deployment. The same applied to resources of custom modules without a `@RolesAllowed` annotation.

Trino Gateway 23 requires a user with the `ADMIN` or `API` role for these endpoints when authentication is configured. This is a breaking change for monitoring systems such as Prometheus, which need the credentials of such a user.

## Discovery and disclosure

Chainguard's vulnerability hunting harness found the issue in hunts on Trino Gateway 22 by Manfred Moser in late October and early November 2026. The findings went to the Trino Gateway maintainers in a private report in mid-November.

Trino Gateway 23 shipped the fix on December 14, 2026, and the project published its advisory the same day. All releases before Trino Gateway 23 are listed as affected, and the earliest affected release was not determined. The advisory credits Manfred Moser as finder.

The blog posts cover the other findings and the hardening work from the same hunt.

[OSV record](GHSA-h9wx-w47w-c6fv.json) · [Trino Gateway advisory](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-h9wx-w47w-c6fv) · [Upstream PR #1450](https://github.com/trinodb/trino-gateway/pull/1450) · [Trino Gateway 23 release notes](https://trinodb.github.io/trino-gateway/release-notes/#23) · [Monitoring documentation](https://trinodb.github.io/trino-gateway/operation/#monitoring) · [Trino blog post](https://trino.io/blog/2026/12/16/trino-gateway-23) · [Chainguard write-up](https://www.chainguard.dev/unchained/this-shit-is-hard-finding-and-fixing-vulnerabilities-with-frontier-ai) · [LinkedIn post](https://lnkd.in/p/g57WAYXX)
