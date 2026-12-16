# KubeVirt Development Workflow

Local workflow reference for developing, testing, and preparing pull
requests in `kubevirt.io/kubevirt`. All commands and behaviors were
verified against `main` in December 2026 (worktree builds, a local e2e
run against the k8s-1.37 provider, and `make generate`).

Upstream basics live in the repo's own
[getting-started guide](../../kubevirt.io/kubevirt/docs/getting-started.md).
This file records the local workflow order, repo-specific checks, and
environment gotchas the upstream docs do not cover. General git, commit,
and PR rules are in
[Git Workflow Details](git-workflow-details.md),
[Conventional Commits](conventional-commits.md), and
[PR Guidelines](pr-guidelines.md); they apply unchanged.

## Running tests

### Unit tests

- `go test ./<pkg>/... -count=1` — suites are Ginkgo v2 with dot imports
  (`testutils.KubeVirtTestSuiteSetup` bootstraps them) and are quiet on
  success: Ginkgo output is suppressed and only package results print.
- To see which specs ran and their outcomes, write a JSON report and
  count the `State` fields:
  `go test ./<pkg>/ -ginkgo.json-report=/tmp/report.json`, then grep
  `"State": *"passed|skipped|failed"`.
- `go test -race` works; `pkg/virt-api/rest` is built with race
  detection on in bazel as well.

### End-to-end tests (kubevirtci)

Minimal sequence for a focused e2e run against a locally deployed build:

```bash
KUBEVIRT_PROVIDER=k8s-1.37 KUBEVIRT_NUM_NODES=1 make cluster-up
make cluster-sync
KUBEVIRT_E2E_FOCUS="<spec text>" make functest
```

- One node suffices for control-plane-only specs. Node VMs are QEMU:
  5120M memory and 6 vCPUs by default (`KUBEVIRT_MEMORY_SIZE`,
  `KUBEVIRT_NUM_VCPU`). The provider image is multi-GB on first pull.
- `make cluster-sync` builds and deploys the working tree (the long
  pole, roughly 20-40 minutes cold).
- Quarantined specs run locally by default: `hack/functests.sh` applies
  no `(!QUARANTINE)` label filter; only the CI wrapper
  (`automation/test.sh`, when `KUBEVIRT_QUARANTINE` is unset) excludes
  them. No extra flags are needed to include quarantined specs locally.
- Bound the suite with `KUBEVIRT_FUNC_TEST_GINKGO_TIMEOUT` (default 4h).
- `make functest` runs `_out/tests/tests.test` through ginkgo directly;
  only `make conformance` routes through sonobuoy.

## Before creating a pull request

Beyond the general validation rules in
[Git Workflow Details](git-workflow-details.md#validation-before-committing):

1. **`make generate`** — the prow presubmit runs `make generate-verify`,
   which fails the PR when generated files drift. New or changed Go
   files need gazelle `BUILD.bazel` updates (srcs and deps), and
   `go.mod` dependency changes ripple into BUILD files. Run it, then
   amend the churn into the change; expect only files tied to the
   change (see the gotcha below for running it from a worktree).
2. **Unit and race** on every touched package:
   `go test -race ./<touched>/... -count=1`.
3. **Focused e2e** when test or component behavior changed: the
   cluster-up → cluster-sync → focused `make functest` sequence above,
   so the spec runs against the actual build.
4. **goimports** on touched files; bazel's fmt check enforces it too.
5. **License headers**: `hack/license-header/license-header-check.sh`;
   new files use the standard KubeVirt header with
   `Copyright The KubeVirt Authors.` (see
   [Source File Header Guidelines](file-header-guidelines.md)).
6. **DCO sign-off** is mandatory: `git commit --signoff` (see
   [Conventional Commits](conventional-commits.md)).

## Environment gotchas

1. **The build container cannot use git worktrees.** `hack/dockerized`
   rsyncs the tree into a persistent container volume; a worktree's
   `.git` is a pointer file to a host path that does not exist inside
   the container, so git fails there and bazel's workspace-status
   stamping aborts (`KUBEVIRT_GIT_VERSION: unbound variable` in
   `hack/print-workspace-status.sh`). Build, generate, and run e2e from
   a standalone `rsync` copy that has its own `git init`, one commit,
   and a tag matching `v[0-9]*` (version stamping needs
   `git describe --match='v[0-9]*' --tags` to succeed).
2. **kubevirtci cluster-up on nftables-only hosts** (e.g. recent
   Fedora): the dnsmasq container uses legacy iptables and needs the
   `ip_tables`, `iptable_nat`, `ip6_tables`, and `ip6table_nat` kernel
   modules loaded (`sudo modprobe ...`); the NAT tables auto-load once
   the core modules are present. Symptom of the missing modules:
   `can't initialize iptables table 'nat': Table does not exist`.
3. **Always pass KUBECONFIG explicitly** to
   `kubevirtci/_ci-configs/<provider>/.kubectl`; without it the binary
   silently uses the user's default kubeconfig, which may point at a
   different cluster.
4. **golangci-lint toolchain skew**: a locally installed or dockerized
   golangci-lint built with an older Go cannot decode the repo's
   current export data and aborts on startup. `go vet` plus the CI
   presubmits are the practical fallback. The main configured lint pass
   covers only the curated paths in `hack/linter/lint-paths.txt`; the
   ginkgolinter pass covers `./pkg/...` and `./tests/...`.
