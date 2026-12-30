# Blood-Libs — Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** ports of foundational Rust libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested on both the BIR VM and native LLVM x86_64, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **14 libraries** · `226` `.blood` files · **`119,854` LOC** · **`949/949` tests passing** (`--engine vm` & `--engine native`) · `0` lint findings · `0 unsafe` · `caps: []`.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Packages

| Package | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---:|
| [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `github:Blood-Libs/minijinja@v0.1.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | Rust 8.68× | 167.0 KiB (-27%) |
| [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `github:Blood-Libs/jsonschema@v0.1.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | Rust 2.46× | 289.9 KiB *(Rust N/A)* |
| [**`cel`**](https://github.com/Blood-Libs/cel) | `github:Blood-Libs/cel@v0.1.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 1.35×** | 260.7 KiB (-47%) |
| [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `github:Blood-Libs/xlsx@v0.1.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.03×** | 213.4 KiB *(Rust N/A)* |
| [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `github:Blood-Libs/mail-parser@v0.1.0 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | Rust 3.37× | 59.2 KiB (-51%) |
| [**`web-feeds`**](https://github.com/Blood-Libs/web-feeds) | `github:Blood-Libs/web-feeds@v0.1.0 --name web_feeds` | `feed-rs` 3.1.1 + `texting_robots` 0.2.2 | MIT | **Blood 3.54×** | 167.6 KiB *(Rust N/A)* |
| [**`sqlparser`**](https://github.com/Blood-Libs/sqlparser) | `github:Blood-Libs/sqlparser@v0.1.0` | `apache/datafusion-sqlparser-rs` 0.64.0 | Apache-2.0 | **Blood 4.20×** | 51.0 KiB (-89%) |
| [**`taffy`**](https://github.com/Blood-Libs/taffy) | `github:Blood-Libs/taffy@v0.1.0` | `DioxusLabs/taffy` 0.17.0 | MIT | Rust 1.31× | 57.3 KiB (-41%) |
| [**`rrule`**](https://github.com/Blood-Libs/rrule) | `github:Blood-Libs/rrule@v0.1.0` | `rrule-rs/rrule` 0.14.0 | Apache-2.0 | Rust 1.26× | 67.9 KiB *(Rust N/A)* |
| [**`acp`**](https://github.com/Blood-Libs/acp) | `github:Blood-Libs/acp@v0.1.0` | `agent-client-protocol-schema` 1.26.1 + `serde_json` | Apache-2.0 | **Blood 1.48×** | 169.8 KiB (-24%) |
| [**`tantivy`**](https://github.com/Blood-Libs/tantivy) | `github:Blood-Libs/tantivy@v0.1.0` | `quickwit-oss/tantivy` 0.28.0-dev | MIT | **Blood 1.75×** | 124.5 KiB *(Rust N/A)* |
| [**`oxc-parser`**](https://github.com/Blood-Libs/oxc-parser) | `github:Blood-Libs/oxc-parser@v0.1.0 --name oxc_parser` | `oxc-project/oxc` (`oxc_parser` 0.165.1) | MIT | Rust 1.58× | 78.5 KiB (-64%) |
| [**`geo-rstar`**](https://github.com/Blood-Libs/geo-rstar) | `github:Blood-Libs/geo-rstar@v0.1.0 --name geo_rstar` | `georust/geo` 0.34.0 + `georust/rstar` 0.14.0 | MIT | Rust 2.15× | 17.1 KiB (-39%) |
| [**`xml-encoding`**](https://github.com/Blood-Libs/xml-encoding) | `github:Blood-Libs/xml-encoding@v0.1.0 --name xml_encoding` | `roxmltree` 0.21.3 + `encoding_rs` 0.8.44 | Apache-2.0 | Rust 1.43× | 79.0 KiB (-49%) |

## Headline Benchmark Findings (Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native speed:** Blood wins **6/14** (`sqlparser` 4.20×, `web-feeds` 3.54×, `tantivy` 1.75× in ephemeral RAM, `acp` 1.48×, `cel` 1.35×, `xlsx` 1.03×); overall geometric mean is Rust **1.19×** faster (Rust dominates `minijinja` 8.68× and `mail-parser` 3.37×).
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 14/14 (100%)** vs **Rust 9/14 (64%)** — 5 upstream Rust crates fail freestanding compilation or require `wasm-bindgen` JS host imports.
- **Binary & WASM size:** Blood is smaller on **14/14 native ELFs** (**−65%** geometric mean) and **9/9 shared WASM modules** (**−53%** geometric mean on `size + wasm-opt -Oz` gzip).
- **Peak RSS:** Blood uses less memory on **12/14** libraries (**−25%** geometric mean).

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, methodology, caveats, anti-cheat checksums, and Docker reproduction commands.
