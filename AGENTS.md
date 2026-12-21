# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-kubeconfig`, a scafctl provider plugin exposing the `kubeconfig` provider (`CapabilityKubeconfig`) for kubeconfig management and Kubernetes/OpenShift cluster operations.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-kubeconfig (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name kubeconfig --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-kubeconfig$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml --dry-run
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-kubeconfig/main.go`: Plugin entrypoint calling `sdkplugin.Serve(&kubeconfig.Plugin{})`.
- `internal/kubeconfig/provider.go`: `kubeconfig.Plugin` implementation of `ProviderPlugin`, input/output schemas, operation dispatch, and `DescribeWhatIf`.
- `internal/kubeconfig/kubeconfig_ops.go`: `clientcmd` operations (`kubeconfig_write`, `kubeconfig_remove`, `current_server`).
- `internal/kubeconfig/cluster_ops.go`: Cluster HTTP/API operations (`detect_auth_type`, `reachable`, `whoami`).
- `internal/kubeconfig/sanitize.go`: DNS-subdomain-safe cluster/context/user name normalization.
- `internal/kubeconfig/types.go`: Operation constants, typed input structs, and wire-map coercion helpers.
- `internal/kubeconfig/provider_test.go`: Table-driven unit tests (`clientcmd` + `httptest`) and benchmarks.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `kubeconfig` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"kubeconfig"`), `CapabilityKubeconfig`, operations (`kubeconfig_write`, `kubeconfig_remove`, `current_server`, `detect_auth_type`, `reachable`, `whoami`), `WriteOperations` (`kubeconfig_write`, `kubeconfig_remove`), and `OutputSchemas` (including required boolean `success`).
- **Side-effect-free and redacted WhatIf**: `DescribeWhatIf` must perform no network, filesystem, or process mutations and must never echo raw bearer tokens (`token`) or credentials.
- **TLS and file safety**: Verify cluster TLS certificates by default (`ca_data` preferred over opt-in `insecure_skip_tls`) and keep kubeconfig directory/file permissions tight (`0700` / `0600`).
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
