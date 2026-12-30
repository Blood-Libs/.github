# Blood-Libs — 100 Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested in CI on both the BIR VM and native LLVM x86_64, verified end-to-end via live remote `blood pkg add`, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **100 libraries** · `1,315` `.blood` files · **`699,524` LOC** · **`100/100` GitHub Actions LLVM CI green** · **`100/100` live remote `blood pkg add` E2E verified** · `0` lint findings · `0 unsafe` · `caps: []` · **0% overlap** with Blood's official `pkg/` registry.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Benchmarked Libraries (#01–#30 · Measured vs Rust `1.101` on Ryzen 9 9950X3D)

| # | Package | Version | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---|---|---|
| 01 | [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `v0.2.0` | `github:Blood-Libs/minijinja@v0.2.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | **Blood 2.17×** | 182.1 KiB (-21%) |
| 02 | [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `v0.2.0` | `github:Blood-Libs/jsonschema@v0.2.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | **Blood 1.77×** | 292.8 KiB *(Rust N/A)* |
| 03 | [**`cel`**](https://github.com/Blood-Libs/cel) | `v0.2.0` | `github:Blood-Libs/cel@v0.2.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 3.49×** | 264.9 KiB (-46%) |
| 04 | [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `v0.2.0` | `github:Blood-Libs/xlsx@v0.2.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.24×** | 214.3 KiB *(Rust N/A)* |
| 05 | [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `v0.2.2` | `github:Blood-Libs/mail-parser@v0.2.2 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | Rust 1.02× *(0.691 vs 0.680 ms)* | 81.4 KiB (-33%) |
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
| 25 | [**`zstd`**](https://github.com/Blood-Libs/zstd) | `v0.2.0` | `github:Blood-Libs/zstd@v0.2.0` | `KillingSpark/zstd-rs` (`ruzstd` 0.9.2) | MIT | **Blood 2.56×** | 24.7 KiB (-47%) |
| 26 | [**`fluent`**](https://github.com/Blood-Libs/fluent) | `v0.1.0` | `github:Blood-Libs/fluent@v0.1.0` | `projectfluent/fluent-rs` (`fluent-bundle` 0.16.0) | Apache-2.0 | **Blood 1.12×** | 78.5 KiB (13%) |
| 27 | [**`unicode-text`**](https://github.com/Blood-Libs/unicode-text) | `v0.2.0` | `github:Blood-Libs/unicode-text@v0.2.0 --name unicode_text` | `unicode-segmentation` + `unicode-normalization` + `unicode-width` | MIT | **Blood 3.19×** | 85.8 KiB (-24%) |
| 28 | [**`kdl`**](https://github.com/Blood-Libs/kdl) | `v0.1.0` | `github:Blood-Libs/kdl@v0.1.0` | `kdl-org/kdl-rs` 6.7.1 | Apache-2.0 | **Blood 26.99×** | 57.7 KiB (-32%) |
| 29 | [**`crdt`**](https://github.com/Blood-Libs/crdt) | `v0.1.0` | `github:Blood-Libs/crdt@v0.1.0` | `rust-crdt/rust-crdt` (`crdts` 7.3.2) | Apache-2.0 | **Blood 1.29×** | 26.6 KiB (3%) |
| 30 | [**`promql`**](https://github.com/Blood-Libs/promql) | `v0.1.0` | `github:Blood-Libs/promql@v0.1.0` | `GreptimeTeam/promql-parser` 0.11.2 | Apache-2.0 | **Blood 3.82×** | 215.6 KiB *(Rust N/A)* |

### Headline Benchmark Findings (#01–#30 · Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native x86_64 speed:** Blood wins **29/30** on Waves 1–3 after the `v0.2.0` SIMD/trie upgrades (`25-zstd` flipped to **Blood 2.56×**, `27-unicode-text` flipped to **Blood 3.19×**, `05-mail-parser v0.2.2` narrowed to `0.691ms` vs `0.680ms` / `1.02×`).
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 30/30 (100%)** vs **Rust 24/30 (80%)** — 6 Rust crates require `wasm-bindgen` / fail freestanding. On the 24 shared WASM pairs, Blood wins **18/24** (including **2.44×** on `zstd` and **3.42×** on `unicode-text`!).
- **Binary & WASM size:** Blood is smaller on **29/30 native ELFs** and **20/24 shared WASM modules** (down to `10.1 KiB` for `uuid-ulid`, `13.3 KiB` for `qrcode`, `19.2 KiB` for `geo-rstar`, and `24.7 KiB` for `zstd`).
- **Peak RSS:** Blood uses less memory on **29/30** libraries.

## Libraries #31–#100 (Waves 4–12 · 70/70 LLVM CI Green & `blood pkg add` Verified — Ryzen Benchmarks Rolling Now)

| # | Package | Version | Install (`blood pkg add`) | Upstream / Standard Reference | License | Description |
|---|---|---|---|---|---|---|
| 30 | [**`promql`**](https://github.com/Blood-Libs/promql) | `v0.1.0` | `github:Blood-Libs/promql@v0.1.0` | `GreptimeTeam/promql-parser` 0.11.2 | Apache-2.0 | **Blood 3.82×** | 215.6 KiB *(Rust N/A)* |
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
| 71 | [**`starlark`**](https://github.com/Blood-Libs/starlark) | `v0.1.0` | `github:Blood-Libs/starlark@v0.1.0` | facebook/starlark-rust | Apache-2.0 | Starlark (Bazel/Buck2) deterministic Python-like config language & sandboxed evaluator |
| 72 | [**`http-sfv`**](https://github.com/Blood-Libs/http-sfv) | `v0.1.0` | `github:Blood-Libs/http-sfv@v0.1.0 --name http_sfv` | undef1nd/sfv + IETF HTTPWG | Apache-2.0 | RFC 9651 Structured Field Values (2,162/2,162 HTTPWG tests) + RFC 9110/8288/6265 headers |
| 73 | [**`dns-wire`**](https://github.com/Blood-Libs/dns-wire) | `v0.1.0` | `github:Blood-Libs/dns-wire@v0.1.0 --name dns_wire` | hickory-dns/hickory-dns | Apache-2.0 | RFC 1035/EDNS0/DNSSEC/SVCB/DoH binary DNS wire codec & Zonefile parser |
| 74 | [**`wit-parser`**](https://github.com/Blood-Libs/wit-parser) | `v0.1.0` | `github:Blood-Libs/wit-parser@v0.1.0 --name wit_parser` | bytecodealliance/wasm-tools | Apache-2.0 | WebAssembly Component Model WIT (.wit) IDL parser, resolver & Canonical ABI SizeAlign |
| 75 | [**`cose`**](https://github.com/Blood-Libs/cose) | `v0.1.0` | `github:Blood-Libs/cose@v0.1.0` | google/coset + RFC 9052/9679 | Apache-2.0 | COSE_Sign1/Sign/Mac0/Encrypt0/Key (Ed25519/HMAC/AEAD) & W3C WebAuthn AuthenticatorData |
| 76 | [**`noodles-bio`**](https://github.com/Blood-Libs/noodles-bio) | `v0.1.0` | `github:Blood-Libs/noodles-bio@v0.1.0 --name noodles_bio` | zaeleus/noodles | MIT | Bioinformatics core parsers & writers: FASTA/FAI, FASTQ Phred, VCF 4.3, GFF3, BED, SAM/CIGAR |
| 77 | [**`rnix`**](https://github.com/Blood-Libs/rnix) | `v0.1.0` | `github:Blood-Libs/rnix@v0.1.0` | NixOS/rnix-parser | MIT | Nix expression language lossless parser, arena AST, formatter & static linter (NIX001–NIX008) |
| 78 | [**`openapi`**](https://github.com/Blood-Libs/openapi) | `v0.1.0` | `github:Blood-Libs/openapi@v0.1.0` | glademiller/openapiv3 + OAS 3.1 | Apache-2.0 | OpenAPI 3.0 & 3.1 JSON+YAML parser, RFC 6901 $ref resolver, validator, linter & router |
| 79 | [**`djot`**](https://github.com/Blood-Libs/djot) | `v0.1.0` | `github:Blood-Libs/djot@v0.1.0` | hellux/jotdown | MIT | Djot markup language parser, attributes, footnotes, tables, smart punctuation & HTML5 renderer |
| 80 | [**`midly`**](https://github.com/Blood-Libs/midly) | `v0.1.0` | `github:Blood-Libs/midly@v0.1.0` | kovaxis/midly | MIT | Standard MIDI File (SMF 0/1/2), RIFF/RMID, live MIDI wire stream & O(log N) TempoMap |
| 81 | [**`flexbuffers`**](https://github.com/Blood-Libs/flexbuffers) | `v0.1.0` | `github:Blood-Libs/flexbuffers@v0.1.0` | google/flatbuffers | Apache-2.0 | Google FlexBuffers zero-copy O(log N) binary reader, key/string-dedup builder & JSON bridge |
| 82 | [**`json-logic`**](https://github.com/Blood-Libs/json-logic) | `v0.1.0` | `github:Blood-Libs/json-logic@v0.1.0 --name json_logic` | GoPlasmatic/datalogic-rs | Apache-2.0 | JSONLogic deterministic business-rules flat-arena compiler, optimizer & trace explainer |
| 83 | [**`totp-otp`**](https://github.com/Blood-Libs/totp-otp) | `v0.1.0` | `github:Blood-Libs/totp-otp@v0.1.0 --name totp_otp` | constantoine/totp-rs + RFC 6238 | MIT | Constant-time zero-alloc HOTP/TOTP (SHA-1/256/512), otpauth://, Google Auth migration & Steam Guard |
| 84 | [**`mvt-polyline`**](https://github.com/Blood-Libs/mvt-polyline) | `v0.1.0` | `github:Blood-Libs/mvt-polyline@v0.1.0 --name mvt_polyline` | georust/polyline + MVT v2.1 | Apache-2.0 | Mapbox Vector Tiles v2.1 Protobuf codec, Google Polyline 5/6 & Slippy Tile/Quadkey/Mercator |
| 85 | [**`ldap-scim`**](https://github.com/Blood-Libs/ldap-scim) | `v0.1.0` | `github:Blood-Libs/ldap-scim@v0.1.0 --name ldap_scim` | IETF RFC 4514/4515/2849/7644 | MIT | Zero-alloc LDAP DN, LDAP Search Filter, LDIF & SCIM 2.0 Filter + PatchOp engine |
| 86 | [**`vtt-srt`**](https://github.com/Blood-Libs/vtt-srt) | `v0.1.0` | `github:Blood-Libs/vtt-srt@v0.1.0 --name vtt_srt` | W3C WebVTT + SubRip + ASS v4+ | MIT | Subtitle parser, cross-converter, framerate scaler, overlap fixer & CPS validator |
| 87 | [**`graphviz-dot`**](https://github.com/Blood-Libs/graphviz-dot) | `v0.1.0` | `github:Blood-Libs/graphviz-dot@v0.1.0 --name graphviz_dot` | Graphviz DOT Grammar | MIT | DOT parser (HTML labels/ports/subgraphs), Tarjan SCC/Kahn/BFS analyzer & Mermaid/JSON exporter |
| 88 | [**`stl-obj-gcode`**](https://github.com/Blood-Libs/stl-obj-gcode) | `v0.1.0` | `github:Blood-Libs/stl-obj-gcode@v0.1.0 --name stl_obj_gcode` | STL + Wavefront OBJ/MTL + RS-274 | MIT | Binary/ASCII STL (volume/area/watertight manifold), OBJ/MTL & G-code print simulator |
| 89 | [**`fix-protocol`**](https://github.com/Blood-Libs/fix-protocol) | `v0.1.0` | `github:Blood-Libs/fix-protocol@v0.1.0 --name fix_protocol` | FIX 4.2/4.4/5.0/FIXT.1.1 | MIT | Zero-alloc FIX SOH wire framer/checksum, 128-bit FixDecimal, 18 RawData pairs & repeating groups |
| 90 | [**`dmarc-spf-dkim`**](https://github.com/Blood-Libs/dmarc-spf-dkim) | `v0.1.0` | `github:Blood-Libs/dmarc-spf-dkim@v0.1.0 --name dmarc_spf_dkim` | RFC 7208/6376/8463/7489/8601/8617 | MIT | SPF macros/evaluator, DKIM canonicalizer & RFC 8463 Ed25519 sign/verify, DMARC & ARC |
| 91 | [**`hl7-v2`**](https://github.com/Blood-Libs/hl7-v2) | `v0.1.0` | `github:Blood-Libs/hl7-v2@v0.1.0 --name hl7_v2` | HL7 v2.x + MLLP | MIT | Clinical healthcare HL7 v2.x parser, zero-alloc MLLP framer, typed segments, ACK & JSON bridge |
| 92 | [**`edi-x12-edifact`**](https://github.com/Blood-Libs/edi-x12-edifact) | `v0.1.0` | `github:Blood-Libs/edi-x12-edifact@v0.1.0 --name edi_x12_edifact` | ASC X12 + ISO 9735 UN/EDIFACT | MIT | Zero-alloc envelope prober, X12/EDIFACT parser, control-count validator, 997 ACK & JSON bridge |
| 93 | [**`exif-tiff`**](https://github.com/Blood-Libs/exif-tiff) | `v0.1.0` | `github:Blood-Libs/exif-tiff@v0.1.0 --name exif_tiff` | JEITA Exif 2.32 + TIFF 6.0 + IPTC | MIT | Zero-decode EXIF/TIFF/GPS WGS84/IPTC extractor (JPEG/TIFF/PNG/WebP) & JPEG privacy stripper |
| 94 | [**`css-syntax`**](https://github.com/Blood-Libs/css-syntax) | `v0.1.0` | `github:Blood-Libs/css-syntax@v0.1.0 --name css_syntax` | W3C CSS Syntax L3 + Selectors L4 | MIT | CSS3 tokenizer/parser, Nesting, Selectors L4 specificity, idempotent minifier & --var resolver |
| 95 | [**`asciidoc`**](https://github.com/Blood-Libs/asciidoc) | `v0.1.0` | `github:Blood-Libs/asciidoc@v0.1.0` | Eclipse AsciiDoc Spec | MIT | AsciiDoc parser, document attributes/ifdef, admonitions, tables, callouts & HTML5/DocBook5/JSON |
| 96 | [**`mgrs-utm`**](https://github.com/Blood-Libs/mgrs-utm) | `v0.1.0` | `github:Blood-Libs/mgrs-utm@v0.1.0 --name mgrs_utm` | NGA WGS84 + TM 8358.2 + Vincenty | MIT | 21 zero-alloc geodetic functions: Karney UTM/UPS, MGRS (Norway/Svalbard/polar), Maidenhead & DMS |
| 97 | [**`mqtt-stomp`**](https://github.com/Blood-Libs/mqtt-stomp) | `v0.1.0` | `github:Blood-Libs/mqtt-stomp@v0.1.0 --name mqtt_stomp` | OASIS MQTT 3.1.1/5.0 + STOMP 1.2 | MIT | All 15 MQTT packets & 27 v5 properties, zero-alloc +/# topic matcher & STOMP 1.2 framing |
| 98 | [**`sip-sdp`**](https://github.com/Blood-Libs/sip-sdp) | `v0.1.0` | `github:Blood-Libs/sip-sdp@v0.1.0 --name sip_sdp` | IETF RFC 3261 + RFC 8866 WebRTC | MIT | Sans-I/O SIP + Digest Auth (MD5/SHA-256) & WebRTC SDP (ICE/DTLS/BUNDLE/rtpmap/fmtp) |
| 99 | [**`chess-pgn-fen`**](https://github.com/Blood-Libs/chess-pgn-fen) | `v0.1.0` | `github:Blood-Libs/chess-pgn-fen@v0.1.0 --name chess_pgn_fen` | FIDE + PGN + FEN + UCI + CPW Perft | MIT | Zero-alloc bitboard legal chess engine (all 6 CPW Perft exact), FEN, PGN (SAN/RAV/NAG) & UCI |
| 100 | [**`wasmi`**](https://github.com/Blood-Libs/wasmi) | `v0.1.0` | `github:Blood-Libs/wasmi@v0.1.0` | W3C WebAssembly 1.0 + wasmi-labs/wasmi | Apache-2.0 | Pure-Blood WebAssembly 1.0 Core sandboxed bytecode interpreter with deterministic fuel metering |

---

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, methodology, honest caveats, anti-cheat FNV-1a checksums, and Docker reproduction commands.
