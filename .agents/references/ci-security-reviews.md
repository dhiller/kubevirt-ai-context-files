# CI Security Reviews (kubevirt.org)

## Scope

Pointers to the security review plans for CI secret retrieval in kubevirt.org
repositories, written after the HashiCorp CI breach
([HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844),
December 2026): stolen long-lived bot tokens pushed secret-stealing GitHub
Actions workflows to 12 repositories from throwaway branches, and the payloads
that ran with production credentials were a Go `init()` in a test file and a
composite-action edit executed by the victim's own PR pipeline. Public
reconstructions: the
[StepSecurity payload timeline](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)
and the
[Aikido analysis](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk).

## Where the Plans Live

The canonical documents are internal (Red Hat Jira, SSO-gated). Do not copy
their content into this repository:

- [CNV-103715](https://redhat.atlassian.net/browse/CNV-103715) — GitHub
  workflow secret retrieval: exposure scan of the org's workflow files, PR
  review checklist, and the enforcement backlog (action SHA pinning, bot-token
  rotation, zizmor/actionlint as blocking checks).
- [CNV-103716](https://redhat.atlassian.net/browse/CNV-103716) — Prow job
  secret retrieval: verified exposures with file:line evidence, presubmit
  trigger-permission verification, kubeconfig attack-vector analysis, the
  enforcement backlog, and open verification items.

## Re-verification Recipes

Cheap read-only checks that confirm the documented conclusions still hold.
Run them before relying on the plans; when one fails, the underlying analysis
needs a refresh, not just this file. Apply the
[data-freshness](data-freshness.md) principle: detect freely, propose updates.

1. **Trigger rules** (documented in
   [external-pr-review.md](external-pr-review.md)): confirm every `triggers:`
   entry except `kubevirt/kubevirt-no-bazel` sets `ignore_ok_to_test: true` in
   `github/ci/prow-deploy/kustom/base/configs/current/plugins/plugins.yaml`.
2. **Credential-bearing presubmits**: before triggering a presubmit for an
   external PR, review the selected job's credential access; hold the trigger
   when access is unclear and get security sign-off for credential-bearing
   jobs. The inventory of affected lanes lives in the internal plan (see
   above); re-run the checks there before relying on this conclusion.
3. **GitHub workflow pinning and secret fan-out**: re-run the scan across
   `kubevirt.io/*/.github/workflows/`: every `uses:` ref must be a full commit
   SHA, and enumerating `secrets.*` references surfaces long-lived bot tokens
   with high fan-out.
4. **Label gap**: the `ok-to-test` label still grants standing trust when
   applied manually even though the `/ok-to-test` command is ignored (see
   [external-pr-review.md](external-pr-review.md)). Check
   `grep -n "ok-to-test" github/ci/prow-deploy/kustom/base/configs/current/labels/labels.yaml`.

## Sensitivity Rules

This repository publishes whitelisted paths to a public repository. Never add
exposure inventories, file:line target lists, or attack narratives to
whitelisted paths — they belong in the internal tracker. `.gitignore` reduces
accidental staging but does not protect tracked or force-added files; review
every outgoing commit before pushing.
