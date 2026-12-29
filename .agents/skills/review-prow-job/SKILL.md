---
name: review-prow-job
description: >
    Review Prow job definitions (presubmits, postsubmits, periodics) in
    kubevirt/project-infra. Produces a review per the criteria maintained
    in the repository; this skill owns only the review procedure. Use
    when asked to review a project-infra PR that changes Prow jobs, or
    to check a specific Prow job YAML.
argument-hint: [PR url, PR number, or job yaml path]
allowed-tools: Read, Glob, Grep, Bash(git *), Bash(gh *), Bash(ls *), Bash(cd *), Bash(yamllint *), Bash(podman *), Bash(go *), Bash(make *), Bash(./hack/checkconfig.sh *), Bash(hack/checkconfig.sh *)
---

## Overview

Produces a review of Prow job definitions in `kubevirt/project-infra` — a
read-only skill. The review verdict is the deliverable: never edit job
files while reviewing, and post the review to GitHub only after explicit
approval.

It does not fix jobs, bump images, or create lanes for a new k8s version
(that is `copy-lanes`).

## Criteria — read them from the repository

The review criteria live in the repository, not here:
`.agents/skills/review-prow-job/SKILL.md` in the kubevirt/project-infra
checkout (landed via PR #5801). That file doubles as CodeRabbit review
criteria (Agent Skills auto-discovery), so it is the single source of
truth — fix criteria there, never here, and apply them from the
checkout's current copy rather than from memory.

## Inputs

- **project-infra PR** (URL or number): first list the changed files, then
  read the diff and review only the changed job blocks — job files are
  thousands of lines long, but the diff contains only the hunks:
  ```bash
  gh pr view <number> --json files --jq '.files[].path'
  gh pr diff <number>
  ```
  When the PR mixes in unrelated changes, scope the diff with pathspecs by
  fetching the PR head (`gh pr diff` has no path filter, only `--exclude`);
  determine the remote pointing at `kubevirt/project-infra` via
  `git remote -v` — do not assume a name. Fetch `main` first so the
  merge-base is current, the PR head last so `FETCH_HEAD` is the PR:
  ```bash
  git fetch <upstream-remote> main
  git fetch <upstream-remote> pull/<number>/head
  git diff $(git merge-base <upstream-remote>/main FETCH_HEAD) FETCH_HEAD -- \
    github/ci/prow-deploy/files/jobs \
    github/ci/prow-deploy/kustom/base/configs/current \
    github/ci/testgrid
  ```
- **Job YAML path(s)** under `github/ci/prow-deploy/files/jobs/`, or a job
  name located with Grep.
- The repo must be checked out — the session directory, or
  `$HOME/Projects/github.com/kubevirt.io/project-infra`. Paths below are
  relative to that checkout root.

## Review procedure

1. Establish what changed: job names, job types (presubmit / postsubmit /
   periodic), affected repos, and whether the change alters required-status
   behavior (`always_run`, `run_if_changed`, `skip_if_only_changed`,
   `optional`, `run_before_merge`, renames, removals).
2. Read the criteria from the repo copy and apply them to every changed
   job. For renames and migrations, follow
   `docs/lane-migration-process.md` in the checkout.
3. Run validation.
4. For jobs becoming required: check lane health evidence first.
5. Compose the review per the inherited review guidelines
   ([pr-review-guidelines.md](../../references/pr-review-guidelines.md));
   KubeVirt voice extensions apply: approval ends with `/lgtm` and
   `/approve` on their own lines; blocking uses `/hold` plus what you don't
   see, links, the named person and a concrete question.

## Validation

Run from the repo root; all must pass before an approving review:

- `./hack/checkconfig.sh` — runs Prow `checkconfig --strict
  --include-default-warnings --warnings unknown-fields-all`; needs podman
  and `GOOGLE_APPLICATION_CREDENTIALS` pointing at a service account file.
- `yamllint <changed .yaml files>`.
- For periodic changes: `go run ./cmd/periodic-jobs spread --dry-run
  --verbose` (defaults to the kubevirt periodics; use `--input` and
  `--pattern` for other files) and `go run ./cmd/periodic-jobs gantt` to
  check the load distribution. Both understand simple daily crons only:
  `interval`, `minimum_interval` and richer expressions are omitted or
  misrepresented — review those schedules manually.

If validation cannot run locally, say so in the review and make passing it
an explicit condition of approval.

On PRs from untrusted authors no presubmit runs at all — CI results prove
nothing. Pin the exact head SHA, validate that tree locally (a throwaway
worktree at the PR head works), never execute PR-provided scripts or mount
credentials for the check, and compare lint output against the base: only
newly-introduced findings count.

## Review output

- Follow the global persona and KubeVirt voice extensions; exactly one
  concrete ask when requesting changes.
- Every claim about job health carries a link (job history, testgrid,
  flakefinder) — no link, no claim.
- A config that fails validation blocks the merge: lead with that, list the
  merge conditions with their evidence, and use a Request-changes review
  (or `/hold`) — do not close with a positive sign-off while validation
  fails.
- Approval on a kubevirt org PR ends with `/lgtm` and `/approve` on their
  own lines; blocking uses `/hold` plus the missing evidence, links, the
  named person and a concrete question.
- Present the review in chat first; post it to GitHub only after explicit
  approval.

## Suggested follow-up skills

- `analyze-build` — root-cause failing builds of a changed job
- `lane-failure-rate`, `test-failure-rate` — health evidence before
  promoting a lane to required
- `copy-lanes` — when the review concludes lanes for a new k8s version are
  needed

## References

- Criteria (canonical): `.agents/skills/review-prow-job/SKILL.md` in the
  kubevirt/project-infra checkout
- `github/ci/prow-deploy/files/jobs/README.md` — job file layout
- `docs/lane-migration-process.md` — statusreconciler and migratestatus
  procedure
- `docs/prow-clusters.md` — cluster inventory
- `docs/how-to-onboard-a-repository.md` — job types and plugin requirements
- Prow job docs: https://docs.prow.k8s.io/docs/jobs/
