# Mapping

Turning code that exists into one context file per repo, plus the seams between
them. Read this from `/repo-setup` step 2.

## 1. Discover

```
find . -maxdepth 3 -name .git -not -path '*/node_modules/*'
```

Each hit is a repo. Note its remote, default branch, and package manifest. If
the workspace has no nested repos, treat the whole folder as one repo and build
the same tree with a single entry.

## 2. Put each repo on the branch worth mapping

Context taken from a stale branch is wrong context. For each repo, fetch and
pick the branch to read from:

```
git -C <repo> fetch --all --prune
git -C <repo> branch -r --format='%(refname:short)'
```

Priority, first match wins. Names vary, so match on the family, not one
spelling:

1. **dev**: `dev`, `develop`, `development`, `devel`
2. **staging**: `staging`, `stage`, `qa`, `uat`, `preprod`, `pre-prod`
3. **main**: `main`, `master`, `trunk`, or the remote HEAD from
   `git -C <repo> symbolic-ref refs/remotes/origin/HEAD`

A repo with none of these keeps whatever branch it is on. Say so.

Before switching anything, check the working tree:

```
git -C <repo> status --porcelain
git -C <repo> rev-parse --abbrev-ref HEAD
```

- **Clean, not on the winner**: check it out, then `git -C <repo> pull
  --ff-only`. Report the switch.
- **Clean, already on the winner**: `git -C <repo> pull --ff-only` only.
- **Dirty, or mid-rebase or mid-merge**: change nothing. Map the current branch
  and say plainly that this repo was read with uncommitted work present, so the
  map may not match any branch on the remote.
- **On a feature branch with a clean tree**: ask before leaving it. Someone
  parked there on purpose, and a silent checkout loses their place.

Never stash, never create a branch, never force, and never resolve a conflict to
get a pull through. If `--ff-only` refuses, leave the repo where it is and note
that it has diverged.

Record the branch each repo was mapped from. It goes in the repo's own
`AGENTS.md` and in the root table, because a map is only true for the branch it
was read from.

## 3. Decide what gets its own file

**Default: one file per repo.** The repo's `AGENTS.md` carries a folder map with
one line per folder, and that is enough to navigate anything.

A folder gets its own `.claude/<repo>/<folder>/AGENTS.md` only when it is a real
subsystem: it has its own runtime, deploy, or lifecycle, or it is large enough
that one line cannot honestly describe it. A folder that is merely large is not
a subsystem. When in doubt, leave it out and add it later if a session keeps
having to re-read it.

Skip anything `git check-ignore` matches, plus `node_modules`, `dist`, `build`,
`.next`, `target`, `vendor`, `__pycache__`, coverage output, and generated
clients.

## 4. Fan out

One agent per repo. For a repo over roughly 300 source files, one agent per
top-level source folder instead, then collate their reports into the single repo
file. Give each agent this contract:

> Read the source in <path>. Return: one-line purpose, stack and key
> dependencies, entry points, folder-by-folder summary of what lives where, the
> data flow through it, external services it talks to, and anything a new
> contributor gets wrong on day one. Also report what this folder must stay in
> sync with outside itself: an API it serves or calls, a schema it shares, an id
> or constant repeated elsewhere. Facts from the code only. Say "unclear" rather
> than guessing.

Write the files from what comes back. Do not paste an agent's report verbatim;
summaries are the product here.

## 5. Write the repo file

`.claude/<repo>/AGENTS.md` holds purpose, stack, how to run it, entry points,
the folder map with a line each, and where the sharp edges are. Keep it under
about 80 lines. A file nobody can skim is a file nobody reads.

Point at facts that live elsewhere instead of restating them. A file that lists
another repo's features is stale the next time that repo ships. Name the file
that owns the fact and let the reader follow it.

End every mapped file with the commit it was read from and the paths it covers:

```
<!-- mapped: <repo>@<short sha> | paths: lib/screens/, lib/view_models/ -->
```

That footer is the only thing that lets a later session tell whether the file is
still true:

