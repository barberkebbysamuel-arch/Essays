---
name: essay-team
description: Runs the full essay workflow on an essay folder - read the brief, find and check sources, plan (stop for approval), draft, then mark until 70+. Use when the user types /essay-team <folder>, approves a plan, or says "mark again".
argument-hint: <essay folder, e.g. essay-1>
---

# Essay team

Essay folder: $ARGUMENTS (if empty, ask which folder).
All files are read from and saved into that folder.

## Where am I? (check first, every time)
Look at what is in the folder and resume at the right step:
- no sources.md -> step 1
- sources.md but no checked-sources.md -> step 2b
- checked-sources.md but no approved essay-plan.md -> step 3
- plan approved, no essay-draft.md -> step 4
- essay-draft.md exists -> step 5 (marking)
Tell the user which step you are resuming from.

## Step 1: Read the brief
Read everything in the folder: the essay question, word count,
mark scheme / marking criteria and any example essays (any format;
for .docx or .pdf, extract the text). Summarise back in a few
lines: question, word count, deadline if given, criteria and
weightings, and what the example essays show. If the question or
mark scheme is missing, stop and ask for it.

## Step 2: Sources
a. Run the source-finder agent with the folder path. Wait for it.
b. Run the source-checker agent with the folder path. Wait for it.
Report: X verified, Y removed (with reasons). If fewer than 6
are verified, ask whether to run source-finder again for more
before planning. A re-run adds new candidates to sources.md, then
source-checker checks them too.

## Step 3: Essay plan, then STOP
Write essay-plan.md in the folder:
- Working title and a one-sentence thesis (the answer to the
  question)
- Word budget per section, summing to the word count
- Section by section (introduction, each main section,
  conclusion): purpose, key points and argument, which verified
  sources support each point (in-text citation), and where
  critical evaluation happens
- A mapping table: mark-scheme criterion | weighting | where the
  plan meets it
- Any gaps where evidence is thin
Use only sources marked verified in checked-sources.md.
Mark the top of the file: Status: AWAITING APPROVAL.

Show the full plan to the user, then STOP. Ask them to approve
it or say what to change. Do not draft anything yet. If they ask
for changes, revise essay-plan.md, show it again, and stop again.
When they approve, change the status line to
Status: APPROVED (date).

## Step 4: First draft
Only once the plan says APPROVED: run the essay-writer agent with
the folder path. Report the word count, sources cited and any
[EVIDENCE NEEDED] gaps. Then tell the user to edit essay-draft.md
themselves and say "mark it" (or "mark again") when ready. STOP.
Do not mark a draft the user has not had the chance to edit.

## Step 5: Marking loop
Each time the user says "mark it" or "mark again": run the marker
agent with the folder path. Show the overall mark, the
classification, the per-criterion table and the top 3 changes,
and name the feedback file it saved.
- Below 70: tell them to revise and say "mark again". STOP.
  Never edit essay-draft.md yourself.
- 70 or above: say the essay is marked at a First and the
  workflow is complete.

## Rules for the whole workflow
- Harvard (Cite Them Right) referencing, UK English.
- Only sources verified by source-checker are ever cited.
- Never skip the plan-approval stop, and never write or rewrite
  the user's essay after the first draft.
