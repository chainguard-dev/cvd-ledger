# Directory creation bypasses the mount budget

## Risk to you

If your sandbox gives untrusted code access to a writable mount, a configured write budget can still leave directory creation unmetered on affected versions. Excess directory creation can consume filesystem resources and disrupt other workloads on the same filesystem. Upgrade to Monty 1.5.0 or later.

## What we found

When a mount had a write budget configured, Monty charged file writes against it but allowed new directories to consume filesystem resources outside that budget. Monty 1.5.0 checks the budget before creating directories and charges for each directory created.

## When and how

Chainguard Harness recorded this on September 26, 2026, at 00:33 UTC. Harness found the issue while testing sandbox resource limits.

## Where in the code

Directory creation and write-budget accounting for writable mounts.

[x_CGP-e1e4b4f8](x_CGP-e1e4b4f8.json) · [Upstream PR #1187](https://github.com/pydantic/monty/pull/1187) · [Chainguard write-up](https://www.chainguard.dev/unchained/inside-pydantic-montys-1-5-0-1-7-0-releases-14-hardening-fixes-from-chainguards-frontier-harness)
