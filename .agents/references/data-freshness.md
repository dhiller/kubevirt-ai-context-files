# Data Freshness Before Investigations

## Scope

Follow this reference before starting an investigation whose conclusions depend
on local repository state or on locally generated and cached data: CI failure,
build, PR, flake, and lane analyses, and any task that reads code, job
definitions, or test results from a local checkout. The goal is to surface
stale inputs before they contaminate the analysis: detect, report, and propose
the update — do not refresh silently.

## Principle: Detect Freely, Update on Approval

- **Detect without asking.** Fetching remote refs and reading local metadata do
  not touch the working tree. Run detection automatically.
- **Propose updates, do not apply them.** Rebase, pull, regeneration of derived
  data, and refetching cached reports mutate local state. Present findings and
  a concrete proposal, then wait for the user's go-ahead. Never rebase or pull
  over a dirty working tree; the `sync-fork` skill stops on conflicts for the
  same reason.
- **Report unknown rather than guess.** If a source cannot be checked, say so
  instead of assuming freshness.

## What Can Go Stale

- **Git checkouts** (`kubevirt`, `project-infra`, `kubevirtci`, …). Checkouts
  drift behind their upstream remote. For `kubevirt.io/` checkouts `origin` is
  upstream; fetch it for detection, then compare:
  1. `git fetch origin`
  2. `git rev-list --left-right --count HEAD...origin/main` — local and remote
     divergence counts
  3. `git status --porcelain` — a dirty tree changes the update proposal
- **Automation-updated tracked data files**, primarily the ci-health analysis
  input `output/kubevirt/kubevirt/results.json`, which upstream automation
  updates regularly. The repo fetch covers it; date the upstream file with
  `git log -1 --format=%cs origin/main -- <path>` and compare against the local
  copy's last change (`git log -1 --format=%cs -- <path>`).
- **Generated analysis data** (`<output-dir>/errors-*/`, `output/tmp/`): stale
  by construction whenever the input file is newer. After updating the input,
  regenerate; cached build logs keyed by build ID remain reusable. Do not
  delete shared caches such as `output/tmp/`.
- **Locally cached remote reports** (saved flakefinder or testgrid dumps):
  compare the file's mtime against the task's analysis window and refetch when
  the window has moved past the cache date.
- **Leftover worktrees and session data**: list with `git worktree list` and
  propose cleanup or recreation when stale.

## Fetch Policy

Fetch only the repositories the investigation will actually read — typically
the analysis input repo (ci-health for CI failure data) plus each repository
named in the task. Report everything else as *unknown freshness* rather than
fetching it. If a fetch fails or is slow, report *unknown* and offer to proceed
on the local snapshot; do not block the investigation on network access.

## Report and Proposal Format

Before starting, show a compact freshness summary and a proposal:

```text
Data freshness (2026-12-15):
- ci-health: 103 commits behind origin/main
- results.json: local 2026-12-09, upstream 2026-12-15 — STALE
- kubevirt: up to date

Proposed updates before starting:
1. sync-fork on ci-health
2. regenerate the analysis YAML in a fresh session (ci-failures generate yaml)

Update first, or investigate on the 2026-12-09 snapshot?
```

Include for each relevant source: its data date or behind-count, a STALE
verdict where applicable, the concrete proposed update commands, and the
question. Restrict the summary to sources the task will read.

## Skip Conditions

Skip the fetch and the STALE verdict — but still state which snapshot is used —
when:

- **The task pins its data.** A specific build or PR URL, revision, or date is
  historical by definition. Fetch repositories only if current code is needed
  to interpret the pinned data.
- **The fetch cannot run** (offline, auth failure): report *unknown freshness*
  and ask whether to proceed on the local snapshot.
- **The user declines the update**: record the snapshot date or revision in the
  final report so conclusions stay traceable. Do not re-ask within the same
  task.

## After an Approved Update

- Update repositories with the `sync-fork` skill, which stops and reports on
  conflicts instead of force-resolving.
- Re-run the skill's data generation (for example `ci-failures generate yaml`)
  against the updated input, in a fresh session for isolation. Parse the
  command's `generated_files` output rather than globbing; older generated
  files may remain.
- Record the input revision or date in the analysis report; the CI-health
  skills already require this for coverage clarity.
