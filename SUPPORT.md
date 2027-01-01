# Support

## Finding a Package

- Browse all libraries by category in [`CATALOG.md`](CATALOG.md).
- Compare native x86_64, WASM32, RSS, ELF size, and test suites in [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

## Questions & Troubleshooting

1. **Hyphenated package names:** When adding a repo with hyphens via `blood pkg add`, pass `--name` with underscores (for example, `blood pkg add github:Blood-Libs/mail-parser@v0.2.4 --name mail_parser`).
2. **Blood cache directories:** Blood `v0.0.26` requires `BLOOD_DB` and `BLOOD_PKG_CACHE` to point outside the package checkout directory.
3. **Compiler bugs vs library bugs:** Check whether the issue reproduces on `blood check` / `--engine vm` / `--engine native`. Compiler issues belong on [`anomalyco/blood`](https://github.com/anomalyco/blood/issues); library behavior or parity bugs belong in the corresponding `Blood-Libs/<repo>` issue tracker.

For security issues, see [`SECURITY.md`](SECURITY.md).

<!-- blood-libs:sponsor:start -->
## Sponsorship

Blood-Libs libraries, CI infrastructure, and benchmark suites are maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/sobre).
<!-- blood-libs:sponsor:end -->
