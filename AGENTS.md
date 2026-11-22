# AGENTS.md

TokenGate is a Go 1.23+ release gate for self-hosted LLM serving. It compares a baseline and candidate against policy, checks each scenario and repeat independently, and produces a decision that CI can act on. The gate, importer and demo use only the Go standard library.

## Start with the smallest relevant context

- Decision and reporting: [`cmd/tokengate/main.go`](cmd/tokengate/main.go).
- Import and evidence: [`cmd/tokengate/import.go`](cmd/tokengate/import.go), [`cmd/tokengate/evidence.go`](cmd/tokengate/evidence.go), and [the capture contract](docs/benchmarking.md).
- Expected end-to-end behavior: [`cmd/demo`](cmd/demo), [synthetic fixtures](examples), and [offline CI](.github/workflows/ci.yml).

## Repeatable workflows

**Change a gate rule or report.** Identify the invariant before editing. Add a focused regression test using the smallest synthetic fixture that reproduces the issue. For a latency or throughput change, check a candidate where one repeat breaches the budget and all other repeats pass; promotion must still block. Preserve exit codes: **0 PASS**, **1 BLOCK**, **2 INVALID**. Check any report for matching per-repeat decisions. Never average percentiles across runs.

**Change the importer or provenance checks.** Keep the vLLM 0.11.0 format contract explicit. Test a good import and malformed or mismatched evidence. Check that changed inputs cannot pass as comparable, existing report files are not overwritten, and release mode (`-require-measured`) rejects synthetic and legacy summaries. Keep raw hashes as evidence of file identity, not authentication of the workload.

## Verify and hand off

```sh
go test -count=1 ./...
go vet ./...
go build ./...
go run ./cmd/demo
```

For Go changes, format touched files with `gofmt`. If editing benchmark capture, also run `bash -n scripts/benchmark.sh`. The offline demo must independently verify PASS, BLOCK, and INVALID, then exit 0 itself. Report the actual checks run, their results, and anything left unverified.

Use local synthetic fixtures by default. Do not install or download models, send traffic to a live endpoint, or spend GPU budget without explicit approval. A real run needs an operator-approved test endpoint, a pinned configuration, and fresh evidence directories. Never commit credentials, private prompts, or generated reports. The bundled fixtures verify software behavior; they are not measured model performance. Flag changes to policy semantics, supported input formats, and report fields for human review.
