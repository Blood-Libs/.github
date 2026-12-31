# Blood-Libs — Pure Blood Libraries (`v0.0.26`)

Independent, capability-free (**`caps: []`**), zero-**`unsafe`** ports of foundational open-source libraries for the [Blood](https://github.com/anomalyco/blood) programming language — tested in CI on both the BIR VM and native LLVM x86_64, and compiled cleanly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

- **340 libraries** · `3,659` `.blood` files · **`1,992,720` LOC** · **`12,050/12,050` native LLVM tests passing** (`547.3s` total) · `0` lint findings · `0 unsafe` · `caps: []`.
- **Reproducible benchmarks vs Rust `1.101`** (Native x86_64 + WASM32 + size + RSS + FNV-1a parity): [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Packages

| # | Package | Version | Install (`blood pkg add`) | Upstream Reference | License | Native vs Rust | WASM32 (`Oz` gz) |
|---|---|---|---|---|---|---|---|
| 01 | [**`minijinja`**](https://github.com/Blood-Libs/minijinja) | `v0.2.0` | `github:Blood-Libs/minijinja@v0.2.0` | `mitsuhiko/minijinja` 3.1.0 | Apache-2.0 | **Blood 2.17×** | 182.1 KiB (-21%) |
| 02 | [**`jsonschema`**](https://github.com/Blood-Libs/jsonschema) | `v0.2.0` | `github:Blood-Libs/jsonschema@v0.2.0` | `Stranger6667/jsonschema` 0.68.0 | MIT | **Blood 1.77×** | 292.8 KiB *(Rust N/A)* |
| 03 | [**`cel`**](https://github.com/Blood-Libs/cel) | `v0.2.0` | `github:Blood-Libs/cel@v0.2.0` | `cel-rust/cel-rust` 0.16.0 | MIT | **Blood 3.49×** | 264.9 KiB (-46%) |
| 04 | [**`xlsx`**](https://github.com/Blood-Libs/xlsx) | `v0.2.0` | `github:Blood-Libs/xlsx@v0.2.0` | `calamine` 0.41.0 + `rust_xlsxwriter` 0.107.0 | MIT | **Blood 1.24×** | 214.3 KiB *(Rust N/A)* |
| 05 | [**`mail-parser`**](https://github.com/Blood-Libs/mail-parser) | `v0.2.4` | `github:Blood-Libs/mail-parser@v0.2.4 --name mail_parser` | `stalwartlabs/mail-parser` 1.1.2 | Apache-2.0 | **Blood 1.03×** | 83.6 KiB (-31%) |
| 06 | [**`web-feeds`**](https://github.com/Blood-Libs/web-feeds) | `v0.2.0` | `github:Blood-Libs/web-feeds@v0.2.0 --name web_feeds` | `feed-rs` 3.1.1 + `texting_robots` 0.2.2 | MIT | **Blood 4.99×** | 177.4 KiB *(Rust N/A)* |
| 07 | [**`sqlparser`**](https://github.com/Blood-Libs/sqlparser) | `v0.2.0` | `github:Blood-Libs/sqlparser@v0.2.0` | `apache/datafusion-sqlparser-rs` 0.64.0 | Apache-2.0 | **Blood 6.53×** | 56.8 KiB (-88%) |
| 08 | [**`taffy`**](https://github.com/Blood-Libs/taffy) | `v0.2.0` | `github:Blood-Libs/taffy@v0.2.0` | `DioxusLabs/taffy` 0.17.0 | MIT | **Blood 1.18×** | 49.7 KiB (-48%) |
| 09 | [**`rrule`**](https://github.com/Blood-Libs/rrule) | `v0.2.0` | `github:Blood-Libs/rrule@v0.2.0` | `rrule-rs/rrule` 0.14.0 | Apache-2.0 | **Blood 3.60×** | 68.2 KiB *(Rust N/A)* |
| 10 | [**`acp`**](https://github.com/Blood-Libs/acp) | `v0.2.0` | `github:Blood-Libs/acp@v0.2.0` | `agent-client-protocol-schema` 1.26.1 + `serde_json` | Apache-2.0 | **Blood 1.81×** | 169.3 KiB (-24%) |
| 11 | [**`tantivy`**](https://github.com/Blood-Libs/tantivy) | `v0.2.0` | `github:Blood-Libs/tantivy@v0.2.0` | `quickwit-oss/tantivy` 0.28.0-dev | MIT | **Blood 2.81×** | 130.2 KiB *(Rust N/A)* |
| 12 | [**`oxc-parser`**](https://github.com/Blood-Libs/oxc-parser) | `v0.2.1` | `github:Blood-Libs/oxc-parser@v0.2.1 --name oxc_parser` | `oxc-project/oxc` (`oxc_parser` 0.165.1) | MIT | **Blood 1.26×** | 80.6 KiB (-63%) |
| 13 | [**`geo-rstar`**](https://github.com/Blood-Libs/geo-rstar) | `v0.2.1` | `github:Blood-Libs/geo-rstar@v0.2.1 --name geo_rstar` | `georust/geo` 0.34.0 + `georust/rstar` 0.14.0 | MIT | **Blood 1.14×** | 19.2 KiB (-31%) |
| 14 | [**`xml-encoding`**](https://github.com/Blood-Libs/xml-encoding) | `v0.2.0` | `github:Blood-Libs/xml-encoding@v0.2.0 --name xml_encoding` | `roxmltree` 0.21.3 + `encoding_rs` 0.8.44 | Apache-2.0 | **Blood 1.17×** | 87.7 KiB (-43%) |
| 15 | [**`jaq`**](https://github.com/Blood-Libs/jaq) | `v0.1.0` | `github:Blood-Libs/jaq@v0.1.0` | `01mf02/jaq` 3.1.2 (`jaq-core`/`jaq-std`/`jaq-json`) | MIT | **Blood 11.24×** | 423.3 KiB (+91%) |
| 16 | [**`whatwg-url`**](https://github.com/Blood-Libs/whatwg-url) | `v0.2.0` | `github:Blood-Libs/whatwg-url@v0.2.0 --name whatwg_url` | `servo/rust-url` (`url` 2.5.x + `idna` 1.1.0) | MIT | **Blood 1.67×** | 41.9 KiB (-50%) |
| 17 | [**`tiktoken`**](https://github.com/Blood-Libs/tiktoken) | `v0.1.0` | `github:Blood-Libs/tiktoken@v0.1.0` | `openai/tiktoken` 0.14.0 | MIT | **Blood 4.56×** | 50.8 KiB (-85%) |
| 18 | [**`graphql-parser`**](https://github.com/Blood-Libs/graphql-parser) | `v0.1.0` | `github:Blood-Libs/graphql-parser@v0.1.0 --name graphql_parser` | `graphql-rust/graphql-parser` 0.4.1 | MIT | **Blood 3.03×** | 55.1 KiB (-37%) |
| 19 | [**`hcl`**](https://github.com/Blood-Libs/hcl) | `v0.1.0` | `github:Blood-Libs/hcl@v0.1.0` | `martinohmann/hcl-rs` (`hcl-rs` 0.19.x) | Apache-2.0 | **Blood 2.13×** | 65.0 KiB (-40%) |
| 20 | [**`qrcode`**](https://github.com/Blood-Libs/qrcode) | `v0.2.0` | `github:Blood-Libs/qrcode@v0.2.0` | `kennytm/qrcode-rust` 0.15.0 | MIT | **Blood 64.52×** | 18.3 KiB (-13%) |
| 21 | [**`wasmparser`**](https://github.com/Blood-Libs/wasmparser) | `v0.2.0` | `github:Blood-Libs/wasmparser@v0.2.0` | `bytecodealliance/wasm-tools` (`wasmparser` 0.246.x) | Apache-2.0 | **Blood 1.43×** | 39.8 KiB (-61%) |
| 22 | [**`fst`**](https://github.com/Blood-Libs/fst) | `v0.2.0` | `github:Blood-Libs/fst@v0.2.0` | `BurntSushi/fst` 0.4.7 | MIT | **Blood 2.34×** | 60.7 KiB (+16%) |
| 23 | [**`jsonpath`**](https://github.com/Blood-Libs/jsonpath) | `v0.1.0` | `github:Blood-Libs/jsonpath@v0.1.0` | `serde_json_path` 0.7.2 + `json-patch` 5.0.0 | MIT | **Blood 10.53×** | 222.3 KiB (-37%) |
| 24 | [**`uuid-ulid`**](https://github.com/Blood-Libs/uuid-ulid) | `v0.2.0` | `github:Blood-Libs/uuid-ulid@v0.2.0 --name uuid_ulid` | `uuid-rs/uuid` 1.30 + `dylanhart/ulid-rs` 3.0 | MIT | **Blood 1.41×** | 9.5 KiB (-25%) |
| 25 | [**`zstd`**](https://github.com/Blood-Libs/zstd) | `v0.2.0` | `github:Blood-Libs/zstd@v0.2.0` | `KillingSpark/zstd-rs` (`ruzstd` 0.9.2) | MIT | **Blood 2.56×** | 24.7 KiB (-47%) |
| 26 | [**`fluent`**](https://github.com/Blood-Libs/fluent) | `v0.2.0` | `github:Blood-Libs/fluent@v0.2.0` | `projectfluent/fluent-rs` (`fluent-bundle` 0.16.0) | Apache-2.0 | **Blood 1.34×** | 84.2 KiB (+21%) |
| 27 | [**`unicode-text`**](https://github.com/Blood-Libs/unicode-text) | `v0.2.0` | `github:Blood-Libs/unicode-text@v0.2.0 --name unicode_text` | `unicode-segmentation` 1.14 + `unicode-normalization` 0.1.26 + `unicode-width` 0.2.3 | MIT | **Blood 3.19×** | 85.8 KiB (-24%) |
| 28 | [**`kdl`**](https://github.com/Blood-Libs/kdl) | `v0.1.0` | `github:Blood-Libs/kdl@v0.1.0` | `kdl-org/kdl-rs` 6.7.1 | Apache-2.0 | **Blood 26.99×** | 57.7 KiB (-32%) |
| 29 | [**`crdt`**](https://github.com/Blood-Libs/crdt) | `v0.2.0` | `github:Blood-Libs/crdt@v0.2.0` | `rust-crdt/rust-crdt` (`crdts` 7.3.2) | Apache-2.0 | **Blood 8.21×** | 19.9 KiB (-23%) |
| 30 | [**`promql`**](https://github.com/Blood-Libs/promql) | `v0.1.0` | `github:Blood-Libs/promql@v0.1.0` | `GreptimeTeam/promql-parser` 0.11.2 | Apache-2.0 | **Blood 3.82×** | 215.6 KiB *(Rust N/A)* |
| 31 | [**`ron`**](https://github.com/Blood-Libs/ron) | `v0.1.0` | `github:Blood-Libs/ron@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 1.99×** | 57.3 KiB (-23%) |
| 32 | [**`handlebars`**](https://github.com/Blood-Libs/handlebars) | `v0.1.0` | `github:Blood-Libs/handlebars@v0.1.0` | `serde_json` 1 | MIT | **Blood 1.70×** | 98.8 KiB (-2%) |
| 33 | [**`calcard`**](https://github.com/Blood-Libs/calcard) | `v0.1.0` | `github:Blood-Libs/calcard@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 2.01×** | 75.9 KiB *(Rust N/A)* |
| 34 | [**`bson`**](https://github.com/Blood-Libs/bson) | `v0.1.0` | `github:Blood-Libs/bson@v0.1.0` | upstream Rust crate | MIT | **Blood 1.57×** | 25.1 KiB *(Rust N/A)* |
| 35 | [**`jmespath`**](https://github.com/Blood-Libs/jmespath) | `v0.2.0` | `github:Blood-Libs/jmespath@v0.2.0` | upstream Rust crate | MIT | Rust 2.12× | 136.3 KiB (+141%) |
| 36 | [**`base58-bech32`**](https://github.com/Blood-Libs/base58-bech32) | `v0.1.0` | `github:Blood-Libs/base58-bech32@v0.1.0 --name base58_bech32` | upstream Rust crate | MIT | **Blood 7.10×** | 14.8 KiB (-34%) |
| 37 | [**`postcard`**](https://github.com/Blood-Libs/postcard) | `v0.1.0` | `github:Blood-Libs/postcard@v0.1.0` | `serde` 1.0.228 | Apache-2.0 | **Blood 1.62×** | 13.9 KiB (+21%) |
| 38 | [**`avro`**](https://github.com/Blood-Libs/avro) | `v0.1.0` | `github:Blood-Libs/avro@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 2.83×** | 79.7 KiB (-50%) |
| 39 | [**`liquid`**](https://github.com/Blood-Libs/liquid) | `v0.1.0` | `github:Blood-Libs/liquid@v0.1.0` | `serde_json` 1 | MIT | **Blood 5.69×** | 138.0 KiB (-71%) |
| 40 | [**`casbin`**](https://github.com/Blood-Libs/casbin) | `v0.2.0` | `github:Blood-Libs/casbin@v0.2.0` | upstream Rust crate | Apache-2.0 | **Blood 31.45×** | 283.9 KiB *(Rust N/A)* |
| 41 | [**`prql`**](https://github.com/Blood-Libs/prql) | `v0.1.0` | `github:Blood-Libs/prql@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 52.84×** | 147.2 KiB *(Rust N/A)* |
| 42 | [**`json5`**](https://github.com/Blood-Libs/json5) | `v0.1.0` | `github:Blood-Libs/json5@v0.1.0` | `serde_json` 1 | MIT | **Blood 2.90×** | 37.5 KiB (-8%) |
| 43 | [**`textwrap`**](https://github.com/Blood-Libs/textwrap) | `v0.1.0` | `github:Blood-Libs/textwrap@v0.1.0` | upstream Rust crate | MIT | **Blood 1.46×** | 23.7 KiB (-7%) |
| 44 | [**`spdx`**](https://github.com/Blood-Libs/spdx) | `v0.1.0` | `github:Blood-Libs/spdx@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 1.29×** | 28.5 KiB (-29%) |
| 45 | [**`html5`**](https://github.com/Blood-Libs/html5) | `v0.1.0` | `github:Blood-Libs/html5@v0.1.0` | upstream Rust crate | MIT | **Blood 2.81×** | 71.4 KiB (-62%) |
| 46 | [**`geohash-olc`**](https://github.com/Blood-Libs/geohash-olc) | `v0.2.0` | `github:Blood-Libs/geohash-olc@v0.2.0 --name geohash_olc` | `geo` 0.30.0 | Apache-2.0 | **Blood 4.58×** | 12.1 KiB (-49%) |
| 47 | [**`raft`**](https://github.com/Blood-Libs/raft) | `v0.1.0` | `github:Blood-Libs/raft@v0.1.0` | `slog` 2 | Apache-2.0 | **Blood 1.39×** | 30.4 KiB *(Rust N/A)* |
| 48 | [**`rego`**](https://github.com/Blood-Libs/rego) | `v0.2.0` | `github:Blood-Libs/rego@v0.2.0` | upstream Rust crate | Apache-2.0 | **Blood 20.06×** | 370.4 KiB (-8%) |
| 49 | [**`jsonnet`**](https://github.com/Blood-Libs/jsonnet) | `v0.2.0` | `github:Blood-Libs/jsonnet@v0.2.0` | upstream Rust crate | MIT | **Blood 3.05×** | 256.4 KiB (-42%) |
| 50 | [**`ion`**](https://github.com/Blood-Libs/ion) | `v0.1.0` | `github:Blood-Libs/ion@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 2.04×** | 65.6 KiB (-54%) |
| 51 | [**`ini`**](https://github.com/Blood-Libs/ini) | `v0.1.0` | `github:Blood-Libs/ini@v0.1.0` | upstream Rust crate | MIT | **Blood 1.21×** | 16.7 KiB (-38%) |
| 52 | [**`sexpr-edn`**](https://github.com/Blood-Libs/sexpr-edn) | `v0.1.0` | `github:Blood-Libs/sexpr-edn@v0.1.0 --name sexpr_edn` | upstream Rust crate | Apache-2.0 | **Blood 2.09×** | 47.5 KiB (-37%) |
| 53 | [**`uri-template`**](https://github.com/Blood-Libs/uri-template) | `v0.1.0` | `github:Blood-Libs/uri-template@v0.1.0 --name uri_template` | `iri-string` 0.7.17 | Apache-2.0 | **Blood 2.55×** | 27.7 KiB (-31%) |
| 54 | [**`phf`**](https://github.com/Blood-Libs/phf) | `v0.2.0` | `github:Blood-Libs/phf@v0.2.0` | upstream Rust crate | MIT | **Blood 1.35×** | 15.9 KiB (+31%) |
| 55 | [**`wkt-wkb`**](https://github.com/Blood-Libs/wkt-wkb) | `v0.1.0` | `github:Blood-Libs/wkt-wkb@v0.1.0 --name wkt_wkb` | upstream Rust crate | Apache-2.0 | **Blood 1.27×** | 28.0 KiB (-14%) |
| 56 | [**`ssh-key`**](https://github.com/Blood-Libs/ssh-key) | `v0.1.0` | `github:Blood-Libs/ssh-key@v0.1.0 --name ssh_key` | upstream Rust crate | Apache-2.0 | **Blood 1.78×** | 19.8 KiB (-51%) |
| 57 | [**`cddl`**](https://github.com/Blood-Libs/cddl) | `v0.1.0` | `github:Blood-Libs/cddl@v0.1.0` | `serde_json` 1.0 | MIT | **Blood 18.50×** | 322.2 KiB *(Rust N/A)* |
| 58 | [**`biblatex`**](https://github.com/Blood-Libs/biblatex) | `v0.2.0` | `github:Blood-Libs/biblatex@v0.2.0` | upstream Rust crate | Apache-2.0 | **Blood 5.10×** | 82.6 KiB (+25%) |
| 59 | [**`pest`**](https://github.com/Blood-Libs/pest) | `v0.1.0` | `github:Blood-Libs/pest@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 1.80×** | 55.5 KiB (-56%) |
| 60 | [**`capnp`**](https://github.com/Blood-Libs/capnp) | `v0.2.0` | `github:Blood-Libs/capnp@v0.2.0` | upstream Rust crate | MIT | **Blood 1.29×** | 17.9 KiB (-37%) |
| 61 | [**`purl-cpe`**](https://github.com/Blood-Libs/purl-cpe) | `v0.1.0` | `github:Blood-Libs/purl-cpe@v0.1.0 --name purl_cpe` | `packageurl` 0.7.1 + `cpe-nistir` 0.1.0 | MIT | **Blood 2.22×** | 27.7 KiB (-29%) |
| 62 | [**`jiff`**](https://github.com/Blood-Libs/jiff) | `v0.2.0` | `github:Blood-Libs/jiff@v0.2.0` | upstream Rust crate | Unlicense | **Blood 1.37×** | 20.0 KiB (-75%) |
| 63 | [**`wat`**](https://github.com/Blood-Libs/wat) | `v0.1.0` | `github:Blood-Libs/wat@v0.1.0` | upstream Rust crate | Apache-2.0 | **Blood 2.29×** | 85.7 KiB (-39%) |
| 64 | [**`pep440-pep508`**](https://github.com/Blood-Libs/pep440-pep508) | `v0.1.0` | `github:Blood-Libs/pep440-pep508@v0.1.0 --name pep440_pep508` | `pep440_rs` 0.7.3 + `pep508_rs` 0.9.2 | Apache-2.0 | **Blood 6.02×** | 34.1 KiB (-92%) |
| 65 | [**`dockerfile`**](https://github.com/Blood-Libs/dockerfile) | `v0.1.0` | `github:Blood-Libs/dockerfile@v0.1.0` | `dockerfile-parser` 0.9.0 | MIT | **Blood 2.34×** | 42.6 KiB (-86%) |
| 66 | [**`orgize`**](https://github.com/Blood-Libs/orgize) | `v0.1.0` | `github:Blood-Libs/orgize@v0.1.0` | `orgize` 0.10.0-alpha.10 | MIT | **Blood 3.94×** | 66.5 KiB (-18%) |
| 67 | [**`rhai`**](https://github.com/Blood-Libs/rhai) | `v0.1.0` | `github:Blood-Libs/rhai@v0.1.0` | `rhai` 1.28.0 | Apache-2.0 | **Blood 1.10×** | 182.0 KiB (-48%) |
| 68 | [**`syslog-cef`**](https://github.com/Blood-Libs/syslog-cef) | `v0.1.0` | `github:Blood-Libs/syslog-cef@v0.1.0 --name syslog_cef` | `jiff` 1.1 + `syslog_loose` 0.24.0 | Apache-2.0 | **Blood 1.54×** | 13.2 KiB (-90%) |
| 69 | [**`fin-ids`**](https://github.com/Blood-Libs/fin-ids) | `v0.1.0` | `github:Blood-Libs/fin-ids@v0.1.0 --name fin_ids` | `iban_validate` 5.0.1 + `isin` 0.1.19 + `luhn` 1.0.2 | MIT | **Blood 1.43×** | 4.1 KiB (-74%) |
| 70 | [**`bencode-torrent`**](https://github.com/Blood-Libs/bencode-torrent) | `v0.1.0` | `github:Blood-Libs/bencode-torrent@v0.1.0 --name bencode_torrent` | `bendy` 0.6.1 | MIT | **Blood 1.93×** | 8.0 KiB (-57%) |
| 71 | [**`starlark`**](https://github.com/Blood-Libs/starlark) | `v0.1.0` | `github:Blood-Libs/starlark@v0.1.0` | `starlark` 0.14.3 | Apache-2.0 | **Blood 1.01×** | 181.6 KiB *(Rust N/A)* |
| 72 | [**`http-sfv`**](https://github.com/Blood-Libs/http-sfv) | `v0.1.0` | `github:Blood-Libs/http-sfv@v0.1.0 --name http_sfv` | `sfv` 0.17.0 | Apache-2.0 | **Blood 1.62×** | 22.9 KiB (-12%) |
| 73 | [**`dns-wire`**](https://github.com/Blood-Libs/dns-wire) | `v0.1.0` | `github:Blood-Libs/dns-wire@v0.1.0 --name dns_wire` | `hickory-proto` 0.26.4 + `critical-section` 1.2 | Apache-2.0 | **Blood 2.15×** | 26.2 KiB (-77%) |
| 74 | [**`wit-parser`**](https://github.com/Blood-Libs/wit-parser) | `v0.1.0` | `github:Blood-Libs/wit-parser@v0.1.0 --name wit_parser` | `wit-parser` 0.264.0 | Apache-2.0 | **Blood 1.52×** | 109.4 KiB (-18%) |
| 75 | [**`cose`**](https://github.com/Blood-Libs/cose) | `v0.1.0` | `github:Blood-Libs/cose@v0.1.0` | `coset` 0.4.2 | Apache-2.0 | **Blood 1.47×** | 33.9 KiB (-36%) |
| 76 | [**`noodles-bio`**](https://github.com/Blood-Libs/noodles-bio) | `v0.1.0` | `github:Blood-Libs/noodles-bio@v0.1.0 --name noodles_bio` | `noodles-fasta` 0.71.0 + `noodles-fastq` 0.24.0 + `noodles-vcf` 0.99.0 | MIT | **Blood 2.00×** | 42.9 KiB (-59%) |
| 77 | [**`rnix`**](https://github.com/Blood-Libs/rnix) | `v0.1.0` | `github:Blood-Libs/rnix@v0.1.0` | `rnix` 0.15.1 | MIT | **Blood 2.70×** | 28.8 KiB (+12%) |
| 78 | [**`openapi`**](https://github.com/Blood-Libs/openapi) | `v0.1.0` | `github:Blood-Libs/openapi@v0.1.0` | `openapiv3` 2.2.0 | Apache-2.0 | **Blood 1.36×** | 116.2 KiB (-28%) |
| 79 | [**`djot`**](https://github.com/Blood-Libs/djot) | `v0.2.0` | `github:Blood-Libs/djot@v0.2.0` | `jotdown` 0.10.0 | MIT | **Blood 1.65×** | 60.1 KiB (+15%) |
| 80 | [**`midly`**](https://github.com/Blood-Libs/midly) | `v0.2.0` | `github:Blood-Libs/midly@v0.2.0` | `midly` 0.5.3 | MIT | **Blood 1.04×** | 6.8 KiB (-39%) |
| 81 | [**`flexbuffers`**](https://github.com/Blood-Libs/flexbuffers) | `v0.2.0` | `github:Blood-Libs/flexbuffers@v0.2.0` | `flexbuffers` 26.12.11 | Apache-2.0 | **Blood 1.06×** | 11.8 KiB (+10%) |
| 82 | [**`json-logic`**](https://github.com/Blood-Libs/json-logic) | `v0.2.0` | `github:Blood-Libs/json-logic@v0.2.0 --name json_logic` | `datalogic-rs` 5.10.0 | Apache-2.0 | Rust 1.56× | 118.5 KiB (-61%) |
| 83 | [**`totp-otp`**](https://github.com/Blood-Libs/totp-otp) | `v0.2.0` | `github:Blood-Libs/totp-otp@v0.2.0 --name totp_otp` | `totp-rs` 6.0.0 | MIT | **Blood 1.65×** | 35.3 KiB (-62%) |
| 84 | [**`mvt-polyline`**](https://github.com/Blood-Libs/mvt-polyline) | `v0.2.0` | `github:Blood-Libs/mvt-polyline@v0.2.0 --name mvt_polyline` | `polyline` 0.11.0 | Apache-2.0 | **Blood 1.37×** | 9.0 KiB (+1%) |
| 85 | [**`ldap-scim`**](https://github.com/Blood-Libs/ldap-scim) | `v0.1.0` | `github:Blood-Libs/ldap-scim@v0.1.0 --name ldap_scim` | `scim_v2` 1.1.0 | MIT | **Blood 17.02×** | 14.8 KiB (-93%) |
| 86 | [**`vtt-srt`**](https://github.com/Blood-Libs/vtt-srt) | `v0.2.0` | `github:Blood-Libs/vtt-srt@v0.2.0 --name vtt_srt` | `srtparse` 0.3.0 | MIT | **Blood 1.84×** | 18.3 KiB (+12%) |
| 87 | [**`graphviz-dot`**](https://github.com/Blood-Libs/graphviz-dot) | `v0.1.0` | `github:Blood-Libs/graphviz-dot@v0.1.0 --name graphviz_dot` | `layout-rs` 0.1.3 | MIT | **Blood 2.07×** | 18.2 KiB (+50%) |
| 88 | [**`stl-obj-gcode`**](https://github.com/Blood-Libs/stl-obj-gcode) | `v0.1.0` | `github:Blood-Libs/stl-obj-gcode@v0.1.0 --name stl_obj_gcode` | `stl_io` 0.11.1 | MIT | **Blood 1.09×** | 28.2 KiB (-39%) |
| 89 | [**`fix-protocol`**](https://github.com/Blood-Libs/fix-protocol) | `v0.1.0` | `github:Blood-Libs/fix-protocol@v0.1.0 --name fix_protocol` | `ironfix-tagvalue` 0.6.0 | MIT | **Blood 1.82×** | 3.0 KiB (-75%) |
| 90 | [**`dmarc-spf-dkim`**](https://github.com/Blood-Libs/dmarc-spf-dkim) | `v0.2.0` | `github:Blood-Libs/dmarc-spf-dkim@v0.2.0 --name dmarc_spf_dkim` | `mailrs-spf` 3.0.0 | MIT | **Blood 1.61×** | 12.9 KiB (-33%) |
| 91 | [**`hl7-v2`**](https://github.com/Blood-Libs/hl7-v2) | `v0.1.0` | `github:Blood-Libs/hl7-v2@v0.1.0 --name hl7_v2` | `hl7-parser` 0.3.0 | MIT | **Blood 1.60×** | 12.3 KiB (-34%) |
| 92 | [**`edi-x12-edifact`**](https://github.com/Blood-Libs/edi-x12-edifact) | `v0.2.0` | `github:Blood-Libs/edi-x12-edifact@v0.2.0 --name edi_x12_edifact` | `edi` 0.4.0 | MIT | **Blood 1.92×** | 18.3 KiB (-50%) |
| 93 | [**`exif-tiff`**](https://github.com/Blood-Libs/exif-tiff) | `v0.1.0` | `github:Blood-Libs/exif-tiff@v0.1.0 --name exif_tiff` | `kamadak-exif` 0.6.2 | MIT | **Blood 2.65×** | 11.5 KiB (-60%) |
| 94 | [**`css-syntax`**](https://github.com/Blood-Libs/css-syntax) | `v0.2.0` | `github:Blood-Libs/css-syntax@v0.2.0 --name css_syntax` | `cssparser` 0.38.0 | MIT | Rust 1.93× | 46.7 KiB (+98%) |
| 95 | [**`asciidoc`**](https://github.com/Blood-Libs/asciidoc) | `v0.1.0` | `github:Blood-Libs/asciidoc@v0.1.0` | `asciidork-ast` 0.38.0 + `asciidork-parser` 0.38.2 | MIT | **Blood 1.46×** | 108.6 KiB (-75%) |
| 96 | [**`mgrs-utm`**](https://github.com/Blood-Libs/mgrs-utm) | `v0.2.0` | `github:Blood-Libs/mgrs-utm@v0.2.0 --name mgrs_utm` | `geoconvert` 1.0.2 | MIT | **Blood 2.29×** | 11.9 KiB (-69%) |
| 97 | [**`mqtt-stomp`**](https://github.com/Blood-Libs/mqtt-stomp) | `v0.2.1` | `github:Blood-Libs/mqtt-stomp@v0.2.1 --name mqtt_stomp` | `bytes` 1 + `mqttbytes` 0.6.0 | MIT | Rust 1.13× | 13.6 KiB (+4%) |
| 98 | [**`sip-sdp`**](https://github.com/Blood-Libs/sip-sdp) | `v0.1.0` | `github:Blood-Libs/sip-sdp@v0.1.0 --name sip_sdp` | `sdp-types` 0.3.2 | MIT | **Blood 2.20×** | 18.8 KiB (-38%) |
| 99 | [**`chess-pgn-fen`**](https://github.com/Blood-Libs/chess-pgn-fen) | `v0.2.0` | `github:Blood-Libs/chess-pgn-fen@v0.2.0 --name chess_pgn_fen` | `cozy-chess` 0.3.4 | MIT | **Blood 2.72×** | 21.7 KiB (-85%) |
| 100 | [**`wasmi`**](https://github.com/Blood-Libs/wasmi) | `v0.2.0` | `github:Blood-Libs/wasmi@v0.2.0` | `wasmi` 2.0.6 | Apache-2.0 | Rust 1.06× | 74.9 KiB (-70%) |
| 101 | [**`bincode`**](https://github.com/Blood-Libs/bincode) | `v0.1.0` | `github:Blood-Libs/bincode@v0.1.0` | `bincode` 2 | MIT | **Blood 1.30×** | 18.3 KiB (+16%) |
| 102 | [**`hocon`**](https://github.com/Blood-Libs/hocon) | `v0.1.0` | `github:Blood-Libs/hocon@v0.1.0` | `hocon` 0.9.0 | MIT | **Blood 179.86×** | 73.4 KiB *(Rust N/A)* |
| 103 | [**`rdf-turtle`**](https://github.com/Blood-Libs/rdf-turtle) | `v0.1.0` | `github:Blood-Libs/rdf-turtle@v0.1.0 --name rdf_turtle` | `oxrdf` 0.3.6 + `oxttl` 0.2.6 | MIT | **Blood 4.75×** | 36.6 KiB *(Rust N/A)* |
| 104 | [**`sparql-parser`**](https://github.com/Blood-Libs/sparql-parser) | `v0.1.0` | `github:Blood-Libs/sparql-parser@v0.1.0 --name sparql_parser` | `spargebra` 0.4.9 | MIT | **Blood 3.72×** | 64.4 KiB *(Rust N/A)* |
| 105 | [**`nmea-ais`**](https://github.com/Blood-Libs/nmea-ais) | `v0.1.0` | `github:Blood-Libs/nmea-ais@v0.1.0 --name nmea_ais` | `chrono` 0.4 + `nmea` 0.8.0 | MIT | **Blood 2.21×** | 13.0 KiB (-80%) |
| 106 | [**`gpx-kml`**](https://github.com/Blood-Libs/gpx-kml) | `v0.1.0` | `github:Blood-Libs/gpx-kml@v0.1.0 --name gpx_kml` | `gpx` 0.10.0 + `time` 0.3 | MIT | **Blood 19.82×** | 46.8 KiB (-33%) |
| 107 | [**`openpgp-wire`**](https://github.com/Blood-Libs/openpgp-wire) | `v0.1.0` | `github:Blood-Libs/openpgp-wire@v0.1.0 --name openpgp_wire` | `pgp` 0.23.1 | MIT | **Blood 2.70×** | 31.3 KiB (-88%) |
| 108 | [**`pcap-ether`**](https://github.com/Blood-Libs/pcap-ether) | `v0.1.0` | `github:Blood-Libs/pcap-ether@v0.1.0 --name pcap_ether` | `etherparse` 0.21.2 | MIT | Rust 1.06× | 5.1 KiB (-55%) |
| 109 | [**`typst-syntax`**](https://github.com/Blood-Libs/typst-syntax) | `v0.1.0` | `github:Blood-Libs/typst-syntax@v0.1.0 --name typst_syntax` | `typst-syntax` 0.15.1 | Apache-2.0 | **Blood 2.54×** | 38.2 KiB (-58%) |
| 110 | [**`flatbuffers`**](https://github.com/Blood-Libs/flatbuffers) | `v0.1.0` | `github:Blood-Libs/flatbuffers@v0.1.0` | `flatbuffers` 26.12.11 | Apache-2.0 | **Blood 2.62×** | 12.1 KiB (-24%) |
| 111 | [**`audio-tags`**](https://github.com/Blood-Libs/audio-tags) | `v0.1.0` | `github:Blood-Libs/audio-tags@v0.1.0 --name audio_tags` | `id3` 1.16.3 | MIT | **Blood 2.91×** | 18.7 KiB (-66%) |
| 112 | [**`h3-hex`**](https://github.com/Blood-Libs/h3-hex) | `v0.1.0` | `github:Blood-Libs/h3-hex@v0.1.0 --name h3_hex` | `h3o` 0.12.0 | Apache-2.0 | **Blood 4.07×** | 15.1 KiB (-53%) |
| 113 | [**`imap-smtp-wire`**](https://github.com/Blood-Libs/imap-smtp-wire) | `v0.1.0` | `github:Blood-Libs/imap-smtp-wire@v0.1.0 --name imap_smtp_wire` | `chrono` 0.4 + `imap-codec` 2.0.0-alpha.10 | MIT | **Blood 1.55×** | 35.7 KiB (-52%) |
| 114 | [**`thrift-wire`**](https://github.com/Blood-Libs/thrift-wire) | `v0.1.0` | `github:Blood-Libs/thrift-wire@v0.1.0 --name thrift_wire` | `thrift` 0.25.0 + `uuid` 1 | Apache-2.0 | **Blood 1.72×** | 14.0 KiB (-47%) |
| 115 | [**`java-classfile`**](https://github.com/Blood-Libs/java-classfile) | `v0.1.0` | `github:Blood-Libs/java-classfile@v0.1.0 --name java_classfile` | `cafebabe` 0.9.0 | MIT | **Blood 2.53×** | 34.6 KiB (-24%) |
| 116 | [**`bzip2`**](https://github.com/Blood-Libs/bzip2) | `v0.1.0` | `github:Blood-Libs/bzip2@v0.1.0` | `bzip2-rs` 0.1.2 | MIT | **Blood 1.22×** | 9.8 KiB (-76%) |
| 117 | [**`python-ast`**](https://github.com/Blood-Libs/python-ast) | `v0.1.0` | `github:Blood-Libs/python-ast@v0.1.0 --name python_ast` | `rustpython-parser` 0.4.0 | MIT | **Blood 5.00×** | 75.5 KiB (-86%) |
| 118 | [**`shapefile-dbf`**](https://github.com/Blood-Libs/shapefile-dbf) | `v0.1.0` | `github:Blood-Libs/shapefile-dbf@v0.1.0 --name shapefile_dbf` | `shapefile` 0.9.0 | MIT | **Blood 1.86×** | 6.8 KiB (-59%) |
| 119 | [**`dicom-wire`**](https://github.com/Blood-Libs/dicom-wire) | `v0.1.0` | `github:Blood-Libs/dicom-wire@v0.1.0 --name dicom_wire` | `dicom-core` 0.10.1 + `dicom-object` 0.10.1 | MIT | **Blood 2.85×** | 17.8 KiB (-94%) |
| 120 | [**`ttf-opentype`**](https://github.com/Blood-Libs/ttf-opentype) | `v0.1.0` | `github:Blood-Libs/ttf-opentype@v0.1.0 --name ttf_opentype` | `ttf-parser` 0.25.1 | MIT | **Blood 1.00×** | 21.1 KiB (-56%) |
| 121 | [**`amqp-wire`**](https://github.com/Blood-Libs/amqp-wire) | `v0.1.0` | `github:Blood-Libs/amqp-wire@v0.1.0 --name amqp_wire` | `amq-protocol` 8.2.2 | MIT | **Blood 1.44×** | 22.2 KiB (-52%) |
| 122 | [**`mysql-wire`**](https://github.com/Blood-Libs/mysql-wire) | `v0.1.0` | `github:Blood-Libs/mysql-wire@v0.1.0 --name mysql_wire` | `mysql_common` 0.38.2 + `flate2` 1 | MIT | **Blood 1.32×** | 6.7 KiB (-70%) |
| 123 | [**`bgp-mrt-wire`**](https://github.com/Blood-Libs/bgp-mrt-wire) | `v0.1.0` | `github:Blood-Libs/bgp-mrt-wire@v0.1.0 --name bgp_mrt_wire` | `bgpkit-parser` 0.26.0 + `ipnet` 2.10 | MIT | **Blood 2.27×** | 17.9 KiB (-73%) |
| 124 | [**`socks-proxy-wire`**](https://github.com/Blood-Libs/socks-proxy-wire) | `v0.1.0` | `github:Blood-Libs/socks-proxy-wire@v0.1.0 --name socks_proxy_wire` | `ppp` 2.3.0 | Apache-2.0 | **Blood 1.82×** | 33.5 KiB (+142%) |
| 125 | [**`sourcemap`**](https://github.com/Blood-Libs/sourcemap) | `v0.1.0` | `github:Blood-Libs/sourcemap@v0.1.0` | `sourcemap` 9.3.2 | MIT | **Blood 1.23×** | 32.4 KiB (-54%) |
| 126 | [**`mp4-isobmff`**](https://github.com/Blood-Libs/mp4-isobmff) | `v0.1.0` | `github:Blood-Libs/mp4-isobmff@v0.1.0 --name mp4_isobmff` | `alfg/mp4-rust`@35560e94 | MIT | **Blood 2.98×** | 28.8 KiB (-42%) |
| 127 | [**`cedar-policy`**](https://github.com/Blood-Libs/cedar-policy) | `v0.1.0` | `github:Blood-Libs/cedar-policy@v0.1.0 --name cedar_policy` | `cedar-policy` 4.16.0 | Apache-2.0 | **Blood 15.16×** | 106.5 KiB (-82%) |
| 128 | [**`gltf-glb`**](https://github.com/Blood-Libs/gltf-glb) | `v0.1.0` | `github:Blood-Libs/gltf-glb@v0.1.0 --name gltf_glb` | `gltf` 1.4.1 | MIT | **Blood 1.51×** | 62.9 KiB (-39%) |
| 129 | [**`rtp-rtcp`**](https://github.com/Blood-Libs/rtp-rtcp) | `v0.1.0` | `github:Blood-Libs/rtp-rtcp@v0.1.0 --name rtp_rtcp` | `rtp-types` 0.2.0 + `rtcp-types` 0.3.1 | MIT | **Blood 1.11×** | 4.5 KiB (-71%) |
| 130 | [**`kafka-wire`**](https://github.com/Blood-Libs/kafka-wire) | `v0.1.0` | `github:Blood-Libs/kafka-wire@v0.1.0 --name kafka_wire` | `bytes` 1.10 + `kafka-protocol` 0.19.0 | MIT | **Blood 1.73×** | 42.4 KiB (-93%) |
| 131 | [**`warc-archive`**](https://github.com/Blood-Libs/warc-archive) | `v0.1.0` | `github:Blood-Libs/warc-archive@v0.1.0 --name warc_archive` | `warc` 0.4.0 | MIT | **Blood 1.99×** | 6.4 KiB *(Rust N/A)* |
| 132 | [**`snmp-ber`**](https://github.com/Blood-Libs/snmp-ber) | `v0.1.0` | `github:Blood-Libs/snmp-ber@v0.1.0 --name snmp_ber` | `snmp-parser` 0.11.0 | MIT | **Blood 1.35×** | 11.9 KiB (-34%) |
| 133 | [**`ihex-srec`**](https://github.com/Blood-Libs/ihex-srec) | `v0.1.0` | `github:Blood-Libs/ihex-srec@v0.1.0 --name ihex_srec` | `ihex` 3.0.0 | MIT | **Blood 5.26×** | 3.8 KiB (-75%) |
| 134 | [**`stun-turn-wire`**](https://github.com/Blood-Libs/stun-turn-wire) | `v0.1.0` | `github:Blood-Libs/stun-turn-wire@v0.1.0 --name stun_turn_wire` | `stun-types` 2.0.6 | MIT | **Blood 1.20×** | 7.5 KiB (-60%) |
| 135 | [**`can-dbc`**](https://github.com/Blood-Libs/can-dbc) | `v0.1.0` | `github:Blood-Libs/can-dbc@v0.1.0 --name can_dbc` | `can-dbc` 12.0.0 | MIT | **Blood 13.12×** | 37.7 KiB (-44%) |
| 136 | [**`dhcp-wire`**](https://github.com/Blood-Libs/dhcp-wire) | `v0.1.0` | `github:Blood-Libs/dhcp-wire@v0.1.0 --name dhcp_wire` | `dhcproto` 0.15.0 + `critical-section` 1 | MIT | **Blood 3.26×** | 6.3 KiB (-80%) |
| 137 | [**`coap-wire`**](https://github.com/Blood-Libs/coap-wire) | `v0.1.0` | `github:Blood-Libs/coap-wire@v0.1.0 --name coap_wire` | `coap-lite` 0.13.3 | MIT | **Blood 2.20×** | 3.2 KiB (-73%) |
| 138 | [**`netflow-ipfix`**](https://github.com/Blood-Libs/netflow-ipfix) | `v0.1.0` | `github:Blood-Libs/netflow-ipfix@v0.1.0 --name netflow_ipfix` | `netflow_parser` 1.0.6 | MIT | **Blood 4.77×** | 13.1 KiB (-76%) |
| 139 | [**`smtlib2`**](https://github.com/Blood-Libs/smtlib2) | `v0.1.0` | `github:Blood-Libs/smtlib2@v0.1.0` | `smt2parser` 0.6.1 | MIT | **Blood 7.72×** | 21.0 KiB *(Rust N/A)* |
| 140 | [**`vcd-waveform`**](https://github.com/Blood-Libs/vcd-waveform) | `v0.1.0` | `github:Blood-Libs/vcd-waveform@v0.1.0 --name vcd_waveform` | `kevinmehall/rust-vcd`@2e451f83 | MIT | **Blood 4.24×** | 33.2 KiB (-10%) |
| 141 | [**`wasm-encoder`**](https://github.com/Blood-Libs/wasm-encoder) | `v0.1.0` | `github:Blood-Libs/wasm-encoder@v0.1.0 --name wasm_encoder` | `wasm-encoder` 0.264.0 | Apache-2.0 | **Blood 1.74×** | 15.3 KiB (-6%) |
| 142 | [**`zvariant-dbus`**](https://github.com/Blood-Libs/zvariant-dbus) | `v0.1.0` | `github:Blood-Libs/zvariant-dbus@v0.1.0 --name zvariant_dbus` | `serde` 1.0 + `zvariant` 5.15.2 | MIT | **Blood 4.67×** | 10.0 KiB (-88%) |
| 143 | [**`bcp47-langtag`**](https://github.com/Blood-Libs/bcp47-langtag) | `v0.1.0` | `github:Blood-Libs/bcp47-langtag@v0.1.0 --name bcp47_langtag` | `oxilangtag` 0.1.6 + `unic-langid` 0.9.6 | MIT | **Blood 1.65×** | 5.5 KiB (-70%) |
| 144 | [**`ar-cpio-archive`**](https://github.com/Blood-Libs/ar-cpio-archive) | `v0.1.0` | `github:Blood-Libs/ar-cpio-archive@v0.1.0 --name ar_cpio_archive` | `ar` 0.9.0 + `cpio` 0.5.0 | MIT | **Blood 1.11×** | 4.6 KiB (-77%) |
| 145 | [**`ply-mesh`**](https://github.com/Blood-Libs/ply-mesh) | `v0.1.0` | `github:Blood-Libs/ply-mesh@v0.1.0 --name ply_mesh` | `ply-rs` 0.1.3 | MIT | **Blood 6.80×** | 30.2 KiB (-42%) |
| 146 | [**`las-lidar`**](https://github.com/Blood-Libs/las-lidar) | `v0.1.0` | `github:Blood-Libs/las-lidar@v0.1.0 --name las_lidar` | `las` 0.11.3 | MIT | **Blood 2.91×** | 3.6 KiB *(Rust N/A)* |
| 147 | [**`ebml-mkv`**](https://github.com/Blood-Libs/ebml-mkv) | `v0.1.0` | `github:Blood-Libs/ebml-mkv@v0.1.0 --name ebml_mkv` | `ebml-iterable` 0.7.1 | MIT | **Blood 1.19×** | 6.5 KiB (-76%) |
| 148 | [**`modbus-wire`**](https://github.com/Blood-Libs/modbus-wire) | `v0.1.0` | `github:Blood-Libs/modbus-wire@v0.1.0 --name modbus_wire` | `rmodbus` 0.13.0 | Apache-2.0 | **Blood 2.16×** | 5.1 KiB (-51%) |
| 149 | [**`cfb-ole2`**](https://github.com/Blood-Libs/cfb-ole2) | `v0.1.0` | `github:Blood-Libs/cfb-ole2@v0.1.0 --name cfb_ole2` | `cfb` 0.17.0 | MIT | **Blood 1.42×** | 7.3 KiB *(Rust N/A)* |
| 150 | [**`safetensors`**](https://github.com/Blood-Libs/safetensors) | `v0.1.0` | `github:Blood-Libs/safetensors@v0.1.0` | `safetensors` 0.8.0 | Apache-2.0 | **Blood 2.11×** | 17.5 KiB (-66%) |
| 151 | [**`ogg-container`**](https://github.com/Blood-Libs/ogg-container) | `v0.1.0` | `github:Blood-Libs/ogg-container@v0.1.0 --name ogg_container` | `ogg` 0.9.2 | MIT | **Blood 1.83×** | 11.0 KiB (-47%) |
| 152 | [**`python-pickle`**](https://github.com/Blood-Libs/python-pickle) | `v0.1.0` | `github:Blood-Libs/python-pickle@v0.1.0 --name python_pickle` | `serde-pickle` 1.2.0 | MIT | **Blood 2.06×** | 46.2 KiB (-39%) |
| 153 | [**`npy-tensor`**](https://github.com/Blood-Libs/npy-tensor) | `v0.1.0` | `github:Blood-Libs/npy-tensor@v0.1.0 --name npy_tensor` | `npyz` 0.9.1 | MIT | **Blood 2.49×** | 8.0 KiB (-89%) |
| 154 | [**`cab-archive`**](https://github.com/Blood-Libs/cab-archive) | `v0.1.0` | `github:Blood-Libs/cab-archive@v0.1.0 --name cab_archive` | `cab` 0.6.0 | MIT | **Blood 4.61×** | 9.6 KiB (-75%) |
| 155 | [**`ktx2-dds`**](https://github.com/Blood-Libs/ktx2-dds) | `v0.1.0` | `github:Blood-Libs/ktx2-dds@v0.1.0 --name ktx2_dds` | `ktx2` 0.5.0 + `ddsfile` 0.6.0 | Apache-2.0 | **Blood 1.00×** | 5.7 KiB (-66%) |
| 156 | [**`pdb-debug`**](https://github.com/Blood-Libs/pdb-debug) | `v0.1.0` | `github:Blood-Libs/pdb-debug@v0.1.0 --name pdb_debug` | `pdb` 0.8.0 | MIT | **Blood 1.57×** | 9.0 KiB (-75%) |
| 157 | [**`rpm-package`**](https://github.com/Blood-Libs/rpm-package) | `v0.1.0` | `github:Blood-Libs/rpm-package@v0.1.0 --name rpm_package` | `rpm` 0.30.2 | Apache-2.0 | **Blood 1.42×** | 5.5 KiB (-79%) |
| 158 | [**`dxf-cad`**](https://github.com/Blood-Libs/dxf-cad) | `v0.1.0` | `github:Blood-Libs/dxf-cad@v0.1.0 --name dxf_cad` | `dxf` 0.6.2 | MIT | **Blood 3.41×** | 42.0 KiB *(Rust N/A)* |
| 159 | [**`rtsp-wire`**](https://github.com/Blood-Libs/rtsp-wire) | `v0.1.0` | `github:Blood-Libs/rtsp-wire@v0.1.0 --name rtsp_wire` | `rtsp-types` 0.2.0 | MIT | **Blood 2.06×** | 3.9 KiB (-96%) |
| 160 | [**`netlink-wire`**](https://github.com/Blood-Libs/netlink-wire) | `v0.1.0` | `github:Blood-Libs/netlink-wire@v0.1.0 --name netlink_wire` | `netlink-packet-core` 1.0.0 | MIT | **Blood 1.02×** | 2.4 KiB (-85%) |
| 161 | [**`ico-icns`**](https://github.com/Blood-Libs/ico-icns) | `v0.1.0` | `github:Blood-Libs/ico-icns@v0.1.0 --name ico_icns` | `ico` 0.6.0 + `icns` 0.5.0 | MIT | **Blood 1.27×** | 9.6 KiB (-87%) |
| 162 | [**`exr-hdr`**](https://github.com/Blood-Libs/exr-hdr) | `v0.1.0` | `github:Blood-Libs/exr-hdr@v0.1.0 --name exr_hdr` | `exr` 1.74.3 | MIT | Rust 1.20× | 13.5 KiB (-88%) |
| 163 | [**`mpeg2ts-wire`**](https://github.com/Blood-Libs/mpeg2ts-wire) | `v0.1.0` | `github:Blood-Libs/mpeg2ts-wire@v0.1.0 --name mpeg2ts_wire` | `mpeg2ts-reader` 0.18.2 | MIT | **Blood 1.06×** | 9.6 KiB (-63%) |
| 164 | [**`radius-wire`**](https://github.com/Blood-Libs/radius-wire) | `v0.1.0` | `github:Blood-Libs/radius-wire@v0.1.0 --name radius_wire` | `radius` 0.4.0 | MIT | **Blood 2.22×** | 7.1 KiB *(Rust N/A)* |
| 165 | [**`x11rb-wire`**](https://github.com/Blood-Libs/x11rb-wire) | `v0.1.0` | `github:Blood-Libs/x11rb-wire@v0.1.0 --name x11rb_wire` | `x11rb-protocol` 0.14.0 | MIT | **Blood 1.23×** | 9.2 KiB (-73%) |
| 166 | [**`psd-image`**](https://github.com/Blood-Libs/psd-image) | `v0.1.0` | `github:Blood-Libs/psd-image@v0.1.0 --name psd_image` | `psd` 0.3.5 | MIT | **Blood 1.44×** | 9.7 KiB (-66%) |
| 167 | [**`dot-vox`**](https://github.com/Blood-Libs/dot-vox) | `v0.1.0` | `github:Blood-Libs/dot-vox@v0.1.0 --name dot_vox` | `dot_vox` 5.2.0 | MIT | **Blood 1.68×** | 8.2 KiB (-72%) |
| 168 | [**`tiled-tmx`**](https://github.com/Blood-Libs/tiled-tmx) | `v0.1.0` | `github:Blood-Libs/tiled-tmx@v0.1.0 --name tiled_tmx` | `tiled` 0.16.1 | MIT | **Blood 1.38×** | 63.6 KiB (-51%) |
| 169 | [**`gerber-pcb`**](https://github.com/Blood-Libs/gerber-pcb) | `v0.1.0` | `github:Blood-Libs/gerber-pcb@v0.1.0 --name gerber_pcb` | `gerber_parser` 0.5.0 | MIT | **Blood 7.15×** | 32.5 KiB *(Rust N/A)* |
| 170 | [**`ipp-print`**](https://github.com/Blood-Libs/ipp-print) | `v0.1.0` | `github:Blood-Libs/ipp-print@v0.1.0 --name ipp_print` | `ipp` 8.0.0 | MIT | **Blood 3.19×** | 4.0 KiB (-85%) |
| 171 | [**`fits-astro`**](https://github.com/Blood-Libs/fits-astro) | `v0.1.0` | `github:Blood-Libs/fits-astro@v0.1.0 --name fits_astro` | `fitsrs` 0.4.1 | MIT | **Blood 2.33×** | 26.3 KiB (-60%) |
| 172 | [**`ntlm-wire`**](https://github.com/Blood-Libs/ntlm-wire) | `v0.1.0` | `github:Blood-Libs/ntlm-wire@v0.1.0 --name ntlm_wire` | `ntlmclient` 0.2.0 + `hmac` 0.12 + `md-5` 0.10 | MIT | **Blood 1.55×** | 8.1 KiB *(Rust N/A)* |
| 173 | [**`apple-plist`**](https://github.com/Blood-Libs/apple-plist) | `v0.1.0` | `github:Blood-Libs/apple-plist@v0.1.0 --name apple_plist` | `plist` 1.11.1 | MIT | **Blood 2.63×** | 29.4 KiB (-53%) |
| 174 | [**`hls-m3u8`**](https://github.com/Blood-Libs/hls-m3u8) | `v0.1.0` | `github:Blood-Libs/hls-m3u8@v0.1.0 --name hls_m3u8` | `m3u8-rs` 6.0.1 | MIT | **Blood 3.83×** | 39.2 KiB (-34%) |
| 175 | [**`fatfs-image`**](https://github.com/Blood-Libs/fatfs-image) | `v0.1.0` | `github:Blood-Libs/fatfs-image@v0.1.0 --name fatfs_image` | `fatfs` 0.3.6 | MIT | **Blood 1.28×** | 6.7 KiB (-76%) |
| 176 | [**`ext4-image`**](https://github.com/Blood-Libs/ext4-image) | `v0.1.0` | `github:Blood-Libs/ext4-image@v0.1.0 --name ext4_image` | `ext4-view` 1.0.0 | MIT | **Blood 4.72×** | 9.4 KiB (-74%) |
| 177 | [**`squashfs`**](https://github.com/Blood-Libs/squashfs) | `v0.1.0` | `github:Blood-Libs/squashfs@v0.1.0` | `backhand` 0.25.5 | MIT | **Blood 1.52×** | 35.9 KiB *(Rust N/A)* |
| 178 | [**`vdf-keyvalues`**](https://github.com/Blood-Libs/vdf-keyvalues) | `v0.1.0` | `github:Blood-Libs/vdf-keyvalues@v0.1.0 --name vdf_keyvalues` | `keyvalues-parser` 0.2.4 | MIT | **Blood 17.69×** | 6.7 KiB (-79%) |
| 179 | [**`win-evtx`**](https://github.com/Blood-Libs/win-evtx) | `v0.1.0` | `github:Blood-Libs/win-evtx@v0.1.0 --name win_evtx` | `evtx` 0.18.0 | MIT | Rust 1.86× | 46.0 KiB *(Rust N/A)* |
| 180 | [**`fbx-3d`**](https://github.com/Blood-Libs/fbx-3d) | `v0.1.0` | `github:Blood-Libs/fbx-3d@v0.1.0 --name fbx_3d` | `fbxcel` 0.9.0 | MIT | **Blood 5.82×** | 26.7 KiB (-26%) |
| 181 | [**`mcap-robotics`**](https://github.com/Blood-Libs/mcap-robotics) | `v0.1.0` | `github:Blood-Libs/mcap-robotics@v0.1.0 --name mcap_robotics` | `mcap` 0.26.0 + `enumset` 1.0.11 | MIT | Rust 1.11× | 9.4 KiB (-84%) |
| 182 | [**`win-lnk`**](https://github.com/Blood-Libs/win-lnk) | `v0.1.0` | `github:Blood-Libs/win-lnk@v0.1.0 --name win_lnk` | `lnk` 0.7.0 + `binrw` 0.15 | MIT | **Blood 2.70×** | 8.5 KiB (-95%) |
| 183 | [**`dash-mpd`**](https://github.com/Blood-Libs/dash-mpd) | `v0.1.0` | `github:Blood-Libs/dash-mpd@v0.1.0 --name dash_mpd` | `dash-mpd-core` 0.1.1 | MIT | **Blood 7.74×** | 54.4 KiB *(Rust N/A)* |
| 184 | [**`lzfse-lzss`**](https://github.com/Blood-Libs/lzfse-lzss) | `v0.1.0` | `github:Blood-Libs/lzfse-lzss@v0.1.0 --name lzfse_lzss` | `lzfse_rust` 0.2.1 | MIT | Rust 1.02× | 9.3 KiB (-34%) |
| 185 | [**`grib2-meteo`**](https://github.com/Blood-Libs/grib2-meteo) | `v0.1.0` | `github:Blood-Libs/grib2-meteo@v0.1.0 --name grib2_meteo` | `grib` 0.21.2 | MIT | **Blood 1.87×** | 10.7 KiB (-64%) |
| 186 | [**`netcdf-cdf`**](https://github.com/Blood-Libs/netcdf-cdf) | `v0.1.0` | `github:Blood-Libs/netcdf-cdf@v0.1.0 --name netcdf_cdf` | `netcdf3` 0.6.1 | MIT | **Blood 1.45×** | 5.9 KiB (-81%) |
| 187 | [**`iso9660`**](https://github.com/Blood-Libs/iso9660) | `v0.1.0` | `github:Blood-Libs/iso9660@v0.1.0` | `iso9660` 0.1.1 | MIT | **Blood 1.03×** | 5.4 KiB (-72%) |
| 188 | [**`srt-wire`**](https://github.com/Blood-Libs/srt-wire) | `v0.1.0` | `github:Blood-Libs/srt-wire@v0.1.0 --name srt_wire` | `srt-protocol` 0.5.1 | Apache-2.0 | **Blood 1.09×** | 4.5 KiB *(Rust N/A)* |
| 189 | [**`shell-words`**](https://github.com/Blood-Libs/shell-words) | `v0.1.0` | `github:Blood-Libs/shell-words@v0.1.0 --name shell_words` | `shell-words` 1.1.1 + `shlex` 2.0.1 | MIT | **Blood 1.77×** | 5.9 KiB (-44%) |
| 190 | [**`spirv-wire`**](https://github.com/Blood-Libs/spirv-wire) | `v0.1.0` | `github:Blood-Libs/spirv-wire@v0.1.0 --name spirv_wire` | `rspirv` 0.13.0+sdk-1.4.341.0 | Apache-2.0 | **Blood 21.44×** | 2.2 KiB (-97%) |
| 191 | [**`wayland-wire`**](https://github.com/Blood-Libs/wayland-wire) | `v0.1.0` | `github:Blood-Libs/wayland-wire@v0.1.0 --name wayland_wire` | `wayrs-proto-parser` 3.0.2 | MIT | **Blood 2.19×** | 20.1 KiB (-47%) |
| 192 | [**`glsl-ast`**](https://github.com/Blood-Libs/glsl-ast) | `v0.1.0` | `github:Blood-Libs/glsl-ast@v0.1.0 --name glsl_ast` | `glsl` 7.0.0 | MIT | **Blood 11.79×** | 51.1 KiB (-38%) |
| 193 | [**`orc-columnar`**](https://github.com/Blood-Libs/orc-columnar) | `v0.1.0` | `github:Blood-Libs/orc-columnar@v0.1.0 --name orc_columnar` | `orc-rust` 0.9.0 + `arrow` 59.0 + `bytes` 1.10.1 | Apache-2.0 | **Blood 1.46×** | 13.5 KiB (-98%) |
| 194 | [**`makefile-ninja`**](https://github.com/Blood-Libs/makefile-ninja) | `v0.1.0` | `github:Blood-Libs/makefile-ninja@v0.1.0 --name makefile_ninja` | `makefile-lossless` 0.4 | Apache-2.0 | **Blood 10.35×** | 10.0 KiB (-89%) |
| 195 | [**`rdap-wire`**](https://github.com/Blood-Libs/rdap-wire) | `v0.1.0` | `github:Blood-Libs/rdap-wire@v0.1.0 --name rdap_wire` | `icann-rdap-common` 1.0.1 | Apache-2.0 | **Blood 4.60×** | 41.4 KiB (-72%) |
| 196 | [**`vobsub-pgs`**](https://github.com/Blood-Libs/vobsub-pgs) | `v0.1.0` | `github:Blood-Libs/vobsub-pgs@v0.1.0 --name vobsub_pgs` | `vobsub` 0.2.3 | MIT | **Blood 1.36×** | 5.9 KiB (-81%) |
| 197 | [**`cql-wire`**](https://github.com/Blood-Libs/cql-wire) | `v0.1.0` | `github:Blood-Libs/cql-wire@v0.1.0 --name cql_wire` | `scylla-cql` 3.0.0 + `bytes` 1.10 | Apache-2.0 | **Blood 1.00×** | 11.5 KiB (-77%) |
| 198 | [**`proxy-protocol`**](https://github.com/Blood-Libs/proxy-protocol) | `v0.1.0` | `github:Blood-Libs/proxy-protocol@v0.1.0 --name proxy_protocol` | `ppp` 2.3.0 | Apache-2.0 | **Blood 1.17×** | 7.8 KiB (-37%) |
| 199 | [**`sevenz-archive`**](https://github.com/Blood-Libs/sevenz-archive) | `v0.1.0` | `github:Blood-Libs/sevenz-archive@v0.1.0 --name sevenz_archive` | `sevenz-rust2` 0.30.0 | Apache-2.0 | Rust 1.32× | 30.5 KiB *(Rust N/A)* |
| 200 | [**`ptp-ieee1588`**](https://github.com/Blood-Libs/ptp-ieee1588) | `v0.1.0` | `github:Blood-Libs/ptp-ieee1588@v0.1.0 --name ptp_ieee1588` | `statime-wire-ptp` 0.2.1 | Apache-2.0 | Rust 1.02× | 3.7 KiB (-61%) |
| 201 | [**`pmtiles`**](https://github.com/Blood-Libs/pmtiles) | `v0.1.0` | `github:Blood-Libs/pmtiles@v0.1.0` | `pmtiles` 0.28.1 + `bytes` 1.10 | Apache-2.0 | **Blood 1.07×** | 4.1 KiB (-67%) |
| 202 | [**`osmpbf`**](https://github.com/Blood-Libs/osmpbf) | `v0.1.0` | `github:Blood-Libs/osmpbf@v0.1.0` | `osmpbf` 0.3.8 | Apache-2.0 | **Blood 1.29×** | 13.8 KiB (-63%) |
| 203 | [**`rtmp-wire`**](https://github.com/Blood-Libs/rtmp-wire) | `v0.1.0` | `github:Blood-Libs/rtmp-wire@v0.1.0 --name rtmp_wire` | `rml_rtmp` 0.8.0 | MIT | **Blood 1.25×** | 10.6 KiB (-44%) |
| 204 | [**`swf-flash`**](https://github.com/Blood-Libs/swf-flash) | `v0.1.0` | `github:Blood-Libs/swf-flash@v0.1.0 --name swf_flash` | `swf` 0.5.0 | MIT | **Blood 3.26×** | 12.2 KiB (-75%) |
| 205 | [**`gpt-mbr`**](https://github.com/Blood-Libs/gpt-mbr) | `v0.1.0` | `github:Blood-Libs/gpt-mbr@v0.1.0 --name gpt_mbr` | `bytemuck` 1.4 + `gpt_disk_io` 0.17.0 + `gpt_disk_types` 0.16.1 | Apache-2.0 | **Blood 11.83×** | 9.0 KiB (-23%) |
| 206 | [**`ntp-wire`**](https://github.com/Blood-Libs/ntp-wire) | `v0.1.0` | `github:Blood-Libs/ntp-wire@v0.1.0 --name ntp_wire` | `rusty_time-core` 0.3.3 | Apache-2.0 | Rust 1.01× | 2.3 KiB (-69%) |
| 207 | [**`aseprite`**](https://github.com/Blood-Libs/aseprite) | `v0.1.0` | `github:Blood-Libs/aseprite@v0.1.0` | `asefile` 0.3.8 | MIT | **Blood 1.48×** | 41.4 KiB (-13%) |
| 208 | [**`matlab-mat`**](https://github.com/Blood-Libs/matlab-mat) | `v0.1.0` | `github:Blood-Libs/matlab-mat@v0.1.0 --name matlab_mat` | `matfile` 0.5.0 | MIT | **Blood 2.21×** | 6.4 KiB (-83%) |
| 209 | [**`soundfont-sf2`**](https://github.com/Blood-Libs/soundfont-sf2) | `v0.1.0` | `github:Blood-Libs/soundfont-sf2@v0.1.0 --name soundfont_sf2` | `soundfont` 0.1.0 | MIT | **Blood 1.27×** | 6.8 KiB (-72%) |
| 210 | [**`beancount`**](https://github.com/Blood-Libs/beancount) | `v0.1.0` | `github:Blood-Libs/beancount@v0.1.0` | `beancount-parser` 2.6.0 + `rust_decimal` 1 | MIT | **Blood 5.92×** | 18.8 KiB (-67%) |
| 211 | [**`android-dex`**](https://github.com/Blood-Libs/android-dex) | `v0.1.0` | `github:Blood-Libs/android-dex@v0.1.0 --name android_dex` | `letmutx/dex-parser`@4902c0d6 | MIT | **Blood 2.52×** | 7.0 KiB (-82%) |
| 212 | [**`xdr-rpc`**](https://github.com/Blood-Libs/xdr-rpc) | `v0.1.0` | `github:Blood-Libs/xdr-rpc@v0.1.0 --name xdr_rpc` | `xdr-codec` 0.4.4 | Apache-2.0 | **Blood 3.26×** | 8.3 KiB (-78%) |
| 213 | [**`kerberos-wire`**](https://github.com/Blood-Libs/kerberos-wire) | `v0.1.0` | `github:Blood-Libs/kerberos-wire@v0.1.0 --name kerberos_wire` | `picky-krb` 0.14.0 + `picky-asn1` 0.10 + `picky-asn1-der` 0.5 | Apache-2.0 | **Blood 4.14×** | 12.6 KiB (-77%) |
| 214 | [**`editorconfig`**](https://github.com/Blood-Libs/editorconfig) | `v0.1.0` | `github:Blood-Libs/editorconfig@v0.1.0` | `ec4rs` 1.2.0 | Apache-2.0 | **Blood 43.94×** | 11.0 KiB (-72%) |
| 215 | [**`erlang-etf`**](https://github.com/Blood-Libs/erlang-etf) | `v0.1.0` | `github:Blood-Libs/erlang-etf@v0.1.0 --name erlang_etf` | `eetf` 0.12.0 + `num-bigint` 0.4 | MIT | **Blood 6.97×** | 25.2 KiB (-50%) |
| 216 | [**`mobi-ebook`**](https://github.com/Blood-Libs/mobi-ebook) | `v0.1.0` | `github:Blood-Libs/mobi-ebook@v0.1.0 --name mobi_ebook` | `mobi` 0.8.0 | MIT | **Blood 1.44×** | 11.9 KiB (-63%) |
| 217 | [**`ntfs-image`**](https://github.com/Blood-Libs/ntfs-image) | `v0.1.0` | `github:Blood-Libs/ntfs-image@v0.1.0 --name ntfs_image` | `ntfs` 0.4.0 + `binrw` 0.11 | Apache-2.0 | **Blood 1.09×** | 9.5 KiB (-73%) |
| 218 | [**`rtf-doc`**](https://github.com/Blood-Libs/rtf-doc) | `v0.1.0` | `github:Blood-Libs/rtf-doc@v0.1.0 --name rtf_doc` | `rtf-parser` 0.5.0 | MIT | **Blood 2.48×** | 14.0 KiB (-50%) |
| 219 | [**`ssh-config`**](https://github.com/Blood-Libs/ssh-config) | `v0.1.0` | `github:Blood-Libs/ssh-config@v0.1.0 --name ssh_config` | `ssh2-config` 0.10.0 | MIT | **Blood 11.79×** | 32.9 KiB *(Rust N/A)* |
| 220 | [**`lha-archive`**](https://github.com/Blood-Libs/lha-archive) | `v0.1.0` | `github:Blood-Libs/lha-archive@v0.1.0 --name lha_archive` | `delharc` 0.8.1 | Apache-2.0 | **Blood 2.33×** | 12.5 KiB (-21%) |
| 221 | [**`mp3-audio`**](https://github.com/Blood-Libs/mp3-audio) | `v0.1.0` | `github:Blood-Libs/mp3-audio@v0.1.0 --name mp3_audio` | `puremp3` 0.1.0 | MIT | **Blood 1.59×** | 22.9 KiB (-30%) |
| 222 | [**`3mf-cad`**](https://github.com/Blood-Libs/3mf-cad) | `v0.1.0` | `github:Blood-Libs/3mf-cad@v0.1.0 --name threemf_cad` | `threemf` 0.8.2 | Apache-2.0 | **Blood 5.77×** | 82.4 KiB *(Rust N/A)* |
| 223 | [**`bvh-mocap`**](https://github.com/Blood-Libs/bvh-mocap) | `v0.1.0` | `github:Blood-Libs/bvh-mocap@v0.1.0 --name bvh_mocap` | `bvh_anim` 0.4.0 | MIT | **Blood 2.42×** | 5.8 KiB (-88%) |
| 224 | [**`diameter-wire`**](https://github.com/Blood-Libs/diameter-wire) | `v0.1.0` | `github:Blood-Libs/diameter-wire@v0.1.0 --name diameter_wire` | `diameter` 0.7.1 | MIT | **Blood 4.30×** | 6.4 KiB *(Rust N/A)* |
| 225 | [**`vpk-wad`**](https://github.com/Blood-Libs/vpk-wad) | `v0.1.0` | `github:Blood-Libs/vpk-wad@v0.1.0 --name vpk_wad` | `vformats` 0.1.0 + `crc32fast` 1.5 | MIT | Rust 1.01× | 28.5 KiB (-7%) |
| 226 | [**`java-properties`**](https://github.com/Blood-Libs/java-properties) | `v0.1.0` | `github:Blood-Libs/java-properties@v0.1.0 --name java_properties` | `java-properties` 2.0.0 | MIT | **Blood 21.30×** | 6.5 KiB (-98%) |
| 227 | [**`gettext-po-mo`**](https://github.com/Blood-Libs/gettext-po-mo) | `v0.1.0` | `github:Blood-Libs/gettext-po-mo@v0.1.0 --name gettext_po_mo` | `rspolib` 0.2.0 | MIT | **Blood 6.59×** | 11.1 KiB (-70%) |
| 228 | [**`cyclonedx-sbom`**](https://github.com/Blood-Libs/cyclonedx-sbom) | `v0.1.0` | `github:Blood-Libs/cyclonedx-sbom@v0.1.0 --name cyclonedx_sbom` | `cyclonedx-bom` 0.9.0 | Apache-2.0 | **Blood 3.03×** | 37.9 KiB (-90%) |
| 229 | [**`sarif-report`**](https://github.com/Blood-Libs/sarif-report) | `v0.1.0` | `github:Blood-Libs/sarif-report@v0.1.0 --name sarif_report` | `serde-sarif` 0.8.0 | MIT | **Blood 3.56×** | 36.4 KiB (-74%) |
| 230 | [**`msi-installer`**](https://github.com/Blood-Libs/msi-installer) | `v0.1.0` | `github:Blood-Libs/msi-installer@v0.1.0 --name msi_installer` | `msi` 0.11.1 | MIT | **Blood 1.57×** | 16.5 KiB *(Rust N/A)* |
| 231 | [**`docx-ooxml`**](https://github.com/Blood-Libs/docx-ooxml) | `v0.1.0` | `github:Blood-Libs/docx-ooxml@v0.1.0 --name docx_ooxml` | `docx-rs` 0.4.22 | MIT | **Blood 5.02×** | 72.6 KiB (-76%) |
| 232 | [**`git-conventional`**](https://github.com/Blood-Libs/git-conventional) | `v0.1.0` | `github:Blood-Libs/git-conventional@v0.1.0 --name git_conventional` | `git-conventional` 1.1.0 | Apache-2.0 | **Blood 2.25×** | 5.7 KiB (-69%) |
| 233 | [**`har-archive`**](https://github.com/Blood-Libs/har-archive) | `v0.1.0` | `github:Blood-Libs/har-archive@v0.1.0 --name har_archive` | `har` 0.9.0 | MIT | **Blood 4.15×** | 36.7 KiB (-42%) |
| 234 | [**`fstab-table`**](https://github.com/Blood-Libs/fstab-table) | `v0.1.0` | `github:Blood-Libs/fstab-table@v0.1.0 --name fstab_table` | `mount-fstab` 0.1.1 | MIT | **Blood 6.89×** | 8.7 KiB (-53%) |
| 235 | [**`codeowners`**](https://github.com/Blood-Libs/codeowners) | `v0.1.0` | `github:Blood-Libs/codeowners@v0.1.0` | `codeowners` 0.1.3 | MIT | **Blood 20.86×** | 6.6 KiB (-96%) |
| 236 | [**`ods-spreadsheet`**](https://github.com/Blood-Libs/ods-spreadsheet) | `v0.1.0` | `github:Blood-Libs/ods-spreadsheet@v0.1.0 --name ods_spreadsheet` | `spreadsheet-ods` 1.0.4 | Apache-2.0 | **Blood 2.73×** | 84.4 KiB (-74%) |
| 237 | [**`opml-outline`**](https://github.com/Blood-Libs/opml-outline) | `v0.1.0` | `github:Blood-Libs/opml-outline@v0.1.0 --name opml_outline` | `opml` 1.1.6 | Apache-2.0 | **Blood 2.93×** | 15.0 KiB (-52%) |
| 238 | [**`nifti-neuro`**](https://github.com/Blood-Libs/nifti-neuro) | `v0.1.0` | `github:Blood-Libs/nifti-neuro@v0.1.0 --name nifti_neuro` | `nifti` 0.18.0 | Apache-2.0 | **Blood 3.29×** | 3.7 KiB (-73%) |
| 239 | [**`bacnet-wire`**](https://github.com/Blood-Libs/bacnet-wire) | `v0.1.0` | `github:Blood-Libs/bacnet-wire@v0.1.0 --name bacnet_wire` | `bacnet-rs` 0.4.0 | Apache-2.0 | **Blood 1.72×** | 8.1 KiB (-74%) |
| 240 | [**`android-abxml`**](https://github.com/Blood-Libs/android-abxml) | `v0.1.0` | `github:Blood-Libs/android-abxml@v0.1.0 --name android_abxml` | `apk-info-axml` 1.1.2 + `apk-info-xml` 1.1.2 | Apache-2.0 | **Blood 1.76×** | 35.5 KiB (-63%) |
| 241 | [**`sgf-go`**](https://github.com/Blood-Libs/sgf-go) | `v0.1.0` | `github:Blood-Libs/sgf-go@v0.1.0 --name sgf_go` | `sgf-parse` 4.2.8 | MIT | **Blood 9.91×** | 29.1 KiB (-35%) |
| 242 | [**`fastcgi-wire`**](https://github.com/Blood-Libs/fastcgi-wire) | `v0.1.0` | `github:Blood-Libs/fastcgi-wire@v0.1.0 --name fastcgi_wire` | `cegla-fcgi` 0.2.3 | MIT | **Blood 1.31×** | 2.4 KiB (-71%) |
| 243 | [**`nginx-config`**](https://github.com/Blood-Libs/nginx-config) | `v0.1.0` | `github:Blood-Libs/nginx-config@v0.1.0 --name nginx_config` | `nginx-config` 0.13.2 | Apache-2.0 | **Blood 17.61×** | 8.0 KiB (-90%) |
| 244 | [**`magic-infer`**](https://github.com/Blood-Libs/magic-infer) | `v0.1.0` | `github:Blood-Libs/magic-infer@v0.1.0 --name magic_infer` | `infer` 0.22.0 | MIT | **Blood 3.00×** | 11.9 KiB (-10%) |
| 245 | [**`resolv-conf`**](https://github.com/Blood-Libs/resolv-conf) | `v0.1.0` | `github:Blood-Libs/resolv-conf@v0.1.0 --name resolv_conf` | `resolv-conf` 0.7.6 | Apache-2.0 | **Blood 2.53×** | 10.3 KiB (-33%) |
| 246 | [**`cobs-framing`**](https://github.com/Blood-Libs/cobs-framing) | `v0.1.0` | `github:Blood-Libs/cobs-framing@v0.1.0 --name cobs_framing` | `cobs` 0.5.1 | Apache-2.0 | **Blood 1.29×** | 3.7 KiB (-56%) |
| 247 | [**`public-suffix`**](https://github.com/Blood-Libs/public-suffix) | `v0.1.0` | `github:Blood-Libs/public-suffix@v0.1.0 --name public_suffix` | `publicsuffix` 2.3.0 | Apache-2.0 | **Blood 1.71×** | 6.2 KiB (-69%) |
| 248 | [**`oci-spec`**](https://github.com/Blood-Libs/oci-spec) | `v0.1.0` | `github:Blood-Libs/oci-spec@v0.1.0 --name oci_spec` | `oci-spec` 0.10.0 | Apache-2.0 | **Blood 1.20×** | 22.9 KiB (-94%) |
| 249 | [**`git-mailmap`**](https://github.com/Blood-Libs/git-mailmap) | `v0.1.0` | `github:Blood-Libs/git-mailmap@v0.1.0 --name git_mailmap` | `gix-mailmap` 0.36.2 + `gix-actor` 0.45.0 | Apache-2.0 | **Blood 1.89×** | 8.5 KiB (-82%) |
| 250 | [**`proguard-map`**](https://github.com/Blood-Libs/proguard-map) | `v0.1.0` | `github:Blood-Libs/proguard-map@v0.1.0 --name proguard_map` | `proguard` 5.10.5 | Apache-2.0 | **Blood 2.96×** | 36.1 KiB (-36%) |
| 251 | [**`grok-patterns`**](https://github.com/Blood-Libs/grok-patterns) | `v0.1.0` | `github:Blood-Libs/grok-patterns@v0.1.0 --name grok_patterns` | `grok` 2.4.1 | Apache-2.0 | Rust 2.02× | 159.5 KiB (-52%) |
| 252 | [**`devicetree-fdt`**](https://github.com/Blood-Libs/devicetree-fdt) | `v0.1.0` | `github:Blood-Libs/devicetree-fdt@v0.1.0 --name devicetree_fdt` | `fdt-rs` 0.4.5 + `vm-fdt` 0.3.0 | Apache-2.0 | **Blood 1.30×** | 13.8 KiB (-44%) |
| 253 | [**`smbios-dmi`**](https://github.com/Blood-Libs/smbios-dmi) | `v0.1.0` | `github:Blood-Libs/smbios-dmi@v0.1.0 --name smbios_dmi` | `smbios-lib` 0.9.4 | MIT | **Blood 4.16×** | 5.7 KiB (-73%) |
| 254 | [**`netrc-auth`**](https://github.com/Blood-Libs/netrc-auth) | `v0.1.0` | `github:Blood-Libs/netrc-auth@v0.1.0 --name netrc_auth` | `netrc-rs` 0.1.2 | Apache-2.0 | **Blood 5.67×** | 7.8 KiB (-28%) |
| 255 | [**`mavlink-wire`**](https://github.com/Blood-Libs/mavlink-wire) | `v0.1.0` | `github:Blood-Libs/mavlink-wire@v0.1.0 --name mavlink_wire` | `mavlink` 0.21.1 | Apache-2.0 | **Blood 1.43×** | 5.3 KiB (-90%) |
| 256 | [**`logfmt-kv`**](https://github.com/Blood-Libs/logfmt-kv) | `v0.1.0` | `github:Blood-Libs/logfmt-kv@v0.1.0 --name logfmt_kv` | `logfmt` 0.0.2 | MIT | **Blood 4.82×** | 7.1 KiB (-9%) |
| 257 | [**`deb822-dpkg`**](https://github.com/Blood-Libs/deb822-dpkg) | `v0.1.0` | `github:Blood-Libs/deb822-dpkg@v0.1.0 --name deb822_dpkg` | `deb822-lossless` 0.5.21 + `debversion` 0.5.7 | Apache-2.0 | **Blood 6.88×** | 9.0 KiB (-97%) |
| 258 | [**`ublox-ubx`**](https://github.com/Blood-Libs/ublox-ubx) | `v0.1.0` | `github:Blood-Libs/ublox-ubx@v0.1.0 --name ublox_ubx` | `ublox` 0.10.0 | MIT | **Blood 1.28×** | 5.9 KiB (-65%) |
| 259 | [**`edid-display`**](https://github.com/Blood-Libs/edid-display) | `v0.1.0` | `github:Blood-Libs/edid-display@v0.1.0 --name edid_display` | `edid` 0.3.0 | MIT | **Blood 2.44×** | 3.6 KiB *(Rust N/A)* |
| 260 | [**`someip-wire`**](https://github.com/Blood-Libs/someip-wire) | `v0.1.0` | `github:Blood-Libs/someip-wire@v0.1.0 --name someip_wire` | `someip_parse` 0.7.2 | Apache-2.0 | **Blood 1.09×** | 5.0 KiB (-60%) |
| 261 | [**`fb2-ebook`**](https://github.com/Blood-Libs/fb2-ebook) | `v0.1.0` | `github:Blood-Libs/fb2-ebook@v0.1.0 --name fb2_ebook` | `fb2` 0.4.4 + `quick-xml` 0.30 + `chrono` 0.4 | MIT | **Blood 5.08×** | 22.4 KiB *(Rust N/A)* |
| 262 | [**`alpm-pkg`**](https://github.com/Blood-Libs/alpm-pkg) | `v0.1.0` | `github:Blood-Libs/alpm-pkg@v0.1.0 --name alpm_pkg` | `alpm-pkginfo` 0.7.0 + `alpm-types` 0.13.0 | Apache-2.0 | **Blood 25.57×** | 12.8 KiB (-95%) |
| 263 | [**`mt940-swift`**](https://github.com/Blood-Libs/mt940-swift) | `v0.1.0` | `github:Blood-Libs/mt940-swift@v0.1.0 --name mt940_swift` | `mt940` 1.1.1 + `chrono` 0.4 + `rust_decimal` 1.0 | MIT | **Blood 23.00×** | 12.5 KiB *(Rust N/A)* |
| 264 | [**`musicxml`**](https://github.com/Blood-Libs/musicxml) | `v0.1.0` | `github:Blood-Libs/musicxml@v0.1.0` | `musicxml` 1.1.2 | MIT | **Blood 5.23×** | 24.2 KiB (-92%) |
| 265 | [**`ipnet-cidr`**](https://github.com/Blood-Libs/ipnet-cidr) | `v0.1.0` | `github:Blood-Libs/ipnet-cidr@v0.1.0 --name ipnet_cidr` | `ipnet` 2.12.3 | Apache-2.0 | **Blood 1.78×** | 16.2 KiB (-16%) |
| 266 | [**`humantime`**](https://github.com/Blood-Libs/humantime) | `v0.1.0` | `github:Blood-Libs/humantime@v0.1.0` | `humantime` 2.4.0 | Apache-2.0 | **Blood 2.79×** | 6.7 KiB (-65%) |
| 267 | [**`borsh-codec`**](https://github.com/Blood-Libs/borsh-codec) | `v0.1.0` | `github:Blood-Libs/borsh-codec@v0.1.0 --name borsh_codec` | `borsh` 1.9.0 | Apache-2.0 | **Blood 1.55×** | 6.6 KiB (-51%) |
| 268 | [**`http-range`**](https://github.com/Blood-Libs/http-range) | `v0.1.0` | `github:Blood-Libs/http-range@v0.1.0 --name http_range` | `http-range-header` 1.1.0 | MIT | **Blood 1.89×** | 6.0 KiB (-50%) |
| 269 | [**`bytesize`**](https://github.com/Blood-Libs/bytesize) | `v0.1.0` | `github:Blood-Libs/bytesize@v0.1.0` | `bytesize` 2.9.0 | Apache-2.0 | **Blood 3.74×** | 4.0 KiB (-84%) |
| 270 | [**`scale-codec`**](https://github.com/Blood-Libs/scale-codec) | `v0.1.0` | `github:Blood-Libs/scale-codec@v0.1.0 --name scale_codec` | `parity-scale-codec` 3.8.0 | Apache-2.0 | **Blood 1.59×** | 8.4 KiB (-36%) |
| 271 | [**`eth-rlp`**](https://github.com/Blood-Libs/eth-rlp) | `v0.1.0` | `github:Blood-Libs/eth-rlp@v0.1.0 --name eth_rlp` | `alloy-rlp` 0.3.17 | Apache-2.0 | Rust 1.03× | 7.0 KiB (-53%) |
| 272 | [**`bip39-mnemonic`**](https://github.com/Blood-Libs/bip39-mnemonic) | `v0.1.0` | `github:Blood-Libs/bip39-mnemonic@v0.1.0 --name bip39_mnemonic` | `bip39` 3.0.0 | Apache-2.0 | **Blood 1.66×** | 20.0 KiB (-34%) |
| 273 | [**`woothee-ua`**](https://github.com/Blood-Libs/woothee-ua) | `v0.1.0` | `github:Blood-Libs/woothee-ua@v0.1.0 --name woothee_ua` | `woothee` 0.13.0 | Apache-2.0 | **Blood 5.41×** | 20.3 KiB (-93%) |
| 274 | [**`http-cache-policy`**](https://github.com/Blood-Libs/http-cache-policy) | `v0.1.0` | `github:Blood-Libs/http-cache-policy@v0.1.0 --name http_cache_policy` | `http-cache-semantics` 3.0.0 + `http` 1.4.0 | MIT | **Blood 5.84×** | 19.1 KiB (-66%) |
| 275 | [**`heck-case`**](https://github.com/Blood-Libs/heck-case) | `v0.1.0` | `github:Blood-Libs/heck-case@v0.1.0 --name heck_case` | `heck` 0.5.0 | MIT | **Blood 3.31×** | 9.9 KiB (-46%) |
| 276 | [**`email-address`**](https://github.com/Blood-Libs/email-address) | `v0.1.0` | `github:Blood-Libs/email-address@v0.1.0 --name email_address` | `email_address` 0.3.1 | MIT | **Blood 3.10×** | 6.7 KiB (-61%) |
| 277 | [**`data-url`**](https://github.com/Blood-Libs/data-url) | `v0.1.0` | `github:Blood-Libs/data-url@v0.1.0 --name data_url` | `data-url` 0.3.2 | MIT | **Blood 2.15×** | 10.0 KiB (-38%) |
| 278 | [**`deunicode`**](https://github.com/Blood-Libs/deunicode) | `v0.1.0` | `github:Blood-Libs/deunicode@v0.1.0` | `deunicode` 1.6.2 | MIT | **Blood 1.79×** | 165.8 KiB (-2%) |
| 279 | [**`snowball-stemmer`**](https://github.com/Blood-Libs/snowball-stemmer) | `v0.1.0` | `github:Blood-Libs/snowball-stemmer@v0.1.0 --name snowball_stemmer` | `rust-stemmers` 2.0.0 | MIT | Rust 1.05× | 17.4 KiB (-35%) |
| 280 | [**`cvss-score`**](https://github.com/Blood-Libs/cvss-score) | `v0.1.0` | `github:Blood-Libs/cvss-score@v0.1.0 --name cvss_score` | `cvss` 3.0.0 | Apache-2.0 | **Blood 10.25×** | 13.8 KiB (-57%) |
| 281 | [**`whatlang`**](https://github.com/Blood-Libs/whatlang) | `v0.1.0` | `github:Blood-Libs/whatlang@v0.1.0` | `whatlang` 0.18.0 | MIT | **Blood 6.60×** | 62.5 KiB (-13%) |
| 282 | [**`ssri-integrity`**](https://github.com/Blood-Libs/ssri-integrity) | `v0.1.0` | `github:Blood-Libs/ssri-integrity@v0.1.0 --name ssri_integrity` | `ssri` 9.2.0 | Apache-2.0 | **Blood 1.28×** | 24.6 KiB (-36%) |
| 283 | [**`eui48-mac`**](https://github.com/Blood-Libs/eui48-mac) | `v0.1.0` | `github:Blood-Libs/eui48-mac@v0.1.0 --name eui48_mac` | `eui48` 1.1.0 | MIT | **Blood 369.28×** | 3.7 KiB (-99%) |
| 284 | [**`osc-wire`**](https://github.com/Blood-Libs/osc-wire) | `v0.1.0` | `github:Blood-Libs/osc-wire@v0.1.0 --name osc_wire` | `rosc` 0.11.4 | MIT | **Blood 3.38×** | 8.9 KiB (-37%) |
| 285 | [**`sqids`**](https://github.com/Blood-Libs/sqids) | `v0.1.0` | `github:Blood-Libs/sqids@v0.1.0` | `sqids` 0.4.2 | MIT | **Blood 3.56×** | 9.0 KiB (-82%) |
| 286 | [**`eth-ssz`**](https://github.com/Blood-Libs/eth-ssz) | `v0.1.0` | `github:Blood-Libs/eth-ssz@v0.1.0 --name eth_ssz` | `ssz_rs` 0.9.0 | Apache-2.0 | **Blood 5.22×** | 10.8 KiB (-62%) |
| 287 | [**`garmin-fit`**](https://github.com/Blood-Libs/garmin-fit) | `v0.1.0` | `github:Blood-Libs/garmin-fit@v0.1.0 --name garmin_fit` | `fitparser` 0.12.0 | MIT | **Blood 12.83×** | 9.6 KiB *(Rust N/A)* |
| 288 | [**`zxcvbn`**](https://github.com/Blood-Libs/zxcvbn) | `v0.1.0` | `github:Blood-Libs/zxcvbn@v0.1.0` | `zxcvbn` 3.1.2 | MIT | **Blood 5.24×** | 552.9 KiB *(Rust N/A)* |
| 289 | [**`eth-abi`**](https://github.com/Blood-Libs/eth-abi) | `v0.1.0` | `github:Blood-Libs/eth-abi@v0.1.0 --name eth_abi` | `ethabi` 18.0.0 | Apache-2.0 | **Blood 2.27×** | 14.7 KiB (-42%) |
| 290 | [**`content-disposition`**](https://github.com/Blood-Libs/content-disposition) | `v0.1.0` | `github:Blood-Libs/content-disposition@v0.1.0 --name content_disposition` | `content_disposition` 0.4.0 | MIT | **Blood 3.21×** | 10.0 KiB (-94%) |
| 291 | [**`bip32-hd`**](https://github.com/Blood-Libs/bip32-hd) | `v0.1.0` | `github:Blood-Libs/bip32-hd@v0.1.0 --name bip32_hd` | `bip32` 0.6.1 | Apache-2.0 | **Blood 3.64×** | 49.7 KiB (-16%) |
| 292 | [**`git-url-parse`**](https://github.com/Blood-Libs/git-url-parse) | `v0.1.0` | `github:Blood-Libs/git-url-parse@v0.1.0 --name git_url_parse` | `git-url-parse` 0.6.0 | MIT | **Blood 11.71×** | 6.1 KiB (-94%) |
| 293 | [**`cookie`**](https://github.com/Blood-Libs/cookie) | `v0.1.0` | `github:Blood-Libs/cookie@v0.1.0` | `cookie` 0.18.4 | MIT | **Blood 2.18×** | 27.1 KiB (-31%) |
| 294 | [**`mediatype`**](https://github.com/Blood-Libs/mediatype) | `v0.1.0` | `github:Blood-Libs/mediatype@v0.1.0` | `mediatype` 0.23.0 | MIT | **Blood 2.40×** | 7.4 KiB (-59%) |
| 295 | [**`pem-rfc7468`**](https://github.com/Blood-Libs/pem-rfc7468) | `v0.1.0` | `github:Blood-Libs/pem-rfc7468@v0.1.0 --name pem_rfc7468` | `pem` 4.0.1 | MIT | **Blood 3.03×** | 10.1 KiB (-39%) |
| 296 | [**`asn1-der`**](https://github.com/Blood-Libs/asn1-der) | `v0.1.0` | `github:Blood-Libs/asn1-der@v0.1.0 --name asn1_der` | `der` 0.8.3 | Apache-2.0 | **Blood 1.65×** | 18.4 KiB (-60%) |
| 297 | [**`strsim`**](https://github.com/Blood-Libs/strsim) | `v0.1.0` | `github:Blood-Libs/strsim@v0.1.0` | `strsim` 0.11.1 | MIT | **Blood 3.33×** | 22.7 KiB (+66%) |
| 298 | [**`glob-match`**](https://github.com/Blood-Libs/glob-match) | `v0.1.0` | `github:Blood-Libs/glob-match@v0.1.0 --name glob_match` | `glob-match` 0.2.1 | MIT | **Blood 2.04×** | 7.8 KiB (-22%) |
| 299 | [**`unicode-bidi`**](https://github.com/Blood-Libs/unicode-bidi) | `v0.1.0` | `github:Blood-Libs/unicode-bidi@v0.1.0 --name unicode_bidi` | `unicode-bidi` 0.3.18 | Apache-2.0 | **Blood 2.52×** | 15.7 KiB (-53%) |
| 300 | [**`aho-corasick`**](https://github.com/Blood-Libs/aho-corasick) | `v0.1.0` | `github:Blood-Libs/aho-corasick@v0.1.0 --name aho_corasick` | `aho-corasick` 1.1.5 | MIT | **Blood 1.35×** | 21.6 KiB (-58%) |
| 301 | [**`x509-parser`**](https://github.com/Blood-Libs/x509-parser) | `v0.1.0` | `github:Blood-Libs/x509-parser@v0.1.0 --name x509_parser` | `x509-parser` 0.18.1 | MIT | **Blood 1.89×** | 15.4 KiB (-73%) |
| 302 | [**`cid-multihash`**](https://github.com/Blood-Libs/cid-multihash) | `v0.1.0` | `github:Blood-Libs/cid-multihash@v0.1.0 --name cid_multihash` | `cid` 0.11.4 | MIT | **Blood 1.75×** | 16.0 KiB (-58%) |
| 303 | [**`crc-catalog`**](https://github.com/Blood-Libs/crc-catalog) | `v0.1.0` | `github:Blood-Libs/crc-catalog@v0.1.0 --name crc_catalog` | `crc` 3.4.0 | MIT | **Blood 7.76×** | 173.6 KiB (+977%) |
| 304 | [**`data-encoding`**](https://github.com/Blood-Libs/data-encoding) | `v0.1.0` | `github:Blood-Libs/data-encoding@v0.1.0 --name data_encoding` | `data-encoding` 2.12.0 | MIT | **Blood 1.24×** | 18.4 KiB (-5%) |
| 305 | [**`weezl-lzw`**](https://github.com/Blood-Libs/weezl-lzw) | `v0.1.0` | `github:Blood-Libs/weezl-lzw@v0.1.0 --name weezl_lzw` | `weezl` 0.2.1 | MIT | **Blood 1.52×** | 8.5 KiB (-45%) |
| 306 | [**`scrypt`**](https://github.com/Blood-Libs/scrypt) | `v0.1.0` | `github:Blood-Libs/scrypt@v0.1.0` | `scrypt` 0.12.0 | Apache-2.0 | **Blood 1.02×** | 9.6 KiB (-18%) |
| 307 | [**`bcrypt`**](https://github.com/Blood-Libs/bcrypt) | `v0.1.0` | `github:Blood-Libs/bcrypt@v0.1.0` | `bcrypt` 0.19.3 | MIT | **Blood 1.18×** | 9.3 KiB (-60%) |
| 308 | [**`shellexpand`**](https://github.com/Blood-Libs/shellexpand) | `v0.1.0` | `github:Blood-Libs/shellexpand@v0.1.0` | `shellexpand` 3.1.2 | MIT | **Blood 1.51×** | 8.5 KiB (-50%) |
| 309 | [**`mime-guess`**](https://github.com/Blood-Libs/mime-guess) | `v0.1.0` | `github:Blood-Libs/mime-guess@v0.1.0 --name mime_guess` | `mime_guess` 2.0.5 | MIT | **Blood 2.32×** | 33.6 KiB (-36%) |
| 310 | [**`urlpattern`**](https://github.com/Blood-Libs/urlpattern) | `v0.1.0` | `github:Blood-Libs/urlpattern@v0.1.0` | `urlpattern` 0.6.0 + `url` 2.5.9 | MIT | **Blood 12.47×** | 56.1 KiB (-85%) |
| 311 | [**`ryu`**](https://github.com/Blood-Libs/ryu) | `v0.1.0` | `github:Blood-Libs/ryu@v0.1.0` | `ryu` 1.0.23 | Apache-2.0 | **Blood 1.05×** | 16.0 KiB (-21%) |
| 312 | [**`fast-float`**](https://github.com/Blood-Libs/fast-float) | `v0.1.0` | `github:Blood-Libs/fast-float@v0.1.0 --name fast_float` | `fast-float2` 0.2.4 | MIT | Rust 1.01× | 17.0 KiB (-26%) |
| 313 | [**`num-bigint`**](https://github.com/Blood-Libs/num-bigint) | `v0.1.0` | `github:Blood-Libs/num-bigint@v0.1.0 --name num_bigint` | `num-bigint` 0.5.1 + `num-integer` 0.1 + `num-traits` 0.2 | MIT | **Blood 1.39×** | 30.0 KiB (+6%) |
| 314 | [**`form-urlencoded`**](https://github.com/Blood-Libs/form-urlencoded) | `v0.1.0` | `github:Blood-Libs/form-urlencoded@v0.1.0 --name form_urlencoded` | `form_urlencoded` 1.2.3 | MIT | **Blood 1.90×** | 8.9 KiB (-12%) |
| 315 | [**`xxhash`**](https://github.com/Blood-Libs/xxhash) | `v0.1.0` | `github:Blood-Libs/xxhash@v0.1.0` | `twox-hash` 2.1.5 | MIT | Rust 1.06× | 9.1 KiB (-51%) |
| 316 | [**`html-escape`**](https://github.com/Blood-Libs/html-escape) | `v0.1.0` | `github:Blood-Libs/html-escape@v0.1.0 --name html_escape` | `html-escape` 0.3.1 | MIT | **Blood 1.33×** | 37.1 KiB (+9%) |
| 317 | [**`node-semver`**](https://github.com/Blood-Libs/node-semver) | `v0.1.0` | `github:Blood-Libs/node-semver@v0.1.0 --name node_semver` | `node-semver` 2.2.0 | Apache-2.0 | **Blood 1.57×** | 24.4 KiB (-22%) |
| 318 | [**`serde-qs`**](https://github.com/Blood-Libs/serde-qs) | `v0.1.0` | `github:Blood-Libs/serde-qs@v0.1.0 --name serde_qs` | `serde_qs` 1.1.3 | MIT | **Blood 1.56×** | 27.7 KiB (-54%) |
| 319 | [**`pkcs8-spki`**](https://github.com/Blood-Libs/pkcs8-spki) | `v0.1.0` | `github:Blood-Libs/pkcs8-spki@v0.1.0 --name pkcs8_spki` | `pkcs8` 0.11.0 | Apache-2.0 | **Blood 2.15×** | 15.7 KiB (-66%) |
| 320 | [**`mustache`**](https://github.com/Blood-Libs/mustache) | `v0.1.0` | `github:Blood-Libs/mustache@v0.1.0` | `mustache` 0.9.0 | MIT | **Blood 2.29×** | 63.7 KiB (+37%) |
| 321 | [**`miniz-oxide`**](https://github.com/Blood-Libs/miniz-oxide) | `v0.1.0` | `github:Blood-Libs/miniz-oxide@v0.1.0 --name miniz_oxide` | `miniz_oxide` 0.9.1 | MIT | **Blood 1.03×** | 15.6 KiB (-36%) |
| 322 | [**`dotenvy`**](https://github.com/Blood-Libs/dotenvy) | `v0.1.0` | `github:Blood-Libs/dotenvy@v0.1.0` | `dotenvy` 0.15.7 | MIT | **Blood 4.88×** | 16.0 KiB (-20%) |
| 323 | [**`aws-sigv4`**](https://github.com/Blood-Libs/aws-sigv4) | `v0.1.0` | `github:Blood-Libs/aws-sigv4@v0.1.0 --name aws_sigv4` | `aws-sigv4` 1.8.0 + `aws-credential-types` 1.4 + `aws-smithy-runtime-api` 1.23 | Apache-2.0 | **Blood 1.74×** | 26.4 KiB (-63%) |
| 324 | [**`json-patch`**](https://github.com/Blood-Libs/json-patch) | `v0.1.0` | `github:Blood-Libs/json-patch@v0.1.0 --name json_patch` | `json-patch` 6.0.0 | MIT | **Blood 1.57×** | 59.8 KiB (+8%) |
| 325 | [**`chacha20poly1305`**](https://github.com/Blood-Libs/chacha20poly1305) | `v0.1.0` | `github:Blood-Libs/chacha20poly1305@v0.1.0` | `chacha20poly1305` 0.11.0 | MIT | Rust 1.05× | 6.2 KiB (-56%) |
| 326 | [**`typed-path`**](https://github.com/Blood-Libs/typed-path) | `v0.1.0` | `github:Blood-Libs/typed-path@v0.1.0 --name typed_path` | `typed-path` 0.13.0 | MIT | **Blood 2.09×** | 14.4 KiB (-19%) |
| 327 | [**`kurbo`**](https://github.com/Blood-Libs/kurbo) | `v0.1.0` | `github:Blood-Libs/kurbo@v0.1.0` | `kurbo` 0.13.2 | MIT | Rust 1.14× | 45.0 KiB (-14%) |
| 328 | [**`statrs`**](https://github.com/Blood-Libs/statrs) | `v0.1.0` | `github:Blood-Libs/statrs@v0.1.0` | `statrs` 0.19.1 | MIT | **Blood 1.01×** | 22.5 KiB (-44%) |
| 329 | [**`rustfft`**](https://github.com/Blood-Libs/rustfft) | `v0.1.0` | `github:Blood-Libs/rustfft@v0.1.0` | `rustfft` 6.4.1 | MIT | Rust 2.22× | 35.1 KiB (-70%) |
| 330 | [**`multiaddr`**](https://github.com/Blood-Libs/multiaddr) | `v0.1.0` | `github:Blood-Libs/multiaddr@v0.1.0` | `multiaddr` 0.19.1 | MIT | **Blood 2.64×** | 27.9 KiB (-55%) |
| 331 | [**`memchr`**](https://github.com/Blood-Libs/memchr) | `v0.1.0` | `github:Blood-Libs/memchr@v0.1.0` | `memchr` 2.8.4 | MIT | **Blood 1.81×** | 11.4 KiB (-30%) |
| 332 | [**`sha3`**](https://github.com/Blood-Libs/sha3) | `v0.1.0` | `github:Blood-Libs/sha3@v0.1.0` | `sha3` 0.12.0 | MIT | **Blood 1.06×** | 4.5 KiB (-61%) |
| 333 | [**`blake2`**](https://github.com/Blood-Libs/blake2) | `v0.1.0` | `github:Blood-Libs/blake2@v0.1.0` | `blake2` 0.11.0 | MIT | Rust 2.05× | 7.8 KiB (-45%) |
| 334 | [**`aes-gcm-siv`**](https://github.com/Blood-Libs/aes-gcm-siv) | `v0.1.0` | `github:Blood-Libs/aes-gcm-siv@v0.1.0 --name aes_gcm_siv` | `aes-gcm-siv` 0.12.1 | MIT | Rust 4.68× | 9.6 KiB (-47%) |
| 335 | [**`spade`**](https://github.com/Blood-Libs/spade) | `v0.1.0` | `github:Blood-Libs/spade@v0.1.0` | `spade` 2.15.1 | MIT | Rust 2.23× | 20.5 KiB (-59%) |
| 336 | [**`ammonia`**](https://github.com/Blood-Libs/ammonia) | `v0.1.0` | `github:Blood-Libs/ammonia@v0.1.0` | `ammonia` 4.2.8 | MIT | **Blood 3.09×** | 77.6 KiB (-75%) |
| 337 | [**`phonenumber`**](https://github.com/Blood-Libs/phonenumber) | `v0.1.0` | `github:Blood-Libs/phonenumber@v0.1.0` | `phonenumber` 0.3.10+9.0.33 | Apache-2.0 | **Blood 1725.59×** | 71.8 KiB (-86%) |
| 338 | [**`linkify`**](https://github.com/Blood-Libs/linkify) | `v0.1.0` | `github:Blood-Libs/linkify@v0.1.0` | `linkify` 0.12.0 | MIT | **Blood 1.61×** | 7.9 KiB (-46%) |
| 339 | [**`xorf`**](https://github.com/Blood-Libs/xorf) | `v0.1.0` | `github:Blood-Libs/xorf@v0.1.0` | `xorf` 0.13.0 | MIT | **Blood 1.22×** | 8.7 KiB (-42%) |
| 340 | [**`reed-solomon`**](https://github.com/Blood-Libs/reed-solomon) | `v0.1.0` | `github:Blood-Libs/reed-solomon@v0.1.0 --name reed_solomon` | upstream Rust crate | MIT | **Blood 1.04×** | 20.9 KiB (-76%) |

## Headline Benchmark Findings (All 340 Libraries · Blood `v0.0.26` vs Rust `1.101`, Ryzen 9 9950X3D)

- **Native x86_64 speed:** Blood wins **315/340** overall (geometric mean: **Blood 2.52× faster**). Across the 14 optimized `v0.2.0` Wave 1 libraries, Blood wins **14/14** (**Blood 2.03× faster** geometric mean — a **2.44×** speedup over `v0.1.0`!).
- **Freestanding `wasm32-unknown-unknown` (0 host imports):** **Blood 340/340 (100%)** vs **Rust 302/340 (89%)** — 38 Rust crates require `wasm-bindgen` / fail freestanding. On the 302 shared WASM pairs, Blood wins **277/302** (geometric mean: **Blood 2.41× faster**).
- **Binary & WASM size:** Blood is smaller on **336/340 native ELFs** (**-57%** geometric mean) and **279/302 shared WASM modules** (**-60%** geometric mean on `size + wasm-opt -Oz` gzip, down to `2.2 KiB` (`spirv-wire`), `2.3 KiB` (`ntp-wire`), `2.4 KiB` (`fastcgi-wire`)).
- **Peak RSS:** Blood uses less memory on **330/340** libraries (**-27%** geometric mean).

See [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks) for the full report, `v0.1.0 → v0.2.0` evolution, methodology, honest caveats, anti-cheat checksums, and Docker reproduction commands.
