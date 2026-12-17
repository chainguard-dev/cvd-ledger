# Java4Shell in the OpenJDK Base64 decoder

## Risk to you

If your Java application decodes untrusted Base64 on an affected x86-64 system with AVX-512 VBMI, malformed input can crash the JVM, expose process memory, or allow code execution. Install your JDK vendor's November 2026 security update or a later fixed build. The fixed OpenJDK releases include 17.0.21.1, 21.0.13.1, 25.0.5.1, and 27.0.1.1.

## What we found

The optimized Base64 decoder can write past the end of its output buffer while processing malformed input. The affected routine is HotSpot's `base64_decodeBlock` stub in `src/hotspot/cpu/x86/stubGenerator_x86_64.cpp`.

## Discovery and disclosure

Chainguard's vulnerability harness independently found the bug on November 13, 2026, and Chainguard reported it to Oracle. Albert Yang proposed an earlier public fix, and Quang Luong of Calif independently identified and reported the issue before Chainguard. Oracle credits them, Chainguard, and Hyunwoo Kim. Oracle disclosed the CVE and shipped its security update on November 17, 2026.

[OSV record](x_CGP-baddie-e222231b.json) · [Oracle advisory](https://www.oracle.com/security-alerts/cspunov2026.html) · [OpenJDK fix commit](https://github.com/openjdk/jdk/commit/5177a70b385c16f26ede191fdac7aaba0bed0f8b) · [Earlier OpenJDK report](https://github.com/openjdk/jdk/pull/32781) · [Chainguard write-up](https://www.chainguard.dev/unchained/java4shell-how-a-malformed-base64-string-breaks-the-jvm-on-avx-512)
