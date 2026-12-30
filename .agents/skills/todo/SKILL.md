---
name: todo
description: Work with the TODO.md system under ~/Projects/github.com — find, read and update only the authoritative TODO.md files (those tracked by kubevirt-ai-context-files, plus the global dotfiles file), following the conventions and committing and pushing TODO.md changes directly to kubevirt-ai-context-files.
when_to_use: Use when the user asks to see, search, summarize or update todos, when planning work that should consult a repo's TODO.md, when adding, ticking or pruning todo items, whenever a TODO.md lookup must not pick up vendor folders or untracked files, or when the user asks for an aggregated "what do I need to do now" overview across TODO.md, GitHub issues and PRs, and the current Jira sprint.
allowed-tools: Bash(git *), Bash(gh *)
---

# TODO.md access

The TODO system spans two homes:

- **`dhiller/kubevirt-ai-context-files`** (working tree `~/Projects/github.com`) tracks one `TODO.md` per repo folder and one per parent directory (`kubevirt.io/TODO.md` holds cross-repo items). This is the synced source of truth for repo work.
- **The global file** `~/Projects/github.com/dhiller/dotfiles/TODO.md`, soft-linked at `~/.config/opencode/TODO.md`, holds only items with no repository of their own.

## Which files are authoritative — and which to ignore

Only the TODO.md files tracked by kubevirt-ai-context-files, plus the global file, are part of the system. Everything else is noise:

- **`vendor/` trees** inside the kubevirt.io checkouts can ship their dependencies' own TODO.md files. Never treat them as part of the system.
- Any TODO.md tracked by a nested repository itself, or lying around untracked anywhere, is likewise not part of the system. Never read it as authoritative, never update it.

Because of that, do not discover TODO.md files with `find`, glob or a filesystem grep — a sweep over the tree picks up vendor and untracked copies and produces wrong overviews. Use the index of kubevirt-ai-context-files instead: it only sees its own tracked files.

## Retrieval

List every authoritative repo TODO.md (includes empty ones):

```bash
git -C ~/Projects/github.com ls-files '*TODO.md'
```

All open items with file and line (only files that have open items):

```bash
git -C ~/Projects/github.com grep -nE '^- \[ \]' -- '*TODO.md'
```

A specific repo's file lives at its checkout root, e.g. `kubevirt.io/kubevirt/TODO.md`. `/tmp` worktrees carry no TODO.md — read the main checkout's file.

The global file is not part of that repo (dotfiles is an embedded repository): include `~/.config/opencode/TODO.md` for a complete overview.

## Conventions

- Format: GitHub task lists, `- [ ]` open, `- [x]` done. One line per item, imperative summary, link (issue, PR, build log) when evidence exists. Details go behind the link, not into the file.
- Sections: `## Now` (current focus, keep under ~5 items), `## Later` (everything else). Tick items in place; prune occasionally — git history keeps the removed lines.
- Real bugs and features belong in GitHub issues; TODO.md only links them.
- Placement: work in one repo → that repo's `TODO.md`; spanning several repos → the parent directory's `TODO.md`; no repo at all → the global file.
- Agents: read the relevant TODO.md before planning work; append items discovered while working; tick `[x]` when finishing one. Never reorder, rewrite or delete entries you did not add — flag stale ones to the user instead.
- Never mirror items into OpenChamber Todos: TODO.md is durable repo work, OpenChamber Todos is ephemeral session work.

## Updating — TODO.md changes are committed and pushed directly

TODO.md is ignored globally (`~/.config/git/ignore`), so the nested repos never see it. **Every change to a TODO.md tracked by kubevirt-ai-context-files MUST be committed and pushed to `origin main` immediately by the agent making it** — that push is the sync. This is the sole exception to the repository's never-commit guardrail; everything else in the repository stays stage-only and the owner commits personally. The global dotfiles TODO.md follows the same rule, applied to the dotfiles repository (`~/Projects/github.com/dhiller/dotfiles`, branch `worklaptop`, remote `origin`): `git add -f TODO.md`, then the same pathspec `chore(TODO)` commit, then `git push origin worklaptop`. Everything else in dotfiles stays stage-only; the owner commits.

Edit an existing tracked file, then commit and push only the TODO paths, so unrelated staged work stays staged:

```bash
git -C ~/Projects/github.com add -f <path>
git -C ~/Projects/github.com commit --signoff -m "chore(TODO): <what changed>" -m "Assisted-by: <agent name and model> <attribution email>" -- <path>
git -C ~/Projects/github.com push origin main
```

