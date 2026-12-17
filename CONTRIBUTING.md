# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run the standalone Go baseline below.
3. Identify direct consumers of any changed public contract.
4. Preserve unrelated work and generated/corpus provenance.

Repository-wide checks run from `scripts/check.sh`; repository-specific checks
belong under `verification/` and must be documented here and in the relevant
technical guide.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable entries in the
[specification decision register](docs/specification-decisions.md), and complete
the Specification Decisions section of the pull request template. An
unresolved interpretation or stale source pin is release-blocking; peer
behavior cannot silently select policy.

Mutation testing is optional and developer-local, not a PR prerequisite.

Do not add permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

The module declares no services or test/build tags. Existing builder,
discovery, observer, reference and HTTP-store TestMain checks also retain
goroutine cleanup assertions in ordinary tests.

CI also runs the conformance tests, regenerates the conformance matrix with
`go run ./internal/specification/cmd/specmatrix` and fails on drift, runs the
pinned JSON-RPC interoperability consumer
(`verification/check-jsonrpc-integration.sh`) and a short fuzz smoke for each
of the 12 native fuzz targets. The interoperability consumer uses a temporary
module with the candidate root and published JSON-RPC dependency; it does not
prove that the candidate is published. For longer local exploration, select
one target:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzDecodeOpenRPCDocument$' -fuzztime=2s -parallel=1 -timeout=2m ./parse
```

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
