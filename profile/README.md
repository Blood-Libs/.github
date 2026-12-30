# Blood-Libs — Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** ports of foundational open-source libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested in CI on both the BIR VM and native LLVM x86_64, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **30 libraries** · `451` `.blood` files · **`252,746` LOC** · **`1,516/1,516` native LLVM tests passing** (`123.4s` total) · `0` lint findings · `0 unsafe` · `caps: []`.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Packages

| # | Package | Version | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---|---|---|
| 01 | [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `v0.2.0` | `github:Blood-Libs/minijinja@v0.2.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | **Blood 2.17×** | 182.1 KiB (-21%) |
| 02 | [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `v0.2.0` | `github:Blood-Libs/jsonschema@v0.2.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | **Blood 1.77×** | 292.8 KiB *(Rust N/A)* |
| 03 | [**`cel`**](https://github.com/Blood-Libs/cel) | `v0.2.0` | `github:Blood-Libs/cel@v0.2.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 3.49×** | 264.9 KiB (-46%) |
| 04 | [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `v0.2.0` | `github:Blood-Libs/xlsx@v0.2.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.24×** | 214.3 KiB *(Rust N/A)* |
| 05 | [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `v0.2.1` | `github:Blood-Libs/mail-parser@v0.2.1 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | Rust 1.11× | 77.9 KiB (-36%) |
| 06 | [**`web-feeds`**](https://github.com/Blood-Libs/web-feeds) | `v0.2.0` | `github:Blood-Libs/web-feeds@v0.2.0 --name web_feeds` | `feed-rs` 3.1.1 + `texting_robots` 0.2.2 | MIT | **Blood 4.99×** | 177.4 KiB *(Rust N/A)* |
| 07 | [**`sqlparser`**](https://github.com/Blood-Libs/sqlparser) | `v0.2.0` | `github:Blood-Libs/sqlparser@v0.2.0` | `apache/datafusion-sqlparser-rs` 0.64.0 | Apache-2.0 | **Blood 6.53×** | 56.8 KiB (-88%) |
| 08 | [**`taffy`**](https://github.com/Blood-Libs/taffy) | `v0.2.0` | `github:Blood-Libs/taffy@v0.2.0` | `DioxusLabs/taffy` 0.17.0 | MIT | **Blood 1.18×** | 49.7 KiB (-48%) |
| 09 | [**`rrule`**](https://github.com/Blood-Libs/rrule) | `v0.2.0` | `github:Blood-Libs/rrule@v0.2.0` | `rrule-rs/rrule` 0.14.0 | Apache-2.0 | **Blood 3.60×** | 68.2 KiB *(Rust N/A)* |
| 10 | [**`acp`**](https://github.com/Blood-Libs/acp) | `v0.2.0` | `github:Blood-Libs/acp@v0.2.0` | `agent-client-protocol-schema` 1.26.1 + `serde_json` | Apache-2.0 | **Blood 1.81×** | 169.3 KiB (-24%) |
| 11 | [**`tantivy`**](https://github.com/Blood-Libs/tantivy) | `v0.2.0` | `github:Blood-Libs/tantivy@v0.2.0` | `quickwit-oss/tantivy` 0.28.0-dev | MIT | **Blood 2.81×** | 130.2 KiB *(Rust N/A)* |
| 12 | [**`oxc-parser`**](https://github.com/Blood-Libs/oxc-parser) | `v0.2.1` | `github:Blood-Libs/oxc-parser@v0.2.1 --name oxc_parser` | `oxc-project/oxc` (`oxc_parser` 0.165.1) | MIT | **Blood 1.26×** | 80.6 KiB (-63%) |
| 13 | [**`geo-rstar`**](https://github.com/Blood-Libs/geo-rstar) | `v0.2.1` | `github:Blood-Libs/geo-rstar@v0.2.1 --name geo_rstar` | `georust/geo` 0.34.0 + `georust/rstar` 0.14.0 | MIT | **Blood 1.14×** | 19.2 KiB (-31%) |
| 14 | [**`xml-encoding`**](https://github.com/Blood-Libs/xml-encoding) | `v0.2.0` | `github:Blood-Libs/xml-encoding@v0.2.0 --name xml_encoding` | `roxmltree` 0.21.3 + `encoding_rs` 0.8.44 | Apache-2.0 | **Blood 1.17×** | 87.7 KiB (-43%) |
| 15 | [**`jaq`**](https://github.com/Blood-Libs/jaq) | `v0.1.0` | `github:Blood-Libs/jaq@v0.1.0` | `01mf02/jaq` 3.1.2 (`jaq-core`/`jaq-std`/`jaq-json`) | MIT | **Blood 11.24×** | 423.3 KiB (91%) |
| 16 | [**`whatwg-url`**](https://github.com/Blood-Libs/whatwg-url) | `v0.2.0` | `github:Blood-Libs/whatwg-url@v0.2.0 --name whatwg_url` | `servo/rust-url` (`url` 2.5.x + `idna` 1.1.0) | MIT | **Blood 1.67×** | 41.9 KiB (-50%) |
| 17 | [**`tiktoken`**](https://github.com/Blood-Libs/tiktoken) | `v0.1.0` | `github:Blood-Libs/tiktoken@v0.1.0` | `openai/tiktoken` 0.14.0 | MIT | **Blood 4.56×** | 50.8 KiB (-85%) |
| 18 | [**`graphql-parser`**](https://github.com/Blood-Libs/graphql-parser) | `v0.1.0` | `github:Blood-Libs/graphql-parser@v0.1.0 --name graphql_parser` | `graphql-rust/graphql-parser` 0.4.1 | MIT | **Blood 3.03×** | 55.1 KiB (-37%) |
| 19 | [**`hcl`**](https://github.com/Blood-Libs/hcl) | `v0.1.0` | `github:Blood-Libs/hcl@v0.1.0` | `martinohmann/hcl-rs` (`hcl-rs` 0.19.x) | Apache-2.0 | **Blood 2.13×** | 65.0 KiB (-40%) |
| 20 | [**`qrcode`**](https://github.com/Blood-Libs/qrcode) | `v0.1.0` | `github:Blood-Libs/qrcode@v0.1.0` | `kennytm/qrcode-rust` 0.15.0 | MIT | **Blood 1.97×** | 13.3 KiB (-37%) |
| 21 | [**`wasmparser`**](https://github.com/Blood-Libs/wasmparser) | `v0.2.0` | `github:Blood-Libs/wasmparser@v0.2.0` | `bytecodealliance/wasm-tools` (`wasmparser` 0.246.x) | Apache-2.0 | **Blood 1.43×** | 39.8 KiB (-61%) |
| 22 | [**`fst`**](https://github.com/Blood-Libs/fst) | `v0.2.0` | `github:Blood-Libs/fst@v0.2.0` | `BurntSushi/fst` 0.4.7 | MIT | **Blood 2.34×** | 60.7 KiB (16%) |
| 23 | [**`jsonpath`**](https://github.com/Blood-Libs/jsonpath) | `v0.1.0` | `github:Blood-Libs/jsonpath@v0.1.0` | `serde_json_path` 0.7.2 + `json-patch` 5.0.0 | MIT | **Blood 10.53×** | 222.3 KiB (-37%) |
| 24 | [**`uuid-ulid`**](https://github.com/Blood-Libs/uuid-ulid) | `v0.1.0` | `github:Blood-Libs/uuid-ulid@v0.1.0 --name uuid_ulid` | `uuid-rs/uuid` 1.30 + `dylanhart/ulid-rs` 3.0 | MIT | **Blood 1.26×** | 10.1 KiB (-21%) |
| 25 | [**`zstd`**](https://github.com/Blood-Libs/zstd) | `v0.1.0` | `github:Blood-Libs/zstd@v0.1.0` | `KillingSpark/zstd-rs` (`ruzstd` 0.9.2) | MIT | Rust 1.04× | 23.2 KiB (-50%) |
| 26 | [**`fluent`**](https://github.com/Blood-Libs/fluent) | `v0.1.0` | `github:Blood-Libs/fluent@v0.1.0` | `projectfluent/fluent-rs` (`fluent-bundle` 0.16.0) | Apache-2.0 | **Blood 1.12×** | 78.5 KiB (13%) |
| 27 | [**`unicode-text`**](https://github.com/Blood-Libs/unicode-text) | `v0.1.0` | `github:Blood-Libs/unicode-text@v0.1.0 --name unicode_text` | `unicode-segmentation` 1.14 + `unicode-normalization` 0.1.26 + `unicode-width` 0.2.3 | MIT | Rust 1.12× | 99.5 KiB (-12%) |
| 28 | [**`kdl`**](https://github.com/Blood-Libs/kdl) | `v0.1.0` | `github:Blood-Libs/kdl@v0.1.0` | `kdl-org/kdl-rs` 6.7.1 | Apache-2.0 | **Blood 26.99×** | 57.7 KiB (-32%) |
| 29 | [**`crdt`**](https://github.com/Blood-Libs/crdt) | `v0.1.0` | `github:Blood-Libs/crdt@v0.1.0` | `rust-crdt/rust-crdt` (`crdts` 7.3.2) | Apache-2.0 | **Blood 1.29×** | 26.6 KiB (3%) |
| 30 | [**`promql`**](https://github.com/Blood-Libs/promql) | `v0.1.0` | `github:Blood-Libs/promql@v0.1.0` | `GreptimeTeam/promql-parser` 0.11.2 | Apache-2.0 | **Blood 3.82×** | 215.6 KiB *(Rust N/A)* |

## Headline Benchmark Findings (All 30 Libraries · Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native x86_64 speed:** Blood wins **27/30** overall (geometric mean: **Blood 2.33× faster**). Across the 14 optimized `v0.2.0` Wave 1 libraries, Blood wins **13/14** (**Blood 2.01× faster** geometric mean — a **2.41×** speedup over `v0.1.0`!).
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 30/30 (100%)** vs **Rust 24/30 (80%)** — 6 Rust crates require `wasm-bindgen` / fail freestanding. On the 24 shared WASM pairs, Blood wins **16/24** (geometric mean: **Blood 1.88× faster**).
- **Binary & WASM size:** Blood is smaller on **29/30 native ELFs** (**-54%** geometric mean) and **20/24 shared WASM modules** (**-40%** geometric mean on `size + wasm-opt -Oz` gzip, down to `10.1 KiB` for `uuid-ulid`, `13.3 KiB` for `qrcode`, and `19.2 KiB` for `geo-rstar`).
- **Peak RSS:** Blood uses less memory on **29/30** libraries (**-29%** geometric mean).

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, `v0.1.0 → v0.2.0` evolution, methodology, honest caveats, anti-cheat checksums, and Docker reproduction commands.
