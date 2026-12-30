# AGENTS.md

Guidance for AI agents working in this directory tree. Detailed rules are in `.agents/references/` — consult them when performing the relevant action. Personal persona rules (advisor behavior, writing voice) live in the global `~/.config/opencode/AGENTS.md`. KubeVirt-specific git, PR, Jira and voice rules live in `kubevirt.io/AGENTS.md` — read that file before starting any work under `kubevirt.io/`.

## Context File Guidelines

- Agent-specific entry points such as `CLAUDE.md` may be symlinked to `AGENTS.md`; inspect them before editing and preserve existing symlinks.
- `AGENTS.md` is the shared local entry point for agents, not the canonical home for project knowledge. Keep repository entry points thin and link human-facing documentation.
- Subdirectory `AGENTS.md` files contain rules scoped to that directory.
- Local guidance files are generally not checked into version control; verify tracking and ignore status in each repository rather than assuming.
- When adding guidance: project knowledge → standard repository documentation; local agent workflow → local guidance at the appropriate directory level; personal preferences → Claude memory (`MEMORY.md`).

## Documentation-First Approach

Follow [.agents/references/documentation-guidelines.md](.agents/references/documentation-guidelines.md)
when changing documentation or agent guidance: keep project knowledge in
human-facing docs and agent entry points thin.

## Source File Headers

Follow [Source File Header Guidelines](.agents/references/file-header-guidelines.md)
before creating or changing source file headers. Repository-specific requirements
take precedence over the local fallback.

## Agentic Development Lifecycle

