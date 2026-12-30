# Blood-Libs — Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** ports and standards-compliant libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested in CI on both the BIR VM and native LLVM x86_64, verified end-to-end via live remote `blood pkg add`, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **70 libraries** · `967` `.blood` files · **`518,494` LOC** · **`70/70` GitHub Actions LLVM CI green** · **`70/70` live remote `blood pkg add` E2E verified** · `0` lint findings · `0 unsafe` · `caps: []` · **0% overlap** with Blood's official `pkg/` registry.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Benchmarked Libraries (#01–#30 · Measured vs Rust `1.101` on Ryzen 9 9950X3D)

| # | Package | Version | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---|---|---|
| 01 | [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `v0.2.0` | `github:Blood-Libs/minijinja@v0.2.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | **Blood 2.17×** | 182.1 KiB (-21%) |
| 02 | [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `v0.2.0` | `github:Blood-Libs/jsonschema@v0.2.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | **Blood 1.77×** | 292.8 KiB *(Rust N/A)* |
| 03 | [**`cel`**](https://github.com/Blood-Libs/cel) | `v0.2.0` | `github:Blood-Libs/cel@v0.2.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 3.49×** | 264.9 KiB (-46%) |
| 04 | [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `v0.2.0` | `github:Blood-Libs/xlsx@v0.2.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.24×** | 214.3 KiB *(Rust N/A)* |
| 05 | [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `v0.2.2` | `github:Blood-Libs/mail-parser@v0.2.2 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | Rust 1.11× *(v0.2.1; v0.2.2 SIMD queued)* | 77.9 KiB (-36%) |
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
| 25 | [**`zstd`**](https://github.com/Blood-Libs/zstd) | `v0.2.0` | `github:Blood-Libs/zstd@v0.2.0` | `KillingSpark/zstd-rs` (`ruzstd` 0.9.2) | MIT | Rust 1.04× *(v0.1.0; v0.2.0 SIMD queued)* | 23.2 KiB (-50%) |
| 26 | [**`fluent`**](https://github.com/Blood-Libs/fluent) | `v0.1.0` | `github:Blood-Libs/fluent@v0.1.0` | `projectfluent/fluent-rs` (`fluent-bundle` 0.16.0) | Apache-2.0 | **Blood 1.12×** | 78.5 KiB (13%) |
| 27 | [**`unicode-text`**](https://github.com/Blood-Libs/unicode-text) | `v0.2.0` | `github:Blood-Libs/unicode-text@v0.2.0 --name unicode_text` | `unicode-segmentation` 1.14 + `unicode-normalization` 0.1.26 + `unicode-width` 0.2.3 | MIT | Rust 1.12× *(v0.1.0; v0.2.0 4.83× trie queued)* | 99.5 KiB (-12%) |
| 28 | [**`kdl`**](https://github.com/Blood-Libs/kdl) | `v0.1.0` | `github:Blood-Libs/kdl@v0.1.0` | `kdl-org/kdl-rs` 6.7.1 | Apache-2.0 | **Blood 26.99×** | 57.7 KiB (-32%) |
| 29 | [**`crdt`**](https://github.com/Blood-Libs/crdt) | `v0.1.0` | `github:Blood-Libs/crdt@v0.1.0` | `rust-crdt/rust-crdt` (`crdts` 7.3.2) | Apache-2.0 | **Blood 1.29×** | 26.6 KiB (3%) |
| 30 | [**`promql`**](https://github.com/Blood-Libs/promql) | `v0.1.0` | `github:Blood-Libs/promql@v0.1.0` | `GreptimeTeam/promql-parser` 0.11.2 | Apache-2.0 | **Blood 3.82×** | 215.6 KiB *(Rust N/A)* |

### Headline Benchmark Findings (#01–#30 · Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native x86_64 speed:** Blood wins **27/30** overall (geometric mean: **Blood 2.33× faster**). Across the 14 optimized `v0.2.0` Wave 1 libraries, Blood wins **13/14** (**Blood 2.01× faster** geometric mean — a **2.41×** speedup over `v0.1.0`!). *(SIMD/trie upgrades for `mail-parser v0.2.2`, `zstd v0.2.0`, and `unicode-text v0.2.0` are already published & CI-green; Ryzen re-benchmarks are queued.)*
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 30/30 (100%)** vs **Rust 24/30 (80%)** — 6 Rust crates require `wasm-bindgen` / fail freestanding. On the 24 shared WASM pairs, Blood wins **16/24** (geometric mean: **Blood 1.88× faster**).
- **Binary & WASM size:** Blood is smaller on **29/30 native ELFs** (**-54%** geometric mean) and **20/24 shared WASM modules** (**-40%** geometric mean on `size + wasm-opt -Oz` gzip, down to `10.1 KiB` for `uuid-ulid`, `13.3 KiB` for `qrcode`, and `19.2 KiB` for `geo-rstar`).
- **Peak RSS:** Blood uses less memory on **29/30** libraries (**-29%** geometric mean).

## Newly Published Libraries (#31–#70 · Waves 4–8 · 40/40 LLVM CI Green, Ryzen Benchmarks Queued)

| # | Package | Version | Install (`blood pkg add`) | Upstream / Standard Reference | License | Description |
|---|---|---|---|---|---|---|
| 31 | [**`ron`**](https://github.com/Blood-Libs/ron) | `v0.1.0` | `github:Blood-Libs/ron@v0.1.0` | ron-rs/ron | Apache-2.0 | RON (Rusty Object Notation) parser, AST & pretty serializer |
| 32 | [**`handlebars`**](https://github.com/Blood-Libs/handlebars) | `v0.1.0` | `github:Blood-Libs/handlebars@v0.1.0` | sunng87/handlebars-rust | MIT | Handlebars templates, partials, helpers & escaping |
| 33 | [**`calcard`**](https://github.com/Blood-Libs/calcard) | `v0.1.0` | `github:Blood-Libs/calcard@v0.1.0` | stalwartlabs/calcard | Apache-2.0 | RFC 5545 iCalendar, RFC 6350 vCard & RFC 8984 JSCalendar/JSContact |
| 34 | [**`bson`**](https://github.com/Blood-Libs/bson) | `v0.1.0` | `github:Blood-Libs/bson@v0.1.0` | mongodb/bson-rust | MIT | BSON 1.1 binary codec + Extended JSON v2 |
| 35 | [**`jmespath`**](https://github.com/Blood-Libs/jmespath) | `v0.1.0` | `github:Blood-Libs/jmespath@v0.1.0` | jmespath/jmespath.rs | MIT | JMESPath JSON query engine (865/865 official compliance tests) |
| 36 | [**`base58-bech32`**](https://github.com/Blood-Libs/base58-bech32) | `v0.1.0` | `github:Blood-Libs/base58-bech32@v0.1.0 --name base58_bech32` | bs58 + rust-bitcoin/bech32 | MIT | Base58/Base58Check + Bech32/Bech32m (BIP-173/350) + Multibase |
| 37 | [**`postcard`**](https://github.com/Blood-Libs/postcard) | `v0.1.0` | `github:Blood-Libs/postcard@v0.1.0` | jamesmunns/postcard | MIT | Compact no_std binary wire format (varint, ZigZag, COBS) |
| 38 | [**`avro`**](https://github.com/Blood-Libs/avro) | `v0.1.0` | `github:Blood-Libs/avro@v0.1.0` | apache/avro-rs | Apache-2.0 | Apache Avro 1.11 schemas, binary/JSON codec & OCF container |
| 39 | [**`liquid`**](https://github.com/Blood-Libs/liquid) | `v0.1.0` | `github:Blood-Libs/liquid@v0.1.0` | cobalt-org/liquid-rust | MIT | Shopify Liquid template engine (40+ filters & tags) |
| 40 | [**`casbin`**](https://github.com/Blood-Libs/casbin) | `v0.1.0` | `github:Blood-Libs/casbin@v0.1.0` | casbin/casbin-rs | Apache-2.0 | ACL, RBAC, ABAC & domain authorization policy engine |
| 41 | [**`prql`**](https://github.com/Blood-Libs/prql) | `v0.1.0` | `github:Blood-Libs/prql@v0.1.0` | PRQL/prql | Apache-2.0 | Pipelined Relational Query Language -> multi-dialect SQL compiler |
| 42 | [**`json5`**](https://github.com/Blood-Libs/json5) | `v0.1.0` | `github:Blood-Libs/json5@v0.1.0` | callum-oakley/json5-rust | MIT | JSON5 parser, formatter & strict RFC 8259 JSON converter |
| 43 | [**`textwrap`**](https://github.com/Blood-Libs/textwrap) | `v0.1.0` | `github:Blood-Libs/textwrap@v0.1.0` | mgeisler/textwrap | MIT | Unicode-aware Knuth-Plass optimal word wrapping, dedent & indent |
| 44 | [**`spdx`**](https://github.com/Blood-Libs/spdx) | `v0.1.0` | `github:Blood-Libs/spdx@v0.1.0` | EmbarkStudios/spdx | MIT | SPDX v3.29 (747 licenses) expression parser & evaluator |
| 45 | [**`html5`**](https://github.com/Blood-Libs/html5) | `v0.1.0` | `github:Blood-Libs/html5@v0.1.0` | servo/html5ever + scraper | Apache-2.0 | WHATWG HTML5 tokenizer (2,231 entities), tree builder & CSS selectors |
| 46 | [**`geohash-olc`**](https://github.com/Blood-Libs/geohash-olc) | `v0.1.0` | `github:Blood-Libs/geohash-olc@v0.1.0 --name geohash_olc` | georust/geohash + Google OLC | MIT | Geohash + Open Location Code (Plus Codes, 766 official vectors) |
| 47 | [**`raft`**](https://github.com/Blood-Libs/raft) | `v0.1.0` | `github:Blood-Libs/raft@v0.1.0` | tikv/raft-rs | Apache-2.0 | Sans-I/O Raft consensus state machine (PreVote, snapshots, chaos-tested) |
| 48 | [**`rego`**](https://github.com/Blood-Libs/rego) | `v0.1.0` | `github:Blood-Libs/rego@v0.1.0` | microsoft/regorus | MIT | OPA Rego policy language parser & evaluator (100 built-ins) |
| 49 | [**`jsonnet`**](https://github.com/Blood-Libs/jsonnet) | `v0.1.0` | `github:Blood-Libs/jsonnet@v0.1.0` | CertainLach/jrsonnet | MIT | Google Jsonnet data templating language (151 std.* built-ins) |
| 50 | [**`ion`**](https://github.com/Blood-Libs/ion) | `v0.1.0` | `github:Blood-Libs/ion@v0.1.0` | amazon-ion/ion-rust | Apache-2.0 | Amazon Ion 1.0 text & binary codec with symbol tables |
| 51 | [**`ini`**](https://github.com/Blood-Libs/ini) | `v0.1.0` | `github:Blood-Libs/ini@v0.1.0` | zonyitoo/rust-ini + git-config | MIT | INI, Java .properties & Git config parser/serializer |
| 52 | [**`sexpr-edn`**](https://github.com/Blood-Libs/sexpr-edn) | `v0.1.0` | `github:Blood-Libs/sexpr-edn@v0.1.0 --name sexpr_edn` | lexpr-rs + edn-rs | MIT | Lisp/Scheme S-expressions & Clojure EDN parser/printer |
| 53 | [**`uri-template`**](https://github.com/Blood-Libs/uri-template) | `v0.1.0` | `github:Blood-Libs/uri-template@v0.1.0 --name uri_template` | RFC 6570 URI Template | MIT | RFC 6570 Level 1–4 URI template expander & extractor (270/270 tests) |
| 54 | [**`phf`**](https://github.com/Blood-Libs/phf) | `v0.1.0` | `github:Blood-Libs/phf@v0.1.0` | rust-phf/rust-phf | MIT | Minimal Perfect Hash Functions (CHD + SipHash-1-3) builder & runtime |
| 55 | [**`wkt-wkb`**](https://github.com/Blood-Libs/wkt-wkb) | `v0.1.0` | `github:Blood-Libs/wkt-wkb@v0.1.0 --name wkt_wkb` | georust/wkt + OGC SFA | Apache-2.0 | OGC Well-Known Text (WKT) & Well-Known Binary (WKB/EWKB) codecs |
| 56 | [**`ssh-key`**](https://github.com/Blood-Libs/ssh-key) | `v0.1.0` | `github:Blood-Libs/ssh-key@v0.1.0 --name ssh_key` | RustCrypto/SSH | Apache-2.0 | OpenSSH public/private keys, certificates & Ed25519 sign/verify |
| 57 | [**`cddl`**](https://github.com/Blood-Libs/cddl) | `v0.1.0` | `github:Blood-Libs/cddl@v0.1.0` | anweiss/cddl | MIT | RFC 8610 CDDL parser & CBOR/JSON schema validator |
| 58 | [**`biblatex`**](https://github.com/Blood-Libs/biblatex) | `v0.1.0` | `github:Blood-Libs/biblatex@v0.1.0` | typst/biblatex | Apache-2.0 | BibTeX / BibLaTeX parser, LaTeX macro decoder & CSL-JSON export |
| 59 | [**`pest`**](https://github.com/Blood-Libs/pest) | `v0.1.0` | `github:Blood-Libs/pest@v0.1.0` | pest-parser/pest | Apache-2.0 | Self-hosted .pest PEG grammar compiler & Packrat VM |
| 60 | [**`capnp`**](https://github.com/Blood-Libs/capnp) | `v0.1.0` | `github:Blood-Libs/capnp@v0.1.0` | capnproto/capnproto-rust | MIT | Cap'n Proto zero-copy wire framing, packing & schema IDL |
| 61 | [**`purl-cpe`**](https://github.com/Blood-Libs/purl-cpe) | `v0.1.0` | `github:Blood-Libs/purl-cpe@v0.1.0 --name purl_cpe` | ECMA-427 PURL + NIST CPE 2.3 | MIT | Package URL (613/613 official ECMA-427 tests) & CPE 2.3 SBOM kit |
| 62 | [**`jiff`**](https://github.com/Blood-Libs/jiff) | `v0.1.0` | `github:Blood-Libs/jiff@v0.1.0` | BurntSushi/jiff | MIT | Civil Date/Time/Timestamp, ISO 8601/RFC 9557 IXDTF, Span & Friendly durations |
| 63 | [**`wat`**](https://github.com/Blood-Libs/wat) | `v0.1.0` | `github:Blood-Libs/wat@v0.1.0` | bytecodealliance/wasm-tools | Apache-2.0 | WebAssembly 1.0/2.0 Text Format (WAT) lexer, parser, resolver & encoder |
| 64 | [**`pep440-pep508`**](https://github.com/Blood-Libs/pep440-pep508) | `v0.1.0` | `github:Blood-Libs/pep440-pep508@v0.1.0 --name pep440_pep508` | astral-sh/uv (uv-pep440/508) | Apache-2.0 | Python PEP 440 versions/specifiers & PEP 508 requirements + markers |
| 65 | [**`dockerfile`**](https://github.com/Blood-Libs/dockerfile) | `v0.1.0` | `github:Blood-Libs/dockerfile@v0.1.0` | HewlettPackard/dockerfile-parser-rs | MIT | Dockerfile/Containerfile parser, heredocs, multi-stage graph, ARG & linter |
| 66 | [**`orgize`**](https://github.com/Blood-Libs/orgize) | `v0.1.0` | `github:Blood-Libs/orgize@v0.1.0` | PoiScript/orgize | MIT | Emacs Org-mode flat-arena AST parser with HTML, Org & JSON exporters |
| 67 | [**`rhai`**](https://github.com/Blood-Libs/rhai) | `v0.1.0` | `github:Blood-Libs/rhai@v0.1.0` | rhaiscript/rhai | Apache-2.0 | Rhai embedded scripting language & anti-DoS sandboxed evaluator (80+ stdlib) |
| 68 | [**`syslog-cef`**](https://github.com/Blood-Libs/syslog-cef) | `v0.1.0` | `github:Blood-Libs/syslog-cef@v0.1.0 --name syslog_cef` | RFC 5424/3164 + CEF/LEEF/GELF | MIT | Structured SIEM security log parsers & formatters |
| 69 | [**`fin-ids`**](https://github.com/Blood-Libs/fin-ids) | `v0.1.0` | `github:Blood-Libs/fin-ids@v0.1.0 --name fin_ids` | ISO 13616/9362/6166/17442 + RFB | MIT | Zero-alloc financial & commerce ID validators (89 IBANs, BIC, ISIN, LEI, ISBN, CPF/CNPJ) |
| 70 | [**`bencode-torrent`**](https://github.com/Blood-Libs/bencode-torrent) | `v0.1.0` | `github:Blood-Libs/bencode-torrent@v0.1.0 --name bencode_torrent` | BEP-3 / BEP-9 / BEP-52 | MIT | Zero-alloc Bencode validator, BitTorrent v1/v2/Hybrid .torrent, Merkle & Magnet URI |

---

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, `v0.1.0 → v0.2.0` evolution, methodology, honest caveats, anti-cheat FNV-1a checksums, and Docker reproduction commands.
