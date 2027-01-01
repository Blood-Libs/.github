# Security Policy

## Scope

`Blood-Libs` hosts independent pure-Blood (`caps: []`, `0 unsafe`) libraries targeting **Blood `v0.0.26`**.

> **Upstream pre-alpha notice:** The [Blood language compiler](https://github.com/anomalyco/blood) is early pre-alpha software with documented gaps in its ownership checker. Do not assume formal security guarantees beyond what upstream Blood documents in its own `SECURITY.md`.

## Cryptography & Parsing Caveats

- Cryptographic ports (e.g., `blake3`, `sha3`, `blake2`, `aes-gcm-siv`, `aes-kw`, `chacha20poly1305`, `paseto`, `bcrypt`, `scrypt`) are validated against official spec test vectors and FNV-1a parity harnesses, but have **not** undergone independent third-party security audits.
- Before using any library in production with sensitive keys or untrusted input, review its `README.md` Known Limitations section and verify constant-time behavior on your target CPU/LLVM version.

## Reporting a Vulnerability

Please do **not** open a public issue for security vulnerabilities (DoS/panic on crafted input, parser bounds bypass, integer overflow, memory safety bug, or cryptographic flaw).

Report privately via:
- GitHub Private Vulnerability Reporting on the affected repository (`Security` tab -> `Report a vulnerability`), or
- Email: `bloodlibs@nerdofertas.com` with the repository name, tag/commit SHA, minimal reproducer input, and impact summary.

Include a Blood compiler version (`blood --version`) and whether the bug reproduces on `--engine vm`, `--engine native`, or `wasm32-unknown-unknown`.
