# Blood-Libs — Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** ports of foundational open-source libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested in CI on both the BIR VM and native LLVM x86_64, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **22 libraries** · `337` `.blood` files · **`196,128` LOC** · **`1,251/1,251` native LLVM tests passing** (`47.1s` total) · `0` lint findings · `0 unsafe` · `caps: []`.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Packages

| # | Package | Version | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---|---|---|
| 01 | [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `v0.2.0` | `github:Blood-Libs/minijinja@v0.2.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | **Blood 2.17×** | 182.1 KiB (-21%) |
| 02 | [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `v0.2.0` | `github:Blood-Libs/jsonschema@v0.2.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | **Blood 1.77×** | 292.8 KiB *(Rust N/A)* |
| 03 | [**`cel`**](https://github.com/Blood-Libs/cel) | `v0.2.0` | `github:Blood-Libs/cel@v0.2.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 3.49×** | 264.9 KiB (-46%) |
| 04 | [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `v0.2.0` | `github:Blood-Libs/xlsx@v0.2.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.24×** | 214.3 KiB *(Rust N/A)* |
| 05 | [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `v0.2.0` | `github:Blood-Libs/mail-parser@v0.2.0 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | Rust 1.21× | 72.3 KiB (-40%) |
| 06 | [**`web-feeds`**](https://github.com/Blood-Libs/web-feeds) | `v0.2.0` | `github:Blood-Libs/web-feeds@v0.2.0 --name web_feeds` | `feed-rs` 3.1.1 + `texting_robots` 0.2.2 | MIT | **Blood 4.99×** | 177.4 KiB *(Rust N/A)* |
| 07 | [**`sqlparser`**](https://github.com/Blood-Libs/sqlparser) | `v0.2.0` | `github:Blood-Libs/sqlparser@v0.2.0` | `apache/datafusion-sqlparser-rs` 0.64.0 | Apache-2.0 | **Blood 6.53×** | 56.8 KiB (-88%) |
| 08 | [**`taffy`**](https://github.com/Blood-Libs/taffy) | `v0.2.0` | `github:Blood-Libs/taffy@v0.2.0` | `DioxusLabs/taffy` 0.17.0 | MIT | **Blood 1.18×** | 49.7 KiB (-48%) |
| 09 | [**`rrule`**](https://github.com/Blood-Libs/rrule) | `v0.2.0` | `github:Blood-Libs/rrule@v0.2.0` | `rrule-rs/rrule` 0.14.0 | Apache-2.0 | **Blood 3.60×** | 68.2 KiB *(Rust N/A)* |
| 10 | [**`acp`**](https://github.com/Blood-Libs/acp) | `v0.2.0` | `github:Blood-Libs/acp@v0.2.0` | `agent-client-protocol-schema` 1.26.1 + `serde_json` | Apache-2.0 | **Blood 1.81×** | 169.3 KiB (-24%) |
| 11 | [**`tantivy`**](https://github.com/Blood-Libs/tantivy) | `v0.2.0` | `github:Blood-Libs/tantivy@v0.2.0` | `quickwit-oss/tantivy` 0.28.0-dev | MIT | **Blood 2.81×** | 130.2 KiB *(Rust N/A)* |
| 12 | [**`oxc-parser`**](https://github.com/Blood-Libs/oxc-parser) | `v0.2.0` | `github:Blood-Libs/oxc-parser@v0.2.0 --name oxc_parser` | `oxc-project/oxc` (`oxc_parser` 0.165.1) | MIT | **Blood 1.26×** | 80.6 KiB (-63%) |
| 13 | [**`geo-rstar`**](https://github.com/Blood-Libs/geo-rstar) | `v0.2.0` | `github:Blood-Libs/geo-rstar@v0.2.0 --name geo_rstar` | `georust/geo` 0.34.0 + `georust/rstar` 0.14.0 | MIT | Rust 1.05× | 16.0 KiB (-43%) |
| 14 | [**`xml-encoding`**](https://github.com/Blood-Libs/xml-encoding) | `v0.2.0` | `github:Blood-Libs/xml-encoding@v0.2.0 --name xml_encoding` | `roxmltree` 0.21.3 + `encoding_rs` 0.8.44 | Apache-2.0 | **Blood 1.17×** | 87.7 KiB (-43%) |
| 15 | [**`jaq`**](https://github.com/Blood-Libs/jaq) | `v0.1.0` | `github:Blood-Libs/jaq@v0.1.0` | `01mf02/jaq` 3.1.2 (`jaq-core`/`jaq-std`/`jaq-json`) | MIT | **Blood 11.24×** | 423.3 KiB (91%) |
| 16 | [**`whatwg-url`**](https://github.com/Blood-Libs/whatwg-url) | `v0.1.0` | `github:Blood-Libs/whatwg-url@v0.1.0 --name whatwg_url` | `servo/rust-url` (`url` 2.5.x + `idna` 1.1.0) | MIT | Rust 1.34× | 33.1 KiB (-60%) |
| 17 | [**`tiktoken`**](https://github.com/Blood-Libs/tiktoken) | `v0.1.0` | `github:Blood-Libs/tiktoken@v0.1.0` | `openai/tiktoken` 0.14.0 | MIT | **Blood 4.56×** | 50.8 KiB (-85%) |
| 18 | [**`graphql-parser`**](https://github.com/Blood-Libs/graphql-parser) | `v0.1.0` | `github:Blood-Libs/graphql-parser@v0.1.0 --name graphql_parser` | `graphql-rust/graphql-parser` 0.4.1 | MIT | **Blood 3.03×** | 55.1 KiB (-37%) |
| 19 | [**`hcl`**](https://github.com/Blood-Libs/hcl) | `v0.1.0` | `github:Blood-Libs/hcl@v0.1.0` | `martinohmann/hcl-rs` (`hcl-rs` 0.19.x) | Apache-2.0 | **Blood 2.13×** | 65.0 KiB (-40%) |
| 20 | [**`qrcode`**](https://github.com/Blood-Libs/qrcode) | `v0.1.0` | `github:Blood-Libs/qrcode@v0.1.0` | `kennytm/qrcode-rust` 0.15.0 | MIT | **Blood 1.97×** | 13.3 KiB (-37%) |
| 21 | [**`wasmparser`**](https://github.com/Blood-Libs/wasmparser) | `v0.1.0` | `github:Blood-Libs/wasmparser@v0.1.0` | `bytecodealliance/wasm-tools` (`wasmparser` 0.246.x) | Apache-2.0 | Rust 2.40× | 38.4 KiB (-62%) |
| 22 | [**`fst`**](https://github.com/Blood-Libs/fst) | `v0.1.0` | `github:Blood-Libs/fst@v0.1.0` | `BurntSushi/fst` 0.4.7 | MIT | Rust 2.05× | 50.4 KiB (-4%) |

## Headline Benchmark Findings (All 22 Libraries · Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native x86_64 speed:** Blood wins **17/22** overall (geometric mean: **Blood 1.90× faster**). Across the 14 optimized `v0.2.0` Wave 1 libraries, Blood wins **12/14** (**Blood 1.97× faster** geometric mean — a **2.34×** speedup over `v0.1.0`!).
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 22/22 (100%)** vs **Rust 17/22 (77%)** — 5 Rust crates require `wasm-bindgen` / fail freestanding. On the 17 shared WASM pairs, Blood wins **11/17** (geometric mean: **Blood 1.52× faster**).
- **Binary & WASM size:** Blood is smaller on **21/22 native ELFs** (**-58%** geometric mean) and **16/17 shared WASM modules** (**-48%** geometric mean on `size + wasm-opt -Oz` gzip, down to `13.3 KiB` for `qrcode` and `16.0 KiB` for `geo-rstar`).
- **Peak RSS:** Blood uses less memory on **21/22** libraries (**-31%** geometric mean).

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, `v0.1.0 → v0.2.0` evolution, methodology, honest caveats, anti-cheat checksums, and Docker reproduction commands.
