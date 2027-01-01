<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/hero-org-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/hero-org-light.svg">
    <img alt="Blood-Libs: Independent, capability-free, zero-unsafe libraries for Blood" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/hero-org-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/suite-v0330.svg" alt="Suite v0.33.0">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 host imports">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/tests-12050.svg" alt="12,050 LLVM tests passing">
  <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit-apache.svg" alt="MIT / Apache-2.0">
  <a href="https://nerdofertas.com/sobre"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a>
</p>

<p align="center">
  <a href="https://github.com/Blood-Libs/.github/blob/main/CATALOG.md"><strong>Full Directory (347)</strong></a> ·
  <a href="https://github.com/Blood-Libs/benchmarks">Benchmarks vs Rust</a> ·
  <a href="https://github.com/Blood-Libs/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/Blood-Libs/.github/blob/main/SECURITY.md">Security</a> ·
  <a href="https://github.com/Blood-Libs/.github/blob/main/SUPPORT.md">Support</a>
</p>

---

Independent, clean-room ports of foundational open-source libraries for the [Blood](https://github.com/anomalyco/blood) programming language. Every package ships with zero runtime capabilities (`caps: []`), zero `unsafe`, zero `extern service`, CI tests on both the BIR VM and native LLVM x86_64, and freestanding `wasm32-unknown-unknown` compilation with zero host imports.

> **Pre-alpha note:** Upstream Blood (`v0.0.26`) is early pre-alpha software with documented ownership-checker gaps. Cryptographic ports pass official test vectors but have not undergone independent third-party security audits. See [`SECURITY.md`](https://github.com/Blood-Libs/.github/blob/main/SECURITY.md).

## Benchmarks at a Glance (All 340 Benchmarked Libraries)

Measured against upstream Rust `1.101` crates on AMD Ryzen 9 9950X3D (Ubuntu 24.04 Docker, Clang 18, `wasm-opt 108`, Node v22 V8) with FNV-1a 64-bit output parity gates and zero cherry-picking. Full tables, caveats, and Docker harness live in [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

| Metric | Blood `v0.0.26` vs Rust `1.101` | Geometric Mean |
|---|---|---|
| **Native x86_64 speed** | Blood wins **315/340** (Rust 25) | **2.52× faster** |
| **Freestanding WASM32** | Blood **340/340** vs Rust 302/340 | 38 Rust crates need `wasm-bindgen` |
| **WASM32 speed (302 pairs)** | Blood wins **277/302** (Rust 25) | **2.41× faster** |
| **WASM32 `Oz` gzip size** | Blood smaller on **279/302** | **-60.1%** (257/302 faster & smaller) |
| **Native ELF / Peak RSS** | Smaller ELF **336/340**, lower RSS **330/340** | **-56.9% ELF**, **-27.0% RSS** |
| **Cold native build time** | Blood faster on **320/340** | **2.73× faster** than `rustc` |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/chart-native-dist-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/chart-native-dist-light.svg">
    <img alt="Native x86_64 speed distribution across 340 libraries: Blood 315 wins, Rust 25 wins" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/chart-native-dist-light.svg" width="100%">
  </picture>
</p>

## Quick Install

Use `blood pkg add` with the GitHub coordinates and release tag. For repositories whose name contains hyphens, pass `--name` with underscores:

```sh
blood pkg add github:Blood-Libs/minijinja@v0.2.0
blood pkg add github:Blood-Libs/mail-parser@v0.2.4 --name mail_parser
```

Blood `v0.0.26` requires `BLOOD_DB` and `BLOOD_PKG_CACHE` to point outside your package checkout when running checks or tests locally.

## Flagship Packages

| Package | What It Does | Ver | Native vs Rust | WASM `Oz` gz |
|---|---|---|---|---|
| [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | Jinja2 templates (LLM chat templates + auto-escape) | `v0.2.0` | **Blood 2.17×** | 182.1 KiB |
| [**`sqlparser`**](https://github.com/Blood-Libs/sqlparser) | PostgreSQL / ANSI / MySQL / SQLite lexer & AST | `v0.2.0` | **Blood 6.53×** | 56.8 KiB |
| [**`acp`**](https://github.com/Blood-Libs/acp) | Agent Client Protocol v1 SDK + formal `verify` specs | `v0.2.0` | **Blood 1.81×** | 169.3 KiB |
| [**`aho-corasick`**](https://github.com/Blood-Libs/aho-corasick) | Dense DFA + 7-tier SIMD Teddy multi-pattern search | `v0.1.0` | **Blood 1.35×** | 21.6 KiB |
| [**`wasmparser`**](https://github.com/Blood-Libs/wasmparser) | WASM 2.0 single-pass decoder & validator (~432 MB/s) | `v0.2.0` | **Blood 1.43×** | 39.8 KiB |
| [**`i-overlay`**](https://github.com/Blood-Libs/i-overlay) | Exact 128-bit 2D polygon boolean operations | `v0.1.0` | Pending bench | 0 imports |

## Browse by Category (347 Libraries)

A complete Markdown index of all 347 packages (including 7 new Wave 41 ports pending benchmark) lives in [`CATALOG.md`](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md). Every repository also has reproducible benchmark data in [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

| Category | Count | Sample Packages |
|---|---:|---|
| [**Parsers, Queries & Languages**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#parsers-queries--languages-77) | 77 | [`cel`](https://github.com/Blood-Libs/cel), [`sqlparser`](https://github.com/Blood-Libs/sqlparser), [`oxc-parser`](https://github.com/Blood-Libs/oxc-parser), [`xml-encoding`](https://github.com/Blood-Libs/xml-encoding) |
| [**Web, HTTP & Wire Protocols**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#web-http--wire-protocols-62) | 62 | [`mail-parser`](https://github.com/Blood-Libs/mail-parser), [`web-feeds`](https://github.com/Blood-Libs/web-feeds), [`acp`](https://github.com/Blood-Libs/acp), [`whatwg-url`](https://github.com/Blood-Libs/whatwg-url) |
| [**Compression & Integrity**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#compression--integrity-38) | 38 | [`qrcode`](https://github.com/Blood-Libs/qrcode), [`zstd`](https://github.com/Blood-Libs/zstd), [`capnp`](https://github.com/Blood-Libs/capnp), [`fix-protocol`](https://github.com/Blood-Libs/fix-protocol) |
| [**Security & Crypto**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#security--crypto-34) | 34 | [`ssh-key`](https://github.com/Blood-Libs/ssh-key), [`bencode-torrent`](https://github.com/Blood-Libs/bencode-torrent), [`totp-otp`](https://github.com/Blood-Libs/totp-otp), [`dmarc-spf-dkim`](https://github.com/Blood-Libs/dmarc-spf-dkim) |
| [**Data, Formats & Docs**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#data-formats--docs-33) | 33 | [`jsonschema`](https://github.com/Blood-Libs/jsonschema), [`xlsx`](https://github.com/Blood-Libs/xlsx), [`rrule`](https://github.com/Blood-Libs/rrule), [`uuid-ulid`](https://github.com/Blood-Libs/uuid-ulid) |
| [**Text, Unicode & Templates**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#text-unicode--templates-27) | 27 | [`minijinja`](https://github.com/Blood-Libs/minijinja), [`jsonpath`](https://github.com/Blood-Libs/jsonpath), [`fluent`](https://github.com/Blood-Libs/fluent), [`unicode-text`](https://github.com/Blood-Libs/unicode-text) |
| [**Core, Math & Systems**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#core-math--systems-26) | 26 | [`tantivy`](https://github.com/Blood-Libs/tantivy), [`tiktoken`](https://github.com/Blood-Libs/tiktoken), [`fst`](https://github.com/Blood-Libs/fst), [`crdt`](https://github.com/Blood-Libs/crdt) |
| [**Geospatial, Geometry & 3D**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#geospatial-geometry--3d-26) | 26 | [`geo-rstar`](https://github.com/Blood-Libs/geo-rstar), [`geohash-olc`](https://github.com/Blood-Libs/geohash-olc), [`wkt-wkb`](https://github.com/Blood-Libs/wkt-wkb), [`mvt-polyline`](https://github.com/Blood-Libs/mvt-polyline) |
| [**Media, Audio & Layout**](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md#media-audio--layout-24) | 24 | [`taffy`](https://github.com/Blood-Libs/taffy), [`midly`](https://github.com/Blood-Libs/midly), [`vtt-srt`](https://github.com/Blood-Libs/vtt-srt), [`exif-tiff`](https://github.com/Blood-Libs/exif-tiff) |

## Quality & Language Notes

- **CI gates on every repo:** `blood check`, `blood test --engine vm`, `blood test --engine native`, `blood lint`, and a purity check asserting `caps: []`, zero `std.Unsafe`, and zero `extern service`.
- **Native test ledger:** 12,050/12,050 tests passing across 340/340 benchmarked repos (547.3s total).
- **Why GitHub shows "JavaScript" under Top languages:** GitHub Linguist does not yet classify `.blood` source files, so the only recognized language shown on the org sidebar is the Node.js benchmark harness in `Blood-Libs/benchmarks`. Every library repository is 100% Blood.
- **Wave 41 (7 new repos):** [`blake3`](https://github.com/Blood-Libs/blake3), [`comfy-table`](https://github.com/Blood-Libs/comfy-table), [`lexopt`](https://github.com/Blood-Libs/lexopt), [`aes-kw`](https://github.com/Blood-Libs/aes-kw), [`fixed`](https://github.com/Blood-Libs/fixed), [`paseto`](https://github.com/Blood-Libs/paseto), [`i-overlay`](https://github.com/Blood-Libs/i-overlay) are published and CI-verified; benchmarks are queued for suite `v0.34.0`.

## Governance & Attribution

- [`CONTRIBUTING.md`](https://github.com/Blood-Libs/.github/blob/main/CONTRIBUTING.md) · [`SECURITY.md`](https://github.com/Blood-Libs/.github/blob/main/SECURITY.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Blood-Libs/.github/blob/main/CODE_OF_CONDUCT.md) · [`SUPPORT.md`](https://github.com/Blood-Libs/.github/blob/main/SUPPORT.md)
- Each library carries its own `LICENSE` (`MIT`, `Apache-2.0`, or `Unlicense`) and `NOTICE.md` documenting the exact upstream repository and commit SHA studied.

<!-- blood-libs:sponsor:start -->
## Sponsor & Maintainer

<p align="center">
  <a href="https://nerdofertas.com/sobre">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-card-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-card-light.svg">
      <img alt="Sponsor and Maintainer: Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-card-light.svg" width="100%">
    </picture>
  </a>
</p>

Blood-Libs is an open-source collection of 347 pure-Blood libraries and benchmarks maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/sobre) ([nerdofertas.com](https://nerdofertas.com/)).
<!-- blood-libs:sponsor:end -->
