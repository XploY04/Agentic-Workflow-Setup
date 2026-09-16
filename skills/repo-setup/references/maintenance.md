# Maintenance

How the tree stays true after `/repo-setup` finishes. Read this from step 4, and
again when re-running.

The setup run is a snapshot. What keeps the snapshot honest is the root
`AGENTS.md`, because it is the only file Claude Code loads on its own. Every
rule below has to live there, in the workspace, not here in the skill. A rule
that lives only in the skill runs only when someone invokes the skill, which is
exactly the thing that stops happening after week one.

So write the root file in full. If you are tempted to trim it, trim the prose,
never the trigger table or the session-end rule.

## The root AGENTS.md

```markdown
# <workspace name>

<one paragraph: what this workspace is and how the repos relate>

## Repos
| Repo | What it is | Mapped from | Context |
|------|-----------|-------------|---------|
| api | <one line> | `develop` @ <short sha> | `.claude/api/AGENTS.md` |

## Products
| Product | Repos | Plan |
|---------|-------|------|
| <name> | api, app | `.claude/plan/<name>/` |

## Contracts
| Seam | What must agree | File |
|------|-----------------|------|
| <name> | <the sides> | `.claude/contracts/<name>.md` |

Facts that span repos live in the contract, not in a repo file. Read it before
changing either side, and update it when a side moves.

## Navigate
Working in a repo: `.claude/<repo>/AGENTS.md`. Looking for a symbol or a file:
`.claude/<repo>/STRUCTURE.md`. Building a feature: that product's `SPEC.md` for
what it should do and `IMPLEMENTATION.md` for where the work stands. Changing a
seam: the contract. Wondering why something is the way it is:
`.claude/HISTORY.md`, newest lines last. Read what the task needs, never the
tree.

## Trust, then update
A context file is only true for the commit it was read from. Before relying on
one, check its footer stamp:

    git -C <repo> diff --stat <sha from the footer>..HEAD -- <paths from the footer>

Empty output means it still describes the code. Anything else names what to
re-read: re-read those files, rewrite the context file, and re-stamp it with the
current sha.

Sweep every stamp at once, from the workspace root, after a pull, a merge, or a
branch switch:

    grep -rl '<!-- mapped:' .claude --include='*.md' | while read -r f; do
      line=$(grep -o '<!-- mapped: .* -->' "$f" | head -1)
      repo=${line#<!-- mapped: }; repo=${repo%%@*}
      rest=${line#*@};            sha=${rest%% *}
      paths=${line#*paths: };     paths=${paths% -->}
      out=$(git -C "$repo" diff --stat "$sha"..HEAD -- $(echo "$paths" | tr ',' ' ') 2>&1)
      if [ -n "$out" ]; then printf '\n=== %s\n%s\n' "$f" "$out"; fi
    done

Every file it prints is a file to rewrite before trusting. The `tr` is not
decoration: zsh splits a command substitution into words but never a parameter
expansion, so the obvious `${paths//,/ }` passes one argument in zsh and reports
every file clean.

## Update as you go
When a session does the thing on the left, it updates the file on the right
before it ends. Not next session, not when someone notices.

| What happened | What to update |
|---------------|----------------|
| new folder, service, entry point, or dependency | `.claude/<repo>/AGENTS.md` |
| function added or removed, signature changed | `.claude/<repo>/STRUCTURE.md` |
| either side of a seam moved | the contract, and every side it names |
| a checklist step or milestone landed | the product's `IMPLEMENTATION.md` |
| a test added, or a testing lesson learned | the product's `TESTING.md` |
| a decision that contradicts the spec | `SPEC.md`, or the spec becomes fiction |
| a repo added, removed, or renamed | the Repos table, then map it |
| a new seam between repos appeared | a new file in `.claude/contracts/` |
| a folder grew into its own subsystem | give it its own `AGENTS.md` pair |

Re-stamp every mapped file you rewrite. A rewritten file with an old stamp is
worse than a stale file, because the sweep will now call it clean.

## Before the session ends
A session that changed anything: make the updates above, then add one line to
`.claude/HISTORY.md`. A session that only answered questions writes nothing.

## HISTORY.md
One line per session, newest last:

    - 2026-09-16 auth: swapped session cookies for JWT in api and app. Contract
      `auth-token` updated. Mobile clients below 2.3 now fail to log in.

A session that made a decision someone will question later adds a short
indented block under its line: what was chosen, what it was chosen over, and
why. That is rare. Most sessions are one line.

Past 120 lines, fold the oldest half into one paragraph at the top under
`## Before <date>`, keeping decisions and reasons, dropping routine detail.
Folded paragraphs are never re-folded or merged; summarising a summary loses
what the summary was for.

## Compression
The tree stays flat as the project grows. Only the work in flight is written out
in full.

- `IMPLEMENTATION.md`: one checklist, for the current item only. A finished item
  becomes one dated line under `## Done`.
- `HISTORY.md`: one line per session, folded as above.
- Repo files: one per repo. A nested folder file only for a real subsystem.
- Everything else: point at where the truth lives instead of restating it.

## Re-running
Re-run `/repo-setup` after a large merge, when a repo is added or removed, or
when the sweep prints more files than you want to fix by hand.

Tracking: <private, excluded via .git/info/exclude | committed to <repo>>
Layout: <central | per repo>
```

## The refresh run

`/repo-setup` on a workspace that already has the tree is a refresh.

1. Re-check tracking. A workspace that gained a git root since the last run
   needs the step 0 question asked again.
2. Re-run branch selection first. A repo that gained a `develop` since last time
   should be remapped from it, and a repo whose recorded branch no longer exists
   needs a fresh pick.
3. Run the staleness sweep. It tells you which files to rewrite. Rewrite those
   and leave the rest alone. A busy repo whose documented paths are untouched
   needs no work.
4. Repos in the workspace but not in `.claude/`: map them. Folders in `.claude/`
   whose real path is gone: delete them and say so.
5. Re-check `.claude/contracts/`. A contract whose files no longer exist is
   stale, and a seam that appeared since the last run needs a new file.
6. Re-check the plan folders. A milestone finished since the last run should
   already be one line; if `IMPLEMENTATION.md` has grown checklists for finished
   work, collapse them.
7. Re-run the `git check-ignore` check. A `.gitignore` edited since the last run
   may have started swallowing part of the tree.
8. Never rewrite `HISTORY.md` beyond folding. History is not refreshed.

The refresh should cost a fraction of the first run. If it does not, you are
rebuilding rather than refreshing.

## Upgrading a tree from an older version of this skill

A workspace mapped before this version has `.claude/timeline/` with one file per
session, an `archive/` beside it, and a file pair for every documented folder.
Convert it in place, once, and say what you did:

- Each timeline entry becomes one line in `.claude/HISTORY.md`, oldest first,
  keeping the date and topic from the filename. An entry holding a decision
  keeps a short block under its line. Each archive summary becomes one
  `## Before <date>` paragraph at the top. Then delete `.claude/timeline/`.
- Nested folder files that are not real subsystems fold back into their repo's
  `AGENTS.md` as folder-map lines, and the folders are deleted.
- Files with no footer stamp get one, from the current sha, only after their
  content has been checked against the code. Stamping an unchecked file makes it
  lie with authority.
- The root file gets rewritten from the template above. This is the step that
  matters; the old root has no update rules in it.
