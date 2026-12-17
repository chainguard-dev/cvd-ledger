# Sigstore accepts small-order Ed25519 keys

## Risk to you

If you rely on affected Sigstore components to verify artifacts or attestations, an attacker who briefly gained access to a trusted signing identity could produce signatures that still verify after the signing certificate expires. Update the issuers, logs, and verifiers you run to the fixed releases in the coordinated disclosure, including Fulcio 1.10.2, Rekor Tiles 2.4.6, sigstore-go 1.4.1, Cosign 3.1.6, sigstore-verify 0.17.0, or sigstore-python 4.6.0 as applicable.

## What we found

A gap in Ed25519 public-key validation, combined with how verifiers associated timestamps with signatures, weakened the guarantees of short-lived certificates. Chainguard traced the issue from Rust's `validate_raw_public_key` to the Go stack's `cryptoutils.ValidatePubKey`. The coordinated patches cover the same finding across Go, Rust, and Python.

## Discovery and disclosure

Chainguard's vulnerability harness found the issue on November 21, 2026. The first coordinated fixes shipped on November 22, and Fulcio published its advisory on December 2.

[OSV record](x_CGP-baddie-6690085b.json) · [Fulcio advisory](https://github.com/sigstore/fulcio/security/advisories/GHSA-2j42-fv92-333f) · [Go validation fix](https://github.com/sigstore/sigstore/commit/7ad6530c37d9ee23993421420cbcca659ecc9d45) · [Rust verification fix](https://github.com/sigstore/sigstore-rust/commit/8dbef15cabf52a7eaa173bd5673efe2f2a2a0bff) · [Python verification fix](https://github.com/sigstore/sigstore-python/commit/58ce4af6641570b05e450452444fe9895f635cbc) · [Python follow-up](https://github.com/sigstore/sigstore-python/commit/0d6398c5998993f12843d4b81591c262dd860c1f) · [Chainguard write-up](https://www.chainguard.dev/unchained/no-not-rsa-2048-the-small-order-ed25519-bug-that-made-sigstore-certificates-last-forever)
