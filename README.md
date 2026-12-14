# cvd-ledger

This ledger publishes selected findings from Chainguard's own security research in open source and third-party software after coordinated disclosure. Chainguard may have reviewed projects or versions that do not appear here.

Each entry is a finding that is already public and has a shipped fix. It contains the full research report, with only private details redacted, and the dates that show when we found and reported it.

## Scope

This ledger holds **Chainguard's own research findings** only.

It does not contain:

- Customer scan findings, which are confidential.
- Findings submitted by Athena members. See [chainguard-dev/athena](https://github.com/chainguard-dev/athena) for Athena's public disclosures.

Every disclosure is subject to Chainguard's [Coordinated Vulnerability Handling Policy](https://www.chainguard.dev/legal/coordinated-vulnerability-handling-policy).

## Publishing guidelines

An entry is added only when all of these are true:

1. The finding comes from Chainguard's own research.
2. The vulnerability is public and the upstream project has shipped a fix.
3. Chainguard Product Security has reviewed the full report and approved any redactions.

## What each entry contains

### Summary

Two to three sentences at the top: what the bug is, who is affected, and what to upgrade to.

### Metadata

| Field | Meaning |
|---|---|
| Project | The affected open source or third-party project. |
| Affected versions | The version range the vulnerability affects. |
| CVE | The CVE ID, if one has been assigned. |
| GHSA | The GitHub Security Advisory ID, if one exists. |
| CGP | The Chainguard identifier for the finding. |
| Severity | The rating and the CVSS vector string, with the CVSS version named. |
| Discovery method | The model and research tooling used at the time of discovery. |
| Discovery status | `First reporter` or `Independently found`. See [Discovery status and credit](#discovery-status-and-credit). |
| Chainguard image | A link to the matching image in the [Chainguard Containers directory](https://images.chainguard.dev/), where one exists. |

### Dates

Each entry records four dates:

| Date | Meaning |
|---|---|
| Found | When our research identified the vulnerability. |
| Reported | When we reported it to the upstream maintainers. |
| Upstream disclosed | When the upstream project published the vulnerability. |
| Fix shipped | When the upstream project released a version that contains the fix. |

### Report

The full research report, kept as close as possible to its original form, with only details that must stay private redacted:

- **Root cause:** the defect in the code and why it is exploitable.
- **Attack path:** what an attacker needs and how they reach the vulnerable code.
- **Reproduction steps:** how to confirm the vulnerability on an affected version.
- **Fix:** what the upstream fix changes.

### Links

Links to the upstream advisory, the fix commit, and any Chainguard blog post about the finding. Entries point to these sources rather than copying proof-of-concept code into this repository.

## Discovery status and credit

Other researchers sometimes report the same vulnerability before we do. When that happens:

- The entry is marked `Independently found`.
- The original finder is credited by name.
- The entry shows only our own dates. It does not claim first discovery.

When we were the first to report a finding, the entry is marked `First reporter`.

## Layout

```
findings/
  CGP-<id>/
    README.md
  ...
```

Each finding has its own directory under `findings/`, named by its Chainguard identifier (CGP). The entry is the directory's `README.md`, so GitHub shows it when you open the directory.

## Reporting a vulnerability

To report a vulnerability in a Chainguard product, follow the [Coordinated Vulnerability Handling Policy](https://www.chainguard.dev/legal/coordinated-vulnerability-handling-policy). Do not put vulnerability details in an issue or pull request on this repository.

## Corrections

If an entry is wrong, for example a missing credit, a wrong version range or a broken link, email [security@chainguard.dev](mailto:security@chainguard.dev) with the CGP identifier and the correction.

## Learn more

- [Chainguard](https://www.chainguard.dev/)
- [Coordinated Vulnerability Handling Policy](https://www.chainguard.dev/legal/coordinated-vulnerability-handling-policy)
- [Athena public vulnerability disclosures](https://github.com/chainguard-dev/athena)
