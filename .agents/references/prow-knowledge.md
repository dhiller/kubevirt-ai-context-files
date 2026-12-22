# Prow Knowledge

## Prefer Prow Commands over `gh`

Whenever a change on a PR or issue is doable via a Prow command, do it via that
Prow command, posted as a comment on the PR or issue — do not use `gh` or the
GitHub API. Prow commands run through the project's plugins, keep the action
visible as an audit trail, and stay consistent with the bot automation.

- **Add reviewers:** comment `/cc @user1 @user2`, not `gh pr edit --add-reviewer`
- **Remove reviewers:** comment `/uncc @user1`, not `gh pr edit --remove-reviewer`

Without arguments, `/cc` adds the commenter as a reviewer and `/uncc` removes
them. As with all Prow commands, edits are ignored: post a new comment with the
command alone on its line.

## Approve Plugin and OWNERS File Filters

The Prow approve plugin supports regex filters in OWNERS files. Fixed in [PR #29970](https://github.com/kubernetes/test-infra/pull/29970) (merged and deployed as `v20240517-ea10bd814`), resolving [issue #7690](https://github.com/kubernetes/test-infra/issues/7690).

The fix patched several methods without a massive refactoring:
- `Approvers.UnapprovedFiles`
- `Owners.GetSuggestedApprovers`
- `RepoOwners.entriesForFile` (fixed `NoParentOwners` to only stop parent traversal when at least one approver was found via filter match)

Example of working filtered OWNERS file:
```yaml
filters:
  "\\.yaml$":
    approvers:
      - alice
  "\\.go$":
    approvers:
      - bob
```

## Triggering CI Lanes on PRs

- **`/test {test-lane-name}`** — trigger a specific lane (e.g. `/test pull-kubevirt-e2e-k8s-1.35-sig-compute`)
- **`/retest`** (no args) — retrigger all failed required jobs
- Do NOT use `/retest {lane-name}` — that is not a valid Prow command
- Only retrigger **required** lanes that failed — optional lanes don't block merge

## Issue and PR Lifecycle Labels (stale, rotten, frozen)

KubeVirt's staleness automation has two parts:

1. Hourly `commenter` ProwJobs for the whole `kubevirt` org (public issues and
   PRs only), defined in
   `kubevirt.io/project-infra/github/ci/prow-deploy/files/jobs/kubevirt/project-infra/project-infra-periodics.yaml`.
   Each bot comment ends with the real slash command that triggers the step.
2. Prow's `lifecycle` plugin
   ([`pkg/plugins/lifecycle/lifecycle.go`](https://github.com/kubernetes-sigs/prow/blob/main/pkg/plugins/lifecycle/lifecycle.go)),
   enabled for the entire org in
   `kubevirt.io/project-infra/github/ci/prow-deploy/kustom/base/configs/current/plugins/plugins.yaml`.
   It parses those bot commands and all manual lifecycle commands.

### Automatic transitions (applied by kubevirt-bot)

| Object | Transition      | Inactivity | Bot command          |
| ------ | --------------- | ---------- | -------------------- |
| issue  | fresh → stale   | 90 days    | `/lifecycle stale`   |
| issue  | stale → rotten  | +30 days   | `/lifecycle rotten`  |
| issue  | rotten → closed | +30 days   | `/close`             |
| PR     | fresh → stale   | 45 days    | `/lifecycle stale`   |
| PR     | stale → rotten  | +14 days   | `/lifecycle rotten`  |
| PR     | rotten → closed | +7 days    | `/close`             |

- The automation skips anything labeled `lifecycle/frozen` — the only
  exemption. `lifecycle/active` does not protect an item: adding a state label
  replaces any other lifecycle label already present (they are mutually
  exclusive). `/lifecycle frozen` is rejected on PRs, so PRs have no exemption
  label.
- "Inactivity" is the GitHub update time: any comment or label change resets
  the countdown — including the bot's own marking comment. A reply therefore
  delays the next transition but never removes a label.
- Each hourly run processes at most 10 items (`--ceiling=10`), so transitions
  can lag on backlogs.

### Manual commands

Post commands as a **new** comment (edits are ignored); each command must be
the only text on its line (matching is case-insensitive). Anyone can add and
remove lifecycle labels; `/close` and `/reopen` are restricted to the author
and repository collaborators.

| Command                        | Effect                                      |
| ------------------------------ | ------------------------------------------- |
| `/remove-lifecycle stale`      | clears `lifecycle/stale` (bot's suggestion) |
| `/remove-lifecycle rotten`     | clears `lifecycle/rotten`                   |
| `/lifecycle frozen`            | exempts an issue from the automation        |
| `/lifecycle active`            | marks the item as actively worked on        |
| `/lifecycle stale`             | adds the stale label manually               |
| `/lifecycle rotten`            | adds the rotten label manually              |
| `/close`, `/close not-planned` | closes (author and collaborators)           |
| `/reopen`                      | reopens (author and collaborators)          |

Removal resets the inactivity clock but gives no lasting protection: the item
goes stale again after another full idle period (90 days for issues, 45 for
PRs) unless activity continues or the issue is frozen.

Evidence: [community#454](https://github.com/kubevirt/community/issues/454)
kept `lifecycle/stale` for four days after a member commented on it (comments
do not clear labels), and the label disappeared within moments after a
`/remove-lifecycle stale`
[comment](https://github.com/kubevirt/community/issues/454#issuecomment-7621555232).

## ProwJob Status States (from prow source `prowjobs/v1/types.go`)

- **scheduling**: Job created, waiting to be scheduled.
- **triggered**: Job scheduled but not yet running.
- **pending**: Job is currently running, waiting to finish.
- **success**: Completed without error (exit 0).
- **failure**: Completed with errors (exit non-zero).
- **aborted**: Prow killed the job early (e.g. new commit pushed).
- **error**: Job could not schedule (e.g. bad config).

## Prow Metrics

Prow exports 75+ Prometheus metrics. Key metrics are in `kubernetes-sigs/prow/pkg/kube/metrics.go` and component-specific files.

### Core ProwJob Metrics

**`prowjobs`** (Gauge) — Labels: `job_namespace`, `job_name`, `type`, `state`, `org`, `repo`, `base_ref`, `cluster`, `retest`. Number of prowjobs in the system.

**`prowjob_state_transitions`** (Counter) — Same labels. Number of prowjobs transitioning to each state.

**`prow_job_runtime_seconds`** (Histogram, in `pkg/metrics/prowjobs/collector.go`) — Labels: `job_namespace`, `job_name`, `type`, `last_state`, `state`, `org`, `repo`, `base_ref`. Time between ProwJob state transitions.

### Other Component Metrics

- **Tide** (`pkg/tide/tide.go`): `pooledprs`, `updatetime`, `merges`, `tidepoolerrors`, `syncdur`, `retests`, `poolmissingprs`, `poolpendingprs`, `poolsuccessfulprs`
- **Crier** (`pkg/crier/metrics.go`): `crier_report_latency`, `crier_reporting_results`
- **GitHub** (`pkg/github/ghmetrics/ghmetrics.go`): `github_token_reset`, `github_token_usage`, `github_request_duration`, `github_request_wait_duration_seconds`, `ghcache_responses`
- **Sinker** (`cmd/sinker/main.go`): `sinker_pods_existing`, `sinker_loop_duration_seconds`, `sinker_pods_removed`, `sinker_prow_jobs_existing`, `sinker_prow_jobs_cleaned`
- **Webhook** (`pkg/githubeventserver/metrics.go`): `prow_webhook_counter`, `prow_webhook_response_codes`, `prow_plugin_handle_duration_seconds`, `prow_plugin_handle_errors`
- **InRepoConfig Cache** (`pkg/config/cache.go`): `inRepoConfigCache_lookups`, `inRepoConfigCache_hits`, `inRepoConfigCache_misses`, `inRepoConfigCache_GetProwYAML_duration`

### Useful PromQL Queries

```promql
sum by (org, repo, type) (prowjobs{state="pending"})      # pending jobs by org/repo/type
sum by (state) (prowjobs)                                   # all jobs by state
rate(prowjob_state_transitions{state="success"}[5m])        # job completion rate
rate(prowjob_state_transitions{state="failure"}[5m])        # failed job rate
rate(prowjob_state_transitions[5m])                         # total job throughput
```
