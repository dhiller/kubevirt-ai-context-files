---
name: OpenCode Config Sync
description: Weekly advisory check that compares the upstream OpenCode config baseline (Red Hat harness-configs) against the local global config, reports which upstream updates are already incorporated, and proposes an adoption plan. Use when asked to run the weekly opencode config sync/check or to review pending upstream config updates.
---

# Weekly upstream OpenCode config sync check

Compare the upstream baseline configuration against the local global OpenCode
configuration, report which upstream updates are already incorporated, which
are pending, and propose a plan to adopt the pending ones.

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

6. **Write the report** to
   `~/.local/state/opencode-config-sync/reports/<today as YYYY-MM-DD>.md`.
   If a report for today already exists, append `-HHMM` to the filename.
   Structure:
   - Title, date, upstream URL, snapshot source (wrapper fetch or
     self-fetch), and whether this is a baseline run.
   - Summary listing every classified section with its classification and a
     one-line note.
   - "New upstream since last check" list when step 2 found differences.
   - **Adoption plan**: for each pending item, and for each diverged item
     that an upstream update supersedes, give the exact JSONC snippet to add
     or change, where in `~/.config/opencode/opencode.jsonc` it belongs
     (anchor it to neighboring entries), and one line on why it is worth
     adopting. If nothing is pending, state that explicitly.
   - A closing note that changes are applied separately and only with
     explicit user approval.

7. **Reply in chat** with the summary, the adoption plan, and the path of
   the written report. Lead with pending updates; do not bury them.
