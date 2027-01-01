## Summary

<!-- What changed and why? Link the related issue or upstream reference if applicable. -->

## Checklist

- [ ] `package.blood` declares `caps: []`
- [ ] Zero `std.Unsafe` and zero `extern service` introduced
- [ ] `blood check` passes with zero errors
- [ ] `blood test --engine vm` and `blood test --engine native` pass
- [ ] `blood lint` reports zero findings
- [ ] `README.md`, `CHANGELOG.md`, and `NOTICE.md` updated if public API or upstream ref changed
- [ ] Benchmark impact noted (with FNV-1a checksum parity if hot paths changed)
