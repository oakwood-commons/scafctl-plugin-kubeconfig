# scafctl-plugin-kubeconfig

Kubeconfig and cluster operations provider plugin for scafctl (`CapabilityKubeconfig`). Keeps Kubernetes `client-go` / `clientcmd` dependencies out of `scafctl` core while backing `scafctl kube` cluster workflows and direct provider execution.

## Names

This plugin uses the following names across different surfaces:

| Surface | Value |
|---------|-------|
| Repository | `scafctl-plugin-kubeconfig` |
| Go module | `github.com/oakwood-commons/scafctl-plugin-kubeconfig` |
| Binary | `scafctl-plugin-kubeconfig` |
| Provider name | `kubeconfig` |
| Catalog artifact | `kubeconfig` |

The **provider name** comes from the RPC contract (`GetProviders` / `GetProviderDescriptor`), not from the binary filename.

## Installation

~~~bash
# Build from source using root actions.yaml
scafctl run action build

# Or download from GitHub releases
gh release download --repo oakwood-commons/scafctl-plugin-kubeconfig
~~~

## Usage

The `kubeconfig` provider implements `CapabilityKubeconfig` with six operations dispatched via `operation`:

- `kubeconfig_write`: Merge an exec-credential cluster, user, and context entry into a kubeconfig file.
- `kubeconfig_remove`: Remove a cluster, user, and context entry from a kubeconfig file.
- `current_server`: Read the API server URL for the active or named kubeconfig context.
- `detect_auth_type`: Probe OpenShift OAuth and OIDC discovery endpoints (`oauth`, `oidc`, or `auto`).
- `reachable`: Check cluster `/healthz` reachability.
- `whoami`: Run a Kubernetes `SelfSubjectReview` for a bearer token.

It is invoked automatically by `scafctl kube` commands (`login`, `logout`, `status`, `list`) or directly via `scafctl run provider`:

~~~bash
scafctl run provider kubeconfig operation=current_server
~~~

Solutions can also bundle the plugin via `bundle.plugins` (see [examples/solution.yaml](examples/solution.yaml) for a complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: kubeconfig
      kind: provider
      version: ">=0.1.0"
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml --dry-run
scafctl run solution -f examples/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests with race detector
scafctl run action test

# Run tests with atomic coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Build plugin binary
scafctl run action build

# Full local CI pipeline (format-check, lint, test, build)
scafctl run action ci
~~~

## Local Testing

Verify the plugin end-to-end against a locally packaged catalog artifact:

~~~bash
# 1. Build the binary
scafctl run action build

# 2. Package into the local scafctl catalog
scafctl build plugin --force \
  --name kubeconfig \
  --kind provider \
  --version 99.0.0 \
  --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-kubeconfig$(go env GOEXE)"

# 3. Validate and run the example solution
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Release

Tagged `v*` pushes run the shared [`plugin-release.yml@v1`](.github/workflows/release.yaml) workflow in `oakwood-commons/.github`, which:

1. Runs `go test -race` against the tagged commit.
2. Builds release archives (`linux`, `darwin`, `windows` across `amd64` and `arm64`) via GoReleaser v2, generates archive SBOMs, and signs checksums with keyless Cosign.
3. Packages all six platform binaries into `ghcr.io/oakwood-commons/providers/kubeconfig`, pushes the artifact and refreshes `catalog-index` using the workflow's built-in `GITHUB_TOKEN`, signs the OCI artifact digest with keyless Cosign (GitHub Actions OIDC), and verifies both the signature and catalog index entry.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
