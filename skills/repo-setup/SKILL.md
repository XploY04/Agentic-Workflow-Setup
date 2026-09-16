---
name: repo-setup
description: Map a workspace into a layered AGENTS.md and CLAUDE.md memory system that keeps itself current, and plan the work that runs on top of it. Use when the user runs /repo-setup in a folder holding one or several repos, asks to index or map a workspace, wants per-repo context, a project spec, or an implementation plan, or is starting a project with no code yet. Re-run it to refresh what changed.
---

# Repo setup

Builds the memory a workspace needs: a small file that always loads, a deeper
tree that loads on demand, a plan for the work in flight, and rules in the root
file that keep all of it true without anyone running this skill again.

## What it produces

```
workspace/
├── AGENTS.md                     the index: repos, products, contracts, update rules
├── CLAUDE.md                     one line, `@AGENTS.md`
└── .claude/
    ├── <repo>/
    │   ├── AGENTS.md             what this repo is, stack, entry points, folder map
    │   ├── CLAUDE.md             `@AGENTS.md`
    │   └── STRUCTURE.md          file tree and function signatures, generated
    ├── plan/<product>/
    │   ├── SPEC.md               product and engineering, names the repos it spans
    │   ├── IMPLEMENTATION.md     what is in flight now, what is next, what is done
    │   └── TESTING.md            tests, strategies that work here, known-good examples
    ├── contracts/
    │   └── api-surface.md        one file per seam two repos must agree on
    └── HISTORY.md                one line per session, newest last
```

## Why it is shaped this way

**The root file is the only one that always costs tokens.** Claude Code
auto-loads the `CLAUDE.md` files on the path from the cwd upward, so the root
stays an index and everything under `.claude/` is read on demand. That is what
makes deep context affordable.

**Everything compresses.** Only the work in flight is written out in full. A
finished milestone becomes one line, a past session becomes one line, and a
folder earns its own file only when it is a real subsystem. A memory system that
grows without bound stops being read, and a file nobody reads is worse than no
file at all, because it still looks authoritative.

**The tree lives under `.claude/`** so the real repos stay clean. They have
their own remotes and their own teammates.

**Nothing is trustworthy unless it is stamped.** Every mapped file ends with the
commit it was read from and the paths it covers. That footer is the only thing
that lets a later session ask whether the file is still true, and it is what the
self-update rules run on.

## Every context file is a pair

Write `AGENTS.md` with the content, and next to it a `CLAUDE.md` holding one
line:

```
@AGENTS.md
```

Claude Code reads `CLAUDE.md` and not `AGENTS.md`, while Codex, Cursor, Copilot,
and the rest read `AGENTS.md`. The import gives both the same text with one copy
on disk, so the two can never drift. A symlink does the same job but breaks on
Windows without Developer Mode, so the import is the default.

Claude-specific instructions, if any, go under the import line in `CLAUDE.md`.
Everything else belongs in `AGENTS.md`.

This applies to the workspace root and to each repo. The plan files, the
contracts, `STRUCTURE.md`, and `HISTORY.md` are read by name, never
auto-loaded, so they need no pair. When updating context later, edit
`AGENTS.md`. The `CLAUDE.md` beside it never changes.

## Step 0. Ask before writing anything

**Never run `git add`, `git commit`, or `git push` for this tree.** What
`/repo-setup` writes is memory, and the user decides whether it is theirs or the
team's.

First, find out what tracks the workspace root:

```
git -C . rev-parse --show-toplevel 2>/dev/null
```

**Nothing returned.** The workspace is a plain folder holding repos. The files
you write are untracked by anything. Say that plainly and carry on.

**A path returned.** The workspace root is itself inside a git repo, so
`AGENTS.md`, `CLAUDE.md`, and `.claude/` will show up in `git status` and can
reach GitHub on the next `git add -A`. Stop and tell the user, then let them
pick:

- **Keep it private** (default). Add `/AGENTS.md`, `/CLAUDE.md`, and `/.claude/`
  to `.git/info/exclude`, which is local to their clone, never committed, and
  never seen by teammates. Use `.gitignore` instead only if they want the whole
  team to ignore it too, since that file is itself committed.
- **Commit it.** A real choice, and a good one for a team that wants shared
  context. Say what it means: every teammate gets the tree, and the history
  entries become public to whoever can read the repo. Then leave the committing
  to them.

Either way, tell them **never to write credentials, tokens, or internal URLs
into these files.** A summary is not a place for secrets.

Then ask where the tree should live:

- **Central** (default). One `.claude/` at the workspace root covering every
  repo. The repos stay untouched, which is what you want when they have
  teammates or separate remotes.
- **Per repo.** Each repo carries its own `AGENTS.md`, `CLAUDE.md`, and
  `.claude/`, and the workspace root keeps only the index pointing at them. Pick
  this when the context belongs with the code, for example when each repo has
  its own team. The tracking question above then applies to each repo
  separately, so handle each one's `.git/info/exclude` before writing.

Record the answers at the bottom of the root `AGENTS.md` so later sessions do
not ask again.

## Step 1. Pick the path

```
find . -maxdepth 3 -name .git -not -path '*/node_modules/*'
```

**Hits.** There is code. Map first, then plan.

**No hits and no source.** Day zero. Plan first: the interview in
`references/lifecycle.md` produces the spec before anything is built. Mapping
runs later, once there is code, and the root file tells the session to do it.

**Hits, but the user is starting something new inside them.** Both, in either
order. Map what exists first so the plan can name real files.

## Step 2. Map

Read `references/mapping.md`: branch selection, what earns a file, the agent
fan-out, the contracts between repos, the structure index, and the footer
stamps.

## Step 3. Plan

Read `references/lifecycle.md`: the interview, `SPEC.md`, `IMPLEMENTATION.md`,
`TESTING.md`, and how tests-first works here.

## Step 4. Write the root file

Read `references/maintenance.md`. It holds the root `AGENTS.md` template, and
that template is where the self-update rules live.

**Do not skip this step or trim that section.** Everything else this skill
writes is a snapshot. The root file is the only thing that makes the snapshot
maintain itself, and a tree nobody updates starts lying within a week.

## Step 5. Report

Print the tree you created, the repo count, the file count, the contracts, the
products you planned, and anything you marked unclear. Say which folders you
skipped and why. List every repo with the branch it was mapped from, flagging
any you left on a dirty or diverged tree. End with the tracking status in one
line, so it is the last thing the user reads: excluded and invisible to git, or
sitting in `git status` waiting for them to decide.

## Re-running

`/repo-setup` on a workspace that already has the tree is a refresh, not a
rebuild. The procedure, and what to do with a tree written by an older version
of this skill, are in `references/maintenance.md`.

## Cost

The first run reads every repo, so it is the expensive one. Say so before
starting on a workspace with several large repos, and give a rough agent count.
A refresh costs a fraction of that. If it does not, you are rebuilding rather
than refreshing.
