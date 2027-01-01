# Contributing to Blood-Libs

Every repository in `Blood-Libs` is an independent, clean-room port written in pure Blood (`v0.0.26`) with zero `unsafe` and zero runtime capabilities (`caps: []`).

## Quality Gates

Before opening a pull request on any library repository, run all four CI checks with `BLOOD_DB` and `BLOOD_PKG_CACHE` pointing outside the checkout:

```sh
export BLOOD_DB=/tmp/blood-db
export BLOOD_PKG_CACHE=/tmp/blood-pkg-cache

blood check
blood test --engine vm
blood test --engine native
blood lint
```

Purity rules enforced in CI:
- `package.blood` must declare `caps: []`.
- Zero `std.Unsafe` and zero `extern service` in `.blood` files.
- Core modules must compile cleanly to freestanding `wasm32-unknown-unknown` with `0` host imports.
- Zero compiler lint findings.

## Benchmarks

If your change affects runtime performance, binary size, or WASM32 output, reproduce the library's benchmark in [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) and attach the FNV-1a parity checksum output alongside before/after numbers (15 ABBA native samples, 21 WASM samples).

## Clean-Room & Licensing

- Keep `LICENSE` and `NOTICE.md` accurate, recording the exact upstream repository, version, and commit SHA studied.
- Never copy GPL/AGPL code into MIT or Apache-2.0 repositories.
- Match the repository's existing license (`MIT`, `Apache-2.0`, or `Unlicense`).

## Suggesting a New Library

Use the [Library Request](ISSUE_TEMPLATE/library_request.yml) issue template and include the upstream reference, target specification or RFC, and why a freestanding `caps: []` Blood port is useful.
