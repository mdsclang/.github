# Contributing

Thanks for helping improve `mdsclang`.

## Guidelines
- **Keep dependencies minimal:** `mdsc` targets the Go standard library (Go 1.24+) with zero external runtime dependencies.
- **Keep output deterministic:** Identical `.mds` inputs must always produce byte-identical `.md` output.
- **Include golden tests:** Parser and emitter changes should include corresponding input and expected output fixtures.
- **Small, focused PRs:** One feature, fix, or spec change per pull request.

## Local Checks
Before opening a PR in `mdsc`:
```bash
go test ./...
```
