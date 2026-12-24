---
name: todo
description: Work with the TODO.md system under ~/Projects/github.com — find, read and update only the authoritative TODO.md files (those tracked by kubevirt-ai-context-files, plus the global dotfiles file), following the conventions and staging changes for the owner to commit.
when_to_use: Use when the user asks to see, search, summarize or update todos, when planning work that should consult a repo's TODO.md, when adding, ticking or pruning todo items, or whenever a TODO.md lookup must not pick up vendor folders or untracked files.
allowed-tools: Bash(git *)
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

## Updating — stage, never commit

TODO.md is ignored globally (`~/.config/git/ignore`), so the nested repos never see it. Agents **stage only** — never `git commit`, never `git push`; the owner reviews the index and commits personally. This holds for kubevirt-ai-context-files and for dotfiles alike.

Edit an existing tracked file, then stage it:

```bash
git -C ~/Projects/github.com add -f <path>
```

(Plain `git add` refuses with an ignored-path complaint; `git add -u` also works.)

Adding a NEW TODO.md inside an embedded repo (any directory with its own `.git`, e.g. `kubevirt.io/<repo>/`): `git add -f` on it is a **silent no-op** — it exits 0 and stages nothing. Bootstrap instead:

```bash
git -C ~/Projects/github.com hash-object -w <path>
git -C ~/Projects/github.com update-index --add --cacheinfo 100644,<hash>,<path>
```

A new file in a parent directory or at the tree root sits outside the embedded repos: whitelist it in `~/Projects/github.com/.gitignore` first (unignore the parent directory, then the file, matching the `!kubevirt.io/` / `!kubevirt.io/TODO.md` pattern), then `git add <path>`.

Removing a file entirely: `git rm --cached <path>`, then delete the file.

## Failure modes

- `git clean -xfd` inside a nested repo deletes its TODO.md (it is ignored there). Restore with `git -C ~/Projects/github.com checkout -- <path>`.
- Fresh-machine bootstrap: clone the nested repos before cloning kubevirt-ai-context-files, or its checked-out TODO.md files block the repo clones.
