
# AGENTS.md

This file provides guidance to AI agents such as Gemini or Claude when working with code in the repositories located in this directory.

## Files containing context for AI agents in this directory tree

Files in any of the subdirectories of this directory named `AGENTS.md` contain
information applying to any agent visiting that directory. Files named after the
name of an agent, such as `GEMINI.md` or `CLAUDE.md` contain information for that
specific agent only.

## General Workflow

For general workflow rules (branching, conventional commits, draft PRs, git remote configuration, validation before committing, PR descriptions), see the [top-level AGENTS.md](../AGENTS.md). KubeVirt-specific git, PR and Jira rules follow below.

## Git, PR and Jira specifics for kubevirt.io repositories

- **Push to `fork` remote only** — in these repositories `origin` is upstream
- **DCO sign-off required** — all commits must be DCO-signed-off using `git commit --signoff`, which adds the committer's `Signed-off-by:` trailer. This is separate from cryptographic signing with `-S`.
- **CodeRabbit reviews**: post `@coderabbitai review` (or `@coderabbitai full review` for a from-scratch pass) as a PR comment (not API reviewer requests). CodeRabbit reviews new PRs and pushes automatically; see [pr-guidelines.md](../.agents/references/pr-guidelines.md#requesting-coderabbit-reviews) for command details.
- **Jira sync**: include `Jira-ticket: https://redhat.atlassian.net/browse/CNV-XXXX` in PR body
- **Test triggers**: combine all `/test` commands into a single PR comment
- **Prow CI**: the approve plugin supports OWNERS regex filters. Use `/test {lane}` to trigger specific lanes, `/retest` for all failed required jobs. Never use `/retest {lane}`. See [prow-knowledge.md](../.agents/references/prow-knowledge.md) for full details.
- **Jira**: follow [jira-guidelines.md](../.agents/references/jira-guidelines.md) when creating or updating Jira issues: propose the creation defaults, present the intended changes, and obtain explicit user confirmation before writing to Jira.

## Overview

This directory contains the KubeVirt organization's collection of repositories. KubeVirt is a Kubernetes add-on that enables virtualization functionality, allowing users to run virtual machines alongside containers in Kubernetes clusters. Each subdirectory is an independent Git repository — check each repo's README.md and AGENTS.md for specific guidance.

## Creating Issues

### SIG and WG Labelling

When a user mentions a **SIG** or **WG** in the context of creating an issue, apply the label via Prow command (`/sig {name}` or `/wg {name}`) in the issue body or as a comment.

For operator-related tests or failures (including tests tagged `sig-operator`),
use `/sig control-plane` when tagging GitHub issues, not `/sig operator`.

| SIG labels | WG labels |
|---|---|
| `sig/api`, `sig/buildsystem`, `sig/ci`, `sig/compute`, `sig/control-plane`, `sig/documentation`, `sig/network`, `sig/observability`, `sig/release`, `sig/scale`, `sig/security`, `sig/storage`, `sig/testing` | `wg/aie`, `wg/arch-arm`, `wg/arch-s390x`, `wg/code-quality` |

Authoritative source: `project-infra/github/ci/prow-deploy/files/labels.yaml`

### Issue and PR Lifecycle Labels

`lifecycle/stale`, `lifecycle/rotten` and `lifecycle/frozen` are managed by
Prow: hourly bot jobs mark inactive items stale → rotten → closed (issues:
90d +30d +30d; PRs: 45d +14d +7d). Plain comments never clear a label — post
`/remove-lifecycle stale` as a new comment (or `/lifecycle frozen` to exempt
an issue). See
[Issue and PR Lifecycle Labels](../.agents/references/prow-knowledge.md#issue-and-pr-lifecycle-labels-stale-rotten-frozen)
for the full reference.

### Clustered Failures

A **clustered failure** is defined as a failure that occurs more than five times.

### Analyzing Build and PR Failures

When analysis produces a **build URL** or **pull request URL** as an intermediate result, use the corresponding skill:
- **Build URL** → `analyze-build` skill
- **PR URL** → `analyze-pr-builds` skill

## CI/CD and Test Stability Reports

- **TestGrid**: https://testgrid.k8s.io/kubevirt
- **CI Health Dashboard**: https://kubevirt.io/ci-health/#kubevirtkubevirt
- **CI Search**: https://search.ci.kubevirt.io/
- **Flakefinder**: https://storage.googleapis.com/kubevirt-prow/reports/flakefinder/kubevirt/kubevirt/index.html
- **Flake stats (14d)**: https://storage.googleapis.com/kubevirt-prow/reports/flakefinder/kubevirt/kubevirt/flake-stats-14days.html
- **Presubmit report**: https://storage.googleapis.com/kubevirt-prow/reports/e2ejobs/kubevirt/kubevirt/presubmits.html
- **Periodic report**: https://storage.googleapis.com/kubevirt-prow/reports/e2ejobs/kubevirt/kubevirt/periodics.html

## Voice — KubeVirt extensions to the global persona

The global persona (advisor rules, voice register, recurring moves, samples)
lives in `~/.config/opencode/AGENTS.md`. These extensions apply when writing
reviews, issues and comments in the kubevirt org:

- **Approving reviews end with Prow commands** on their own lines: `/lgtm`
  and `/approve`.
- **Block via Prow**: `/hold` + what you don't see + links + your suspicion +
  the named person + a concrete question:

  ```text
  /hold

  I don't see this test executed, both the [1.23 sig compute lane](<link>) run
  and the [1.23 sig compute migrations](<link>) show this test as skipped,
  same for the one below. I'd expect these tests to get executed in either
  lane.

  I suspect that this test is skipped now due to missing test expectations.
  @<user>, can you please take a look why the tests are getting skipped?
  ```

- **Flaky-test reports** follow the repo issue template: test name in
  backticks, impact numbers, `/kind flake` + `/sig {name}` (see SIG and WG
  Labelling above), flakefinder report links — always a dated report URL,
  never the moving "latest" one — and a decision plan:
  - the flake is a bug: `/triage accepted`, create a PR fixing it, reference
    the issue, keep the issue open until the test no longer fails
  - the flake is non-critical or hard to fix: quarantine the test by adding
    the `[QUARANTINE]` tag to the test name and the [Quarantine
    decorator](https://github.com/kubevirt/kubevirt/blob/main/tests/decorators/decorators.go)
    in a PR, referencing the issue
  - there was an infrastructure issue (anything "below" the testcase):
    `/triage infra-issue`, close the issue with a comment detailing the
    infrastructure problem
- **Recurrence updates** re-link the evidence with the rank:
  `Flakyness spotted again, #5 on current flake stats report: <link>`
- **Evidence for CI claims** comes from the reports listed in the
  CI/CD and Test Stability Reports section above; when linking a flakefinder
  report use the dated URL, not the moving latest one.