```
git -C <repo> diff --stat <sha from the footer>..HEAD -- <paths from the footer>
```

Empty output means the file still describes the code. Any other output names the
files to re-read. Without the stamp there is no way to check, and a file nobody
can check is a file nobody should trust.

If the repo was read with uncommitted changes present, say so in the stamp
rather than pretending the sha covers it:

```
<!-- mapped: <repo>@<short sha> plus uncommitted changes | paths: src/ -->
```

Keep the stamp on one line and keep the format exact. The staleness sweep in
`maintenance.md` parses it.

## 6. Write the structure index

`.claude/<repo>/STRUCTURE.md` is the file tree plus every function signature,
one per line, grouped by file. It exists so a session can find a symbol and read
its shape without opening the file. Opening whole files is what makes an agent
edit code nobody asked it to touch.

Generate it by running commands, not by reading source. The tree:

```
git -C <repo> ls-files | grep -vE '(^|/)(node_modules|dist|build|vendor|__pycache__)/'
```

The signatures, by language:

| Language | Command |
|----------|---------|
| TypeScript, JavaScript | `git -C <repo> grep -nE '^\s*(export )?(default )?(async )?(function|class|const \w+ = (async )?\()' -- '*.ts' '*.tsx' '*.js'` |
| Python | `git -C <repo> grep -nE '^\s*(async )?def |^class ' -- '*.py'` |
| Dart | `git -C <repo> grep -nE '^\s*(class |[A-Za-z_<>,? ]+ \w+\()' -- '*.dart'` |
| Go | `git -C <repo> grep -nE '^func |^type ' -- '*.go'` |
| Rust | `git -C <repo> grep -nE '^\s*(pub )?(async )?fn |^\s*(pub )?struct ' -- '*.rs'` |

Better tools beat grep when the repo already has them: `ctags -R`, `tsc
--declaration --emitDeclarationOnly`, `go doc ./...`. Use one if it is there.

Three rules:

- **Signatures only.** Name, parameters, return type, and the file and line.
  Never a body, never a comment block.
- **Public surface first.** A repo with more than a couple of thousand symbols
  indexes only what is exported or public. Say that in the file.
- **Stamp it** like every other mapped file, with `paths:` naming what it
  covers. It goes stale faster than anything else, so the stamp matters more.

## 7. Write down the contracts between repos

A repo file can only hold facts that live in that repo. The facts that break a
shared product live between repos: an API surface and the client that calls it,
a schema and its three consumers, a deep-link id repeated across four manifests,
a shipped feature set and the marketing page describing it. No repo owns those,
so nobody updates them, and they are the ones that cost a day when they drift.

Give each seam a file in `.claude/contracts/`. A table and a rule is enough:

```markdown
# API surface

| Side | Files |
|------|-------|
| server | `api/app/main.py` route decorators |
| client | `app/lib/http/*.dart` |

Change one side and the other needs the same change in the same session. The
client fails at runtime, not at build time, so nothing catches a drift for you.
```

The mapping agents report these, so you are collating rather than guessing. Two
rules for the contents:

- **Name every side.** A contract that lists two of the four places a constant
  appears is worse than no contract, because it reads as complete.
- **Point, do not copy.** A contract says where the truth lives. It does not
  restate the truth. Copying the current value in creates a second source of
  truth that starts rotting the moment you save the file.

Skip this for a workspace holding one repo, or repos that share nothing. Say
that you skipped it and why.

## 8. Check that git can see the tree

If the workspace root is tracked and the user chose to commit, verify that
nothing you just wrote is being ignored:

```
find .claude -name 'AGENTS.md' -exec git check-ignore -v {} +
```

Any output is a bug to fix before the user commits. An unanchored `.gitignore`
pattern like `api/` matches at every depth, so it swallows `.claude/api/` along
with the nested repo it was written to exclude. Anchor it to `/api/` and run the
check again. Nobody notices this on their own: the files are on disk, they open
fine, and they are simply absent from the commit.