Conventional commit with `TODO` scope (`chore(TODO): tick …`, `chore(TODO): add …`), `--signoff`, exactly one `Assisted-by:` trailer, no GitHub issue/PR references in the message. Committing directly to `main` is correct here — the default-branch guardrail does not apply to TODO.md changes.

(Plain `git add` refuses with an ignored-path complaint; `git add -u` also works.)

Adding a NEW TODO.md inside an embedded repo (any directory with its own `.git`, e.g. `kubevirt.io/<repo>/`): `git add -f` on it is a **silent no-op** — it exits 0 and stages nothing. Bootstrap instead:

```bash
git -C ~/Projects/github.com hash-object -w <path>
git -C ~/Projects/github.com update-index --add --cacheinfo 100644,<hash>,<path>
```

…then `git commit -- <path>` and push as above.

A new file in a parent directory or at the tree root sits outside the embedded repos: whitelist it in `~/Projects/github.com/.gitignore` first (unignore the parent directory, then the file, matching the `!kubevirt.io/` / `!kubevirt.io/TODO.md` pattern), then `git add <path>` and commit as above.

Removing a file entirely: `git rm --cached <path>`, delete the file, commit the removal as above.

## Aggregated overview: everything that needs doing now

Todo items come from more sources than TODO.md. On "what do I need to do now",
"my todos", or any request for a prioritized overview, aggregate all of the
following into one list sorted by priority descending.

Sources and retrieval (all verified against the live sources):

1. **TODO.md files** — the retrieval commands above; `## Now` items only for
   the "now" view, `## Later` is excluded.
2. **GitHub issues assigned to me**:
   `gh search issues --assignee=@me --state=open --limit 50 --json repository,title,number,url,updatedAt,labels`
3. **Pull requests I created**:
   `gh search prs --author=@me --state=open --limit 50 --json repository,title,number,url,updatedAt,isDraft`
4. **Pull requests I am pinged on** (review requests):
   `gh search prs --review-requested=@me --state=open --draft=false --limit 50 --json repository,title,number,url,updatedAt,labels`
   Apply the `pending-reviews` skill's filtering (drop `do-not-merge/*`,
   `needs-rebase`, `wip`). `gh search prs --mentions=@me` also works but adds
   bot noise — use only when mentions are explicitly asked for.
5. **Jira issues of the current sprint**, via the Atlassian MCP (redhat.atlassian.net,
   cloudId from `getAccessibleAtlassianResources`), `searchJiraIssuesUsingJql`
   with
   `project = CNV AND assignee = currentUser() AND sprint in openSprints() AND statusCategory != Done ORDER BY priority DESC`
   and fields `summary, status, priority, updated`. CNV priorities are
   Blocker, Critical, Major, Normal, Minor, Undefined — there is no High. If
   no Atlassian MCP is configured in the session, say so and skip the source,
   never guess it.

Priority model (score is the sort key; ties break oldest `updatedAt` first;
`priority/critical-urgent` adds +15 on any source; `priority/backlog` drops an
issue to 35):

| Source / signal                          | Score |
| ---------------------------------------- | ----- |
| Jira Blocker                             | 100   |
| Jira Critical, review PR `priority/critical-urgent` | 90 |
| Review-requested PR                      | 85    |
| TODO.md `## Now`                         | 75    |
| Jira Major                               | 70    |
| GitHub issue assigned to me              | 60    |
| Jira Normal                              | 55    |
| Jira Undefined                           | 50    |
| PR I created, non-draft                  | 50    |
| PR I created, draft                      | 40    |
| Jira Minor                               | 40    |
| GitHub issue with `priority/backlog`     | 35    |
| TODO.md `## Later`                       | 30 (excluded from "now") |

Deduplicate on repository + number — a PR that is also a TODO item stays one
row at the higher score with all sources named. A Jira ticket and its GitHub
PR are separate rows; annotate the pairing when the summaries match (CNV
tickets link via `Jira-ticket:` in the PR body per the repo's PR guidelines).

Output: one table, priority descending, columns priority, item (linked),
source, updated. State the counts per source and name what was excluded
(review PRs blocked by `needs-rebase`/`hold`, `## Later` items).

## Failure modes

- `git clean -xfd` inside a nested repo deletes its TODO.md (it is ignored there). Restore with `git -C ~/Projects/github.com checkout -- <path>`.
- Fresh-machine bootstrap: clone the nested repos before cloning kubevirt-ai-context-files, or its checked-out TODO.md files block the repo clones.