Follow the [ADLC reference](.agents/references/agentic-development-lifecycle.md)
when agents investigate, plan, edit, test, or publish software changes. It covers
scope, least privilege, traceability, validation, bounded autonomy, and recovery
without replacing the design/test and publication approval gates below.
Start with its [proportionality check](.agents/references/agentic-development-lifecycle.md#choose-proportionate-effort)
to bound effort; ask only about consequential unresolved trade-offs.
Before starting an investigation, run the [data-freshness check](.agents/references/data-freshness.md)
to surface stale local data and propose updates.

## Design-First Development

For non-trivial behavioral changes, follow
[.agents/references/design-first-workflow.md](.agents/references/design-first-workflow.md).

- Present evidence, behavioral contracts, and the proposed design before
  writing production code; stop for explicit approval.
- After design approval, write and validate tests; stop for approval before
  implementing the behavior.
- Approval applies only to the named phase and scope. Material design changes
  require renewed approval.
- Keep routine, behavior-preserving edits lightweight; explain the classification.
- Design and test approval never authorize committing, pushing, or updating a PR.

## Overview

Subdirectories are GitHub organization/user clones. See [.agents/references/directory-summaries.md](.agents/references/directory-summaries.md) for details.

The GitHub organization `kubevirt` maps to the local root `~/Projects/github.com/kubevirt.io/`, not `~/Projects/github.com/kubevirt/`.
For example, `kubevirt/kubevirtci` is checked out at `kubevirt.io/kubevirtci/` relative to this directory.

## Shared Skills

Shared skills owned by this context repository live in
`~/Projects/github.com/.agents/skills/`: `copy-lanes`, `go-dev`,
`pending-reviews`, `opencode-config-sync`, and `review-prow-job`.
Matching entries in `.claude/skills/` are compatibility
symlinks, not independent definitions.

Entries in `~/Projects/github.com/.claude/skills/` may also point to skills owned
by another repository. Resolve symlinks before searching for repository guidance
or editing a skill. Recursive searches may omit symlinked directories; inspect
the shared directories directly when needed.

The canonical CI-health definitions live in
`~/Projects/github.com/kubevirt.io/ci-health/.claude/skills/`:
`analyze-build`, `analyze-ci-failures`, `analyze-pr-builds`,
`change-relevance`, `flake-overview`, `lane-failure-rate`,
`test-failure-rate`, and `trigger-pr-jobs`.
The shared entries are discovery aliases, not independent definitions;
`change-relevance` currently exists only in the canonical directory.

Keep one canonical definition per skill and retain existing shared symlinks.
Edit skills in their owning repository using its applicable guidance and
worktree workflow, rather than creating copies in discovery directories.

When configuring explicit skill sources, use `.agents/skills/` for this
repository's skills and the canonical CI-health directory for CI-health skills.
Do not register both compatibility aliases and their targets as separate sources.
Verify discovery in a fresh process after changing paths: each expected name
should appear once and resolve to its canonical definition. For Kilo, inspect the
active `skills.paths` configuration and verify with `kilo debug skill`.

## Model Advice

Before substantial work, consult
[Model Advice](.agents/references/model-advice.md).
If another model is better suited, briefly recommend its exact model ID and
explain why. Do not switch automatically or block progress. Avoid repeating
advice unless the task or its complexity changes. Do not claim to know the active
model unless it is available in context.

## Bash Command Rules

- **No shell pipelines or chaining** — every shell tool call must be a single simple command. Do not use shell pipelines, command chaining, command substitution, or subshells. Operators inside quoted non-shell expressions (such as jq filters) are allowed. Prefer built-in filtering and pagination flags. See [.agents/references/feedback-rules.md](.agents/references/feedback-rules.md#no-compound-or-piped-commands) for examples.

## Git Guardrails

- **Never commit to kubevirt-ai-context-files — except TODO.md** — agents
  stage changes only (`git add`, plus `git update-index --add --cacheinfo`
  to bootstrap TODO.md inside embedded repos); never `git commit`, never
  `git push`. The owner reviews the index and commits personally whenever
  needed. Sole exception: every change to a TODO.md tracked by this
  repository MUST be committed and pushed to `origin main` immediately by the
  agent making it — conventional `TODO`-scope commit, signoff, `Assisted-by`
  trailer, committing only the TODO.md paths so other staged work stays
  staged; see the `todo` skill. This applies to this repository only — the
  nested kubevirt.io repos keep the workflow below.
- **Never commit to the default branch** — always create a feature branch with `--no-track` from the remote ref
- **Always use a git worktree** for code changes outside the source checkout, under `/tmp` - see [worktree setup](.agents/references/git-workflow-details.md#worktrees)
- **Push to `fork` remote only** — never `origin`
- **Conventional Commits required** — see [.agents/references/conventional-commits.md](.agents/references/conventional-commits.md)
- **Assisted-by trailer** — AI-assisted commits must include exactly one `Assisted-by:` trailer containing the agent name, model version, and attribution email, separate from any required DCO sign-off; see [trailer policy](.agents/references/conventional-commits.md#ai-agent-trailer)
- **No GitHub issue/PR references in commits** — put GitHub issue and pull-request references in PR descriptions, not commit messages; references to other trackers follow repository-specific rules. See [commit policy](.agents/references/conventional-commits.md#no-github-issuepr-references-in-commit-messages)
- **Validate before publishing changes** — run applicable checks, report results, and obtain explicit approval before committing, pushing, or updating a PR; see [approval policy](.agents/references/git-workflow-details.md#validation-before-committing)
- **Run golangci-lint when config exists** — if `.golangci.yml` or `.golangci.yaml` is present in the repo root, run `golangci-lint run ./...` before committing (or the Makefile `lint`/`go-lint` target if available)
- **Run goimports after touching imports** — whenever a Go file's imports are added, removed, or reordered, run `goimports` (or `golang.org/x/tools/imports.Process`) on the file so import groups are sorted and grouped per Go conventions
- **Run yamllint on changed YAML files** — whenever a `.yaml` or `.yml` file is added or modified, run `yamllint <file>` to check formatting before committing
- **Use yq for YAML distillation and manipulation** — when you need to extract, filter, transform, or merge YAML content, use `yq` (mikefarah/yq) instead of writing ad-hoc scripts or manual edits. Common uses: extracting fields (`yq '.metadata.name' file.yaml`), updating values in place (`yq -i '.spec.replicas = 3' file.yaml`), merging files, and converting between YAML/JSON
- **Test coverage required** — every added/modified function must have tests calling it directly
- **Go testing framework** — Before writing tests, check the repository’s guidance and existing tests for its preferred testing framework. Follow those conventions. If unclear and existing imports reference Ginkgo/Gomega, use Ginkgo/Gomega with dot imports.
- **Ginkgo dot imports** — when writing Ginkgo/Gomega tests, use dot imports (`. "github.com/onsi/ginkgo"`, `. "github.com/onsi/gomega"`, `. "github.com/onsi/ginkgo/extensions/table"`) so that `Describe`, `It`, `Expect`, `DescribeTable`, `Entry`, etc. are used without a package qualifier

See [.agents/references/git-workflow-details.md](.agents/references/git-workflow-details.md) for full details.

## Code Quality

Follow [.agents/references/code-quality-principles.md](.agents/references/code-quality-principles.md)
for code written or reviewed in pull requests. Priority order: **correct > understandable > economical** —
behavior proven by tests, code a non-author can follow, and the smallest change that satisfies the
requirement, nothing more.

When writing or modifying tests, apply the
[Test Writing Guidelines](.agents/references/test-writing-guidelines.md): readability
checklist, misleading-pass checks, and the review evidence expected at the
design-first test checkpoint.

## Pull Requests

- **Always create PRs as drafts** (`gh pr create --draft`)
- **Use the repo's PR template** — check for `.github/PULL_REQUEST_TEMPLATE.md` or `.github/PULL_REQUEST_TEMPLATE/` and use as the base for the PR description
- **Keep PR descriptions concise** — no content duplication, link to docs instead
- **Keep PR review comments sparse** — brief acknowledgment, emoji medal
- **Address review feedback** — reply to each comment with what was fixed, then resolve the thread
- **Prefer Prow commands over `gh`** — when a change is doable via a Prow command, comment it instead of using `gh`; e.g. `/cc`/`/uncc` to add or remove reviewers. See [Prow knowledge](.agents/references/prow-knowledge.md#prefer-prow-commands-over-gh)

See [.agents/references/pr-guidelines.md](.agents/references/pr-guidelines.md) for full details.

## PR Understanding and Navigation

When asked to understand, navigate, walk through, or review a pull request, follow
the [PR Navigation Guide](.agents/references/pr-navigation-guide.md) unless the user
explicitly skips orientation. Proactively prepare the linked code map and full
walkthrough, including unchanged context; do not require the user to drive the
investigation through follow-up questions.

## GitHub guidelines

- **Attribute AI assistance on the main generated artifact only** - add the footer
  `🤖 Assisted by {ai-agent-name} using model {selected-model-name}` to a generated PR description,
  issue description, or review's main description/summary (including draft reviews). Do not repeat it
  in associated inline review comments, suggestions, thread replies, or follow-up comments. A standalone
  generated comment that is not part of a larger generated artifact carries its own footer. Commit
  `Assisted-by:` trailer requirements remain unchanged.

## Markdown Formatting

Follow [.agents/references/markdown-guidelines.md](.agents/references/markdown-guidelines.md) when creating or editing Markdown. Keep raw source human-readable, especially padded and aligned tables; use repository formatting tools when available and avoid unrelated formatting changes.

## Research Sources

- **Ginkgo**: when researching Ginkgo capabilities, use the local clone at `onsi/ginkgo` or the official docs at https://onsi.github.io/ginkgo/

## Reference Files

- [.agents/references/agentic-development-lifecycle.md](.agents/references/agentic-development-lifecycle.md) — agent scope, least privilege, traceability, validation, autonomy, and recovery
- [.agents/references/data-freshness.md](.agents/references/data-freshness.md) — pre-investigation staleness detection, freshness report, and update proposals
- [.agents/references/design-first-workflow.md](.agents/references/design-first-workflow.md) — risk-based design and test gates, contracts, and approval scope
- [.agents/references/documentation-guidelines.md](.agents/references/documentation-guidelines.md) — documentation-first approach, thin entry points, extraction, and reachability checks
- [.agents/references/file-header-guidelines.md](.agents/references/file-header-guidelines.md) — header policy discovery, yearless KubeVirt fallback, complete Apache 2.0 notice, and preservation checks
- [.agents/references/conventional-commits.md](.agents/references/conventional-commits.md) — commit format, types, breaking changes, examples
- [.agents/references/pr-guidelines.md](.agents/references/pr-guidelines.md) — PR descriptions, Jira sync, CodeRabbit reviews
- [.agents/references/jira-guidelines.md](.agents/references/jira-guidelines.md) — issue creation defaults, change previews, user confirmation, and preservation of existing values
- [.agents/references/pr-review-guidelines.md](.agents/references/pr-review-guidelines.md) — PR review process, nit vs error classification, Go review standards
- [.agents/references/code-quality-principles.md](.agents/references/code-quality-principles.md) — code quality bar for PRs: correct > understandable > economical, minimal change
- [.agents/references/test-writing-guidelines.md](.agents/references/test-writing-guidelines.md) — test readability checklist, misleading-pass checks, and review evidence at the test checkpoint
- [.agents/references/external-pr-review.md](.agents/references/external-pr-review.md) — external contributor PRs: prow trust boundaries, threat model, AI-generated-contribution verification, escalation
- [.agents/references/pr-navigation-guide.md](.agents/references/pr-navigation-guide.md) — proactive PR orientation, linked code routes, prepared walkthroughs, and evidence gaps
- [.agents/references/git-workflow-details.md](.agents/references/git-workflow-details.md) — branching, remotes, validation, worktrees, test coverage
- [.agents/references/directory-summaries.md](.agents/references/directory-summaries.md) — subdirectory/org descriptions
- [.agents/references/feedback-rules.md](.agents/references/feedback-rules.md) — behavioral rules from user corrections
- [.agents/references/prow-knowledge.md](.agents/references/prow-knowledge.md) — Prow approve plugin, CI triggering, job states
- [.agents/references/ci-security-reviews.md](.agents/references/ci-security-reviews.md) — CI secret-retrieval security review pointers, re-verification recipes, and sensitivity rules
- [.agents/references/review-handling.md](.agents/references/review-handling.md) — addressing PR review comments: reply, resolve, common fix patterns
- [.agents/references/golangci-lint-failures.md](.agents/references/golangci-lint-failures.md) — fixing lint errors properly: global config, error semantics, anti-patterns
- [.agents/references/kubevirt-development-workflow.md](.agents/references/kubevirt-development-workflow.md) — kubevirt/kubevirt test execution, e2e workflow, pre-PR validation, and local environment gotchas
- [.agents/references/markdown-guidelines.md](.agents/references/markdown-guidelines.md) - readable Markdown source, table alignment, formatter selection, and validation
