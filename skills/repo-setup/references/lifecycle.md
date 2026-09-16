# Lifecycle

The plan the work runs on: one folder per product under `.claude/plan/`. Read
this from `/repo-setup` step 3.

## Which products exist

A product is a thing with users, not a repo. A backend and its app are one
product in two repos. Three unrelated side projects in one workspace are three
products.

Ask which repos belong to which product when it is not obvious, and write one
folder per product: `.claude/plan/<product>/`. A repo that belongs to no product
still gets mapped; it just has no plan.

## The interview

On day zero there is no code to read, so the only source is the user. Ask, and
keep asking until the answers are specific enough to build from. Do not write
`SPEC.md` from the first round of answers.

**Two framing questions first.** They change everything downstream:

1. What are you actually trying to do: learn something, validate an idea with
   real users, ship an alpha, or find out whether something is possible? A
   prototype skips edge cases and error handling on purpose. A thing real people
   will use does not.
2. What are the milestones? What is in version one, and what are you willing to
   leave out of it?

**Then drill.** Three to five questions at a time, about the parts that would
change what gets built if answered differently. Vague answers are where the
agent invents things later, so push on:

- Each flow, step by step. Not "users can create entries" but what the screen
  shows, what happens on each action, what happens when it fails.
- The stack, layer by layer. An unstated choice is a choice the agent makes for
  you.
- What "done" looks like for milestone one, as a condition you can observe.

Stop asking when another answer would not change the build. Then write the spec
and read it back.

If the user hands you a brief, notes, or a transcript instead, start from that
and ask only about the gaps you actually found in it.

## SPEC.md

```markdown
# <product>

Goal: <prototype | validate | alpha | production>. <one line on what that means
for how much care the code gets>

Repos: <api, app>

## Who and what
Who it is for. The problem it solves. What it does.

## Flows
### <flow name>
Step by step, in the user's words. What the screen shows, what each action does,
what happens when it fails.

## Milestones
1. <name>. Done when: <observable condition>.
2. <name>. Done when: <observable condition>.

Not in scope yet: <list>

## Stack
| Layer | Choice | Why |
|-------|--------|-----|
| front end | | |
| back end | | |
| data | | |
| auth | | |
| hosting | | |

## Architecture
The components and how they talk. The data model. The API shape. What is
deliberately not built yet.
```

The spec is the one file here that describes intent rather than code, so it has
no stamp. It goes stale a different way: when a session makes a decision that
contradicts it. The root file's update rules cover that.

## IMPLEMENTATION.md

Status at the top, detail only for what is in flight, one line for everything
finished. The file stays roughly the same size whether the project is a week old
or a year old.

```markdown
# <product> implementation

## Now
Milestone 2, email reminders. Stopped after the scheduler test went green; the
send path is next.

### In flight: reminder send path
- [x] unit test for `ReminderScheduler.due()` across a DST boundary
- [ ] unit test for the send path when the provider returns 500
- [ ] `ReminderSender.send()`
- [ ] integration test: a due reminder reaches the provider once, and only once
- [ ] full suite green, then stop here

## Next
- 3. Digest email
- 4. Web dashboard

## Done
- 2026-09-02 M1 account and auth. Clerk sessions in api, route guard in app.
- 2026-09-11 M2a reminder scheduler. Timezones are stored on the user, not the
  reminder; changing a timezone moves every pending reminder.
```

Rules:

- **The `## Now` block is what a fresh session reads first.** Current milestone,
  what is in flight, where you stopped. Keep it to three or four lines and
  rewrite it rather than appending to it.
- **One checklist at a time.** Break the in-flight item down until each step is
  one thing. When a step turns out to be three things, split it in place rather
  than doing it in one go.
- **Every checklist ends at a breakpoint**: full suite green, then stop. That is
  where a session can safely end and where a commit makes sense.
- **A finished item becomes one line** under `## Done`, dated, naming what
  landed. A line may also carry the one thing it taught you, if that thing would
  cost someone an hour to rediscover. Nothing else survives.
- **A detour gets its own checklist**, inserted where you are, and collapses to
  a line the same way. That is what stops a bug fix from losing your place.

## TESTING.md

```markdown
# <product> testing

## Run
| Repo | Command |
|------|---------|
| api | `pytest` |
| app | `flutter test` |

## Known-good examples
- fixtures and mocking: `api/tests/test_auth.py`
- widget tests: `app/test/widget/login_test.dart`

## Strategies that work here
- <the thing that took an hour to work out, so nobody pays for it twice>

## Inventory
| Area | Unit | Integration | E2E | Notes |
|------|------|-------------|-----|-------|

## Gaps
- <what is untested, and known to be untested>
```

The known-good examples section earns its place quickly. When an agent keeps
reaching for the wrong mock shape or the wrong import style, pointing it at a
file in this repo that already does it right fixes it faster than explaining,
and writing that pointer down here means you only do it once.

## Tests come first here

**This overrides the global rule about not writing unrequested tests.** Say so
plainly to the user the first time it comes up, rather than quietly adding tests
they did not ask for.

Inside a product this skill planned, a checklist step that builds behaviour is
preceded by a step that tests it. The reason is not discipline, it is that a
test written first defines what "working" means before there is any code to be
attached to. Written afterwards it tends to describe what the code happens to
do.

Two limits, so this does not become a religion:

- A spec whose goal is `prototype` gets tests for the part being proven and
  nothing else. Ask before going further than that.
- When the user says skip the tests for something, skip them and note the gap in
  `TESTING.md`. Their call, and the gap is what matters to write down.
