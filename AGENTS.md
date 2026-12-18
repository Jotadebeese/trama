# trama — Agent Instructions

## Spec & Build Order
- Read `V1_SPEC.md` before writing code. Follow the Phase 1 (shared contracts + `internal/timeline` + `internal/config` + `internal/cache`) → Phase 2 (independent packages) build order.
- Delete or archive `V1_SPEC.md` once v1 is implemented and verified.

## Verification Commands
- Unit & invariant tests: `go test -race ./...`
- Build static binary: `CGO_ENABLED=0 go build -o bin/trama ./cmd/trama`
- Vet: `go vet ./...`

## Hard Invariants
- Keep core strictly NLE-agnostic, provider-agnostic, and local-file-only (no hardcoded Notion/Dropbox/Adobe dependencies in `internal/`).
- Timeline model must use exact rational frame math (`RationalRate` + `int64` frames)—never floating-point seconds.
- LLMs must select cuts by integer word/utterance IDs only; Go resolves all timestamps deterministically.
- Enforce recurring gotchas in `tests/invariants_test.go` (synthetic FFmpeg clips, golden FCP7 XML + OTIO checks).
