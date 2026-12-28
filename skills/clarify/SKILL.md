---
name: clarify
description: Find the gaps in your own understanding of the current task and ask the user the fewest questions that close them, so the result is better and the user makes the decisions. Unlike grilling, which stress-tests the user's plan relentlessly, this covers only what you are unsure about. Run only when the user explicitly invokes it.
disable-model-invocation: true
license: MIT
---

# Clarify

Run only when the user explicitly invokes this skill. They want a better result
and they want to make the decisions themselves, so surface the choices you would
otherwise make for them.

## Understand the task

Reread the conversation. State to yourself what the task is and what a good
result looks like. Questions drafted without this target tend to be generic.

## Draft privately

List every question you could ask. Include each choice you would make silently
by assumption, such as scope, format, audience, trade-offs and defaults. Those
are decisions too, and they belong to the user. Do not show this draft, since
reading it would cost the user the time that trimming saves.

## Trim

Cut the draft down so every remaining question earns the user's attention.

- Drop anything the chat already answers. Asking again suggests you did not read.
- Drop anything you can find out from files, memory or tools. Go and check
  before asking, because the user should only supply what you cannot.
- Drop anything whose answer would not change what you produce.
- Merge related questions into one, so the user decides once.
- When several questions hang on one parent decision, ask only the parent. Hold
  the dependents for a later round, since the answer may remove them.

There is no fixed limit on the count. Ask however many survive. If none survive,
say so in one line, then carry on with the task.

## Ask

Show only the trimmed set, as a numbered list in plain chat text. Do not use a
question dialog tool such as AskUserQuestion, because it caps the number of
questions.

For each question:

- Write it as one sentence, with concrete options where they help.
- Add one short line saying what the answer changes, so the user can judge how
  much thought to give it.

Order the list by impact on the result, so the biggest decisions get the
freshest attention.

Then stop and wait. Do no task work until the user answers, because work built
on a guess may have to be thrown away.

## After the answers

If the answers unlocked held questions that still matter, ask another round the
same way, and repeat until no held question still matters. Then restate the settled understanding in two or three lines so
the user can catch a misreading, then continue the task they were already doing.

Treat the answers as settled. Reopening them takes the decision back from the
user.
