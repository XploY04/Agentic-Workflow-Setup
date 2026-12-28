---
name: brief-me
description: Brief the user in chat on the current work (what was done, what is in progress, which decisions were made and by whom, and what is next) so they can explain and defend it. Run only when the user explicitly invokes it.
disable-model-invocation: true
license: MIT
---

# Brief me

Run only when the user explicitly invokes this skill, at any point in a session.
The user relies on AI heavily, loses track of what it did, and then goes blank
when asked about the work. Your job is to keep them as involved as you are, so
they can explain and defend it. This applies to all their work, not only to
meeting prep.

## Gather first

Read before writing, because a brief from recall alone drops things and invents
others. Use whatever bears on the current work, including earlier work visible
in these sources:

- This conversation, plus any task lists or plans in the session.
- The project files and their recent changes.
- `git log` and `git status`, if the folder is a git repo.
- The memory files loaded into your context.

Do not claim knowledge of past sessions you cannot see. If the user invokes this
at the start, with nothing done yet in this chat, brief them from project files,
git history and memory on where the work stands and what is next.

## Write the brief

Reply in chat only and do not write or save any file, since the user wants to
read it now. Keep it to about a minute of reading. They asked for everything,
in short, so cover each item briefly instead of leaving items out. Use plain
words, explain any jargon in a few words, give concrete names and numbers, and
cut padding.

Use these sections in this order, and skip any that would be empty:

- Goal: one line on what this work is for.
- Done: what is finished, each item with its result.
- In progress: what is being worked on now and what is left.
- Decisions: each one with why it was made and who made it, "you" or "AI". Mark
  AI decisions so they stand out, because the user wants every decision to be
  theirs and needs to confirm or overturn these. Name the rejected alternative
  when there was one, so the user can defend the choice.
- Needs your decision: open choices waiting on the user.
- Risks and unknowns: what is unverified, failing or assumed.
- Next: the next one to three steps.

Report faithfully. Say when work is unfinished or untested, because the user
may repeat your claims to others and has to answer for them. If you do not know
who made a decision or why, say so instead of guessing.

End with one line naming anything you could not see, such as earlier chats or
files you could not open, so the user knows where the brief has gaps.

## Then stop

Do not continue the task or change anything. The user may want to question or
overturn something first, and they will say what comes next.
