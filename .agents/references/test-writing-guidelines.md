# Test Writing Guidelines

## Scope and Acceptance

This is the canonical local quality checklist for agent-written or modified
tests. It supplements repository conventions and the
[design-first test checkpoint](design-first-workflow.md#phase-2-tests--stop-for-approval);
it is not a claim of upstream project policy. Tests are code: where an item
here is silent, apply the [code quality principles](code-quality-principles.md).

Before presenting tests for approval, evaluate every applicable item below.
Treat an unmet item as a reason to revise the tests or explicitly discuss an
exception, not as something offset by a higher coverage percentage. Reviewers
should be able to understand the scenario, action, and expected outcome without
mentally executing the test harness.

## Readability Checklist

- [ ] **Behavioral names.** The complete test name states the relevant condition
  and observable result. Avoid names such as "works", "uses the default", or
  "preserves safeguards" without explaining the behavior.
  **Check:** Does the test listing alone explain what is covered?

- [ ] **Explicit scenario inputs.** Decisive inputs are understandable at their
  use site. Avoid opaque positional booleans, empty strings with unexplained
  meaning, and long argument lists. Prefer named fields, meaningful constants,
  or separate tests.
  **Check:** Can significant values be understood without looking up a signature?

- [ ] **Distinct setup, action, and assertions.** Arrange, Act, and Assert are
  visually distinguishable. Keep the operation under test visible in the test
  body; do not require comments when the structure already communicates it.
  **Check:** Can a reviewer immediately locate the action and expected outcome?

- [ ] **Straight-line assertions.** Do not select different assertions using
  scenario flags such as `if expected`. Separate materially different outcomes
  or compare explicit expected data through a common assertion path.
  **Check:** Can the assertions be read straight through for every case?

- [ ] **Tables share behavior and structure.** Table cases use the same setup,
  action, and assertion shape, varying only clearly identified data. Split
  tables or use individual tests when they otherwise need scenario-specific
  control flow.
  **Check:** Does the table simplify understanding, rather than just save lines?

- [ ] **Helpers hide mechanics, not decisive facts.** Extract repetitive plumbing
  such as encoding, transport interception, and cleanup. Keep the conditions
  determining the expected result apparent in the test or its nearest setup.
  Defaults must be obvious there or from a specific helper name. Avoid a
  miniature testing framework where modest duplication is clearer.
  **Check:** Can the expected outcome be explained without opening helper bodies
  or tracing distant setup hooks?

- [ ] **Focused fixtures.** Use minimal valid fixtures. Make thresholds, branch
  choices, and other meaningful values explicit; avoid incidental realism and
  repeated long identifiers. Retain exact regression data when its shape is
  relevant to the bug.
  **Check:** Can every prominent fixture detail be connected to the behavior?

- [ ] **Diagnostic expectations.** Assert the meaningful observable outcome,
  including identities or content when a count alone would accept a wrong
  result. Prefer domain-relevant failure output over generic booleans or
  unnecessary interaction assertions.
  **Check:** Would the test name and failure output explain the violated contract
  without debugging the harness?

## Companion Validity Checks

Readable tests must also establish the behavior they name:

- **One decisive difference.** Derive a rejection case from an otherwise valid,
  eligible baseline and change the condition under test. Where an earlier
  filter could mask the intended check, explicitly establish the accepted
  baseline before exercising the rejection. A clearly separated baseline action
  is appropriate here; do not hide it in a generic action helper.
- **No misleading passes.** A rejection test that also passes because setup is
  invalid or an earlier filter rejects everything does not prove its named
  safeguard. During red/green work, distinguish such passes from verified
  protection. Do not claim a check was reached without evidence.
- **Independent setup.** Keep tests deterministic and isolated. Restore changed
  global state, control external dependencies, and make relevant time inputs
  explicit. Do not rely on execution order or live services unless the test is
  deliberately an integration test and its requirements are documented.
- **Real behavior.** Exercise production behavior rather than reproducing its
  decision logic in the test. Follow the repository's preferred framework.

## Review Evidence

At the test checkpoint, briefly report:

1. Which cases establish the agreed behavior and relevant exclusions.
2. What was changed to satisfy this checklist, including any exceptions.
3. Actual validation results, distinguishing expected regression failures,
   unrelated failures, and unverified safeguards.

Do not use line counts, test counts, assertion counts, or coverage percentages
as substitutes for this review.
