# PR Review Guidelines

## General

When approving PRs, keep comments sparse and concise. Thank the author with an emoji medal. Focus on brief
acknowledgment and essential notes only.

Hold reviewed code to the [code quality principles](code-quality-principles.md): correct, understandable,
economical — in that priority order.

## External Contributor PRs

When the PR author is not a kubevirt org member, also follow
[External Contributor PR Review](external-pr-review.md): review the full diff
before triggering CI, verify every author claim against the code, and rule out
the attack vectors associated with untrusted and AI-generated contributions.

## Prepare PR Orientation

Before detailed review, prepare the briefing and full linked walkthrough required
by the [PR Navigation Guide](pr-navigation-guide.md), unless the user explicitly
skips orientation. Include unchanged context and supporting connections without
waiting for follow-up questions. Orientation does not complete correctness review
or authorize posting a review.

## Submit Reviews as Draft

Always submit PR reviews as drafts first. This lets you revisit and refine comments before the author is notified. Only
publish the review once all files have been reviewed and comments are finalized.

Include the AI-assistance footer only in the review's main description/summary, not in individual
inline comments, suggestion blocks, or thread replies. This also applies to draft reviews.

## Make Feedback Actionable

Always provide actionable code review feedback. Every review comment must include a concrete suggestion
for the change, not just identify a problem or ask the author to find a solution. Explain why the change
is needed and propose replacement code, wording, or specific implementation steps.

For inline comments, use a GitHub `suggestion` block whenever the change can be expressed as a direct
replacement. Anchor the suggestion to the correct lines and preserve valid syntax and indentation.
For changes spanning multiple locations or requiring a design decision, include a concrete proposed
approach and any assumptions instead of an unsafe or speculative patch. Apply this rule to both errors
and non-blocking nits, including comments in draft reviews.

## Distinguish Nits from Errors

Every review comment must clearly signal its severity:

- **Nit:** — style, naming, or minor improvement suggestions that should not block merging. Prefix with `nit:` or
  `nitpick:`.
- **Error / Bug:** — correctness issues, logic errors, security concerns, or contract violations that must be addressed
  before merging. State the problem and why it matters.

When a review contains only nits, approve the PR rather than requesting changes.

## Review Against the Approved Design

For work using the [Design-First Development Workflow](design-first-workflow.md):

- Compare the implementation with the approved behavioral contracts and acceptance
  criteria. Flag unapproved material deviations; do not retroactively assume approval.
- Verify that tests exercise the agreed behavior, including relevant errors and
  edge cases, and inspect actual validation results rather than relying on a summary.
- Evaluate new or modified tests against the
  [test-writing quality checklist](test-writing-guidelines.md).
- Retain targeted code review for high-risk logic, especially concurrency,
  security, persistence, reconciliation, and failure recovery. An approved design
  or diagram is not evidence that its implementation is correct.
- If the approved design is unavailable, state that limitation and review against
  the documented requirements; do not invent an approval history.

## Go Code Review Standards

When reviewing Go code, hold it to idiomatic Go standards:

- **Naming** — follow Go conventions: `MixedCaps`/`mixedCaps` (no underscores), short receiver names, acronyms fully
  capitalized (`HTTPClient`, not `HttpClient`). Package names are lowercase single words, not `snake_case` or
  `camelCase`.
- **Error handling** — errors must be checked, not discarded. Prefer `fmt.Errorf("context: %w", err)` for wrapping. No
  `panic` in library code.
- **Interfaces** — accept interfaces, return concrete types. Keep interfaces small (1-3 methods). Define interfaces at
  the consumer, not the implementor.
- **Package design** — no circular dependencies, no `package utils` or `package common` grab-bags. Exported symbols
  should have doc comments.
- **Simplicity** — prefer standard library over external dependencies. Flag unnecessary abstractions, premature
  generics, or over-engineered patterns (see the [economy checklist](code-quality-principles.md#economy-checklist)).

### Go vendor/ and go.mod/go.sum changes

#### go.mod / go.sum

- Verify new dependencies are intentional and justified — not pulled in accidentally via a transitive upgrade
- Check for unexpected major version bumps that could introduce breaking changes
- Watch for replace directives — they can mask upstream issues or pin to forks indefinitely
- Ensure the Go version directive (go 1.XX) matches what CI and the team actually use
- Flag removals of dependencies that are still imported in the codebase

#### vendor/

- vendor/ diffs should be machine-generated only — never hand-edited. The golden rule: go mod tidy && go mod vendor
  should reproduce the exact diff
- Review should focus on go.mod changes; the vendor/ tree is a consequence, not the source of truth
- Flag any non-generated file appearing in vendor/ (test files, docs, binaries)
- Watch for vendor/modules.txt being out of sync with go.mod

#### General

- Dependency updates should ideally be in their own commit/PR, separate from functional changes, so the actual code
  diff is reviewable 
- Security: check if any added/upgraded dependency has known CVEs
- License: new dependencies should have compatible licenses
- Size: flag large new dependencies for a simple task — prefer stdlib where possible
  
For the .coderabbit.yaml context, the repo already has "!vendor/**" in path_filters which excludes
vendor from review entirely. If you wanted CodeRabbit to enforce rules on go.mod/go.sum, you could
add a path entry for "**/go.mod" with instructions like "verify replace directives are justified,
flag unexpected major version bumps, ensure no unnecessary new dependencies."

## Bash Script Review Standards

When reviewing shell scripts, hold them to shellcheck and bash best practices:

- **shellcheck** — all scripts should pass `shellcheck`. Cite the specific rule (e.g. SC2086) when flagging violations.
- **Strict mode** — scripts should set `set -euo pipefail` near the top. Flag missing error handling.
- **Quoting** — all variable expansions must be double-quoted (`"$var"`, `"${array[@]}"`) unless word splitting is
  intentionally required.
- **Command substitution** — use `$(cmd)` not backticks. Quote the result: `local out="$(cmd)"`.
- **Conditionals** — use `[[ ]]` over `[ ]` for tests. Use `(( ))` for arithmetic.
- **Portability** — if the shebang is `#!/bin/sh`, the script must not use bash-isms. If bash features are needed, use
  `#!/usr/bin/env bash` or `#!/bin/bash`.
- **Naming** — local variables in `snake_case`, environment/exported variables in `UPPER_CASE`. Use `local` for
  function-scoped variables.
- **Temporary files** — use `mktemp` and clean up with a `trap` on `EXIT`. No hardcoded `/tmp/foo` paths.
- **Subshells and pipes** — avoid unnecessary subshells. Prefer `while read` with process substitution over piping into
  a loop (variables set inside a piped loop are lost).
