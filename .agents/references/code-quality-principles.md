# Code Quality Principles

## Scope and Acceptance

This is the canonical local quality bar for code written or modified in pull
requests, in any language. It applies at every level: individual lines,
functions, files, and the change as a whole. It supplements repository
conventions; it is not a claim of upstream project policy. When a repository
or its maintainers set a stricter standard, the repository wins.

When authoring a change, evaluate every applicable item before presenting it.
When reviewing, hold the change to the same items. Treat an unmet item as a
reason to revise the code or explicitly discuss an exception, not as
something offset by strengths elsewhere.

## Priority Order

Conflicts between quality goals resolve top-down; a lower tier never wins
against a higher one:

1. **Correct** — the change does what it claims, handles failures, and is
   proven by tests. The only hard gate: a bug blocks the change regardless
   of how elegant the rest is.
2. **Understandable** — a reader who is not the author can follow the code
   quickly. Readability and simplicity are one axis, measured by the
   reader's experience, not the writer's.
3. **Economical** — nothing unnecessary: no speculative abstractions, no
   dead code, no scope beyond the requirement.

Brevity is subordinate: more lines are acceptable when they lower cognitive
load. A dense one-liner that takes a reviewer minutes to decode is a failure
of tier 2, not a success of tier 3.

## Correctness Checklist

- [ ] **Does what the change claims.** Behavior matches the PR description or
  approved design, not the author's unstated intentions. Verify the described
  contract, including error and edge behavior.
  **Check:** Would the PR description survive being tested as written?

- [ ] **Error paths handled.** Failures are returned, wrapped, or propagated —
  not swallowed, not assumed away. The happy path is not the only path.
  **Check:** Can every failure the code can encounter be traced to a handler?

- [ ] **Edge cases considered.** Empty, nil, zero, boundary, and concurrent
  inputs are addressed or explicitly out of scope. Check these by reading the
  code, not only by running it.
  **Check:** Which inputs would produce surprising behavior, and where are
  they handled?

- [ ] **Tests prove the behavior.** Tests must fail when the code breaks;
  tests do not test themselves. Follow the
  [test-writing quality checklist](test-writing-guidelines.md).
  **Check:** Would breaking the behavior under test turn the suite red?

## Understandability Checklist

- [ ] **Readable without the author present.** A reader familiar with the
  language but not the change can follow the code quickly. Reviewer
  confusion is a finding about the code, not a failing of the reviewer; it
  predicts every future reader.
  **Check:** Can the control flow be explained after one pass?

- [ ] **Names carry meaning.** Names are long enough to communicate what the
  item is or does, short enough to read. No single letters outside tiny
  scopes, no `data`, `temp`, or `result` without context.
  **Check:** Do the names alone narrow down what the code must do?

- [ ] **Comments explain why, never what.** Comments hold information the
  code cannot: reasoning, constraints, links to decisions. If the code needs
  a comment to say what it does, simplify the code; the comment is the last
  resort, not the fix.
  **Check:** Would removing a comment lose real information?

- [ ] **Consistency beats local taste.** Match the patterns, naming, and
  structure of the surrounding codebase. A locally better style that
  diverges from the codebase raises cognitive load for every future reader.
  **Check:** Does the change look like the code around it?

- [ ] **Structure carries the design.** One idea per function; shallow
  nesting; early returns; no hidden dependencies. A reader should not have
  to hold undocumented state in their head; obscurity is the root failure.
  **Check:** Could a reader predict what the next few lines do without
  studying them?

## Economy Checklist

- [ ] **No speculative generality.** No abstraction with one caller, no
  configuration knob nobody sets, no "for future flexibility". Solve the
  problem that exists; solve the future problem when it arrives and its
  actual shape is visible.
  **Check:** Does every abstraction in the diff have a second current or
  in-change use?

- [ ] **No dead code.** No unreachable branches, no commented-out code, no
  unused variables or parameters. Deletion is safe; version control
  remembers.
  **Check:** Is every line in the diff reachable and exercised?

- [ ] **DRY is balanced, not absolute.** Modest duplication is clearer than
  a wrong abstraction. Generalize around the third concrete use, not the
  first.
  **Check:** Would the proposed shared abstraction hold all current uses
  without special-case conditionals?

- [ ] **Minimal scope.** The change is the smallest that satisfies the
  requirement: no extra features, no speculative flexibility, no drive-by
  refactors, no reformatting of untouched code.
  **Check:** Does every hunk in the diff trace back to the stated
  requirement?

- [ ] **No bolted-on special cases.** Minimality applies to scope, not
  structure: a slightly larger diff that keeps the design obvious beats the
  smallest diff that tangles a new condition into an unrelated flow.
  **Check:** If the minimal diff required a special case, was a small
  generalization considered instead?

## Review Application

- **Approval bar** — approve when the change definitely improves the overall
  code health of the system, even if it is not perfect. There is no perfect
  code, only better code; do not block on polish that can ship as a nit.
- **Zero tolerance for incremental complexity** — complexity accumulates
  through many small degradations. Do not accept a change that worsens code
  health because the single harm looks small; small harms compound.
- **Facts over opinions** — technical facts and data overrule preferences.
  Style belongs to the repository's style tooling; on design questions argue
  from the principles above; where approaches are genuinely equivalent, the
  author's choice stands.
- **Diff discipline** — every hunk must trace to the requirement. Drive-by
  fixes, cleanups, and reformatting go to a separate PR; mixed changes are
  hard to review and hard to revert.
- **Severity** — classify findings per the
  [PR review guidelines](pr-review-guidelines.md): correctness violations
  block; taste and polish are nits.

## Sources

- Google eng-practices: [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
  and [What to Look For in a Code Review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- John Ousterhout, *A Philosophy of Software Design* — complexity symptoms:
  change amplification, cognitive load, unknown unknowns.
- Hunt & Thomas, *The Pragmatic Programmer* — DRY, KISS, YAGNI.
