---
name: OpenCode Config Sync
description: Weekly advisory check that compares the upstream OpenCode config baseline (Red Hat harness-configs) against the local global config, reports which upstream updates are already incorporated, proposes an adoption plan, and smoke-tests each configured or proposed model reference for actual usability. Use when asked to run the weekly opencode config sync/check, to review pending upstream config updates, or to verify configured models are reachable.
---

# Weekly upstream OpenCode config sync check

Compare the upstream baseline configuration against the local global OpenCode
configuration, report which upstream updates are already incorporated, which
are pending, and propose a plan to adopt the pending ones. Also smoke-test
each model reference involved in the comparison by asking it to respond with
"OK", so the report shows which models are actually usable through the
gateway, not just present in the catalog.

**Hard rule: never edit `~/.config/opencode/opencode.jsonc` as part of this
task.** The output is a report plus an adoption plan. Applying any change is
a separate, later action that requires explicit user confirmation.

Scope: the global config at `~/.config/opencode/opencode.jsonc` only. Do not
inspect or compare project-level `opencode.json(c)` files in repositories.

## Inputs

- Upstream baseline (JSONC):
  https://gitlab.cee.redhat.com/global-engineering/harness-configs/-/raw/main/configs/opencode/opencode.jsonc
- Local global config: `~/.config/opencode/opencode.jsonc`
- State directory: `~/.local/state/opencode-config-sync/`
  - `snapshots/upstream-current.jsonc` — most recent baseline snapshot
    (the scheduled wrapper fetches this just before running this skill)
  - `snapshots/upstream-previous.jsonc` — the prior baseline snapshot
  - `snapshots/fetched-at` — ISO timestamp of the last successful fetch
  - `reports/<date>.md` — dated reports written by this task

## Procedure

1. **Obtain the current upstream snapshot.**
   - If `~/.local/state/opencode-config-sync/snapshots/fetched-at` exists and
     is less than two hours old, the wrapper already fetched
     `snapshots/upstream-current.jsonc` for this run: use it as-is.
   - Otherwise fetch the upstream URL yourself (webfetch or `curl`). If the
     fetch fails or the content is empty or not recognizable OpenCode config
     JSONC, stop and report the failure; do not silently use stale data.
   - After a successful self-fetch, rotate the state with file tools:
     - if `upstream-current.jsonc` exists, copy its content to
       `upstream-previous.jsonc`,
     - write the fresh content to `upstream-current.jsonc`,
     - write the current ISO timestamp to `fetched-at`.

2. **Determine upstream changes since the last check.** Compare
   `upstream-current.jsonc` with `upstream-previous.jsonc`. Skip when no
   previous snapshot exists or both are identical; in that case mark the run
   as "baseline run" in the report.

3. **Read the local global config** at `~/.config/opencode/opencode.jsonc`.

4. **Classify** every top-level section and key present in the upstream
   baseline. Compare semantically: both files are JSONC, so comments and
   formatting differences do not count as differences.
   - **Incorporated**: present locally with equivalent semantics.
   - **Pending**: present upstream, absent locally. These are the updates
     worth adopting.
   - **Diverged**: present in both with different values. Judge whether the
     difference looks like a deliberate local choice (consider how the local
     value relates to other local entries) or an outdated local value that
     the upstream update supersedes.
   - **Local-only**: sections the upstream baseline lacks. These are local
     customizations to preserve. Never recommend their removal and never
     count them as pending updates.

5. **Check unfamiliar fields.** For any pending or diverged upstream field
   whose semantics you are unsure about, consult
   https://opencode.ai/docs/config before recommending adoption, and state
   in one sentence what the field does.

6. **Smoke-test model usability.** Catalog presence is not gateway access.
   Ask each model reference involved in this comparison to respond with
   "OK" and record whether it actually answers:
   - Collect the references: the local `model` default, every
     `agents.*.model` value in the local global config, and every model a
     pending or upstream-superseded diverged item would introduce. Test
     each unique reference once; when several config keys share one
     reference, record it as a single row naming them all.
   - For each reference run exactly one command:
     `opencode run --model <reference> --archived 'respond with "OK"'`
     (`--archived` keeps smoke-test sessions out of the session lists). The
     commands are independent and may run in parallel; bound each with a
     ~120 s timeout and count a hung request as a failure.
   - **Pass**: the command exits 0 and the model returns a reply; the reply
     proves gateway access and does not have to be the literal string
     "OK". **Fail**: non-zero exit, an error such as
     `Error: Model unavailable`, an auth or gateway failure, or a timeout.
     Record the reply snippet for passes and the verbatim trimmed error for
     failures.
   - Each test spends a few tokens on one minimal prompt; that bounded cost
     is part of this weekly check. Do not send larger prompts or run model
     comparisons.
   - If every test fails because the `opencode` CLI or background service
     is unavailable, record the whole check as failed for that reason
     instead of aborting the report.
   - The results feed the adoption plan: recommend adopting a pending model
     only when its smoke test passes; a failed smoke test keeps the item
     deferred with the recorded error as evidence.

7. **Write the report** to
   `~/.local/state/opencode-config-sync/reports/<today as YYYY-MM-DD>.md`.
   If a report for today already exists, append `-HHMM` to the filename.
   Structure:
   - Title, date, upstream URL, snapshot source (wrapper fetch or
     self-fetch), and whether this is a baseline run.
   - Summary listing every classified section with its classification and a
     one-line note.
   - "New upstream since last check" list when step 2 found differences.
   - **Model usability smoke check**: one row per unique model reference —
     the reference, where it is used (config key or adoption item),
     pass/fail, and the reply snippet or error. Call out configured models
     that failed: they are broken pins to fix separately.
   - **Adoption plan**: for each pending item, and for each diverged item
     that an upstream update supersedes, give the exact JSONC snippet to add
     or change, where in `~/.config/opencode/opencode.jsonc` it belongs
     (anchor it to neighboring entries), and one line on why it is worth
     adopting. If nothing is pending, state that explicitly.
   - A closing note that changes are applied separately and only with
     explicit user approval.

8. **Reply in chat** with the summary, the smoke-check results, the
   adoption plan, and the path of the written report. Lead with pending
   updates and any smoke-test failures; do not bury them.
