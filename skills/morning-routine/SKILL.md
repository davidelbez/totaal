---
name: morning-routine
description: Runs or sets up a member's morning routine — sweeps mail, calendar, CRM, chat, tickets and meeting transcripts into the wiki, prepares tomorrow's meetings, does what it can do itself, prepares to the end the actions that need a go-ahead, and delivers one report that starts with the few decisions only the member can take. Also applies the member's replies to that report, and lets each member keep, remove or change every element of their routine. Use on "run my morning routine", "morning report", "what's new this morning", "set up my routine", or when the scheduled morning task fires.
---

# Morning routine

What runs is the **trunk** in the wiki: `wiki/routines/morning.md`. It is canonical once installed, and the company adapts it there. This skill explains how to run it well, how to set it up, and how to apply the replies. Never copy the trunk into a scheduled prompt.

## Run it (interactive or scheduled)
1. Open the wiki: follow **Open the wiki** in `wiki/procedures.md` (`<name>`, `routine`), including the context it lists.
2. Read `wiki/routines/morning.md` and `wiki/preferences/<name>.md`. Every element of `wiki/routines/routine-elements.md` runs unless the member's `## My elements` table removes or changes it, with a date and a reason. Single-owner elements run only for their owner. The member's three priorities order the work and the report.
3. Start with yesterday: the previous run, its report, the member's replies. Each instruction given becomes a line of today's checklist (**Build the run checklist** in `wiki/procedures.md`).
4. Execute the phases in order, the tuning included (step 7 of the trunk) unless the member keeps it as a separate task. Gather independent sources in parallel with sub-agents in one message; each brief carries the rules it needs and the full paths, because sub-agents do not read the trunk.
5. Unattended: never stop on a question. Take the most reasonable reading, write which one, and put the decision in the report.
6. Close with the roll-call: each element due is held, degraded or not held. Replay what can be before reporting.

## What makes the sweep trustworthy
- **Watermarks, not fixed windows**: each account is swept from its `scanned_until` date. A fixed 24-hour window turns a missed run into a permanent gap.
- **Received and sent**, account by account. "Scanned, 0 signal" is written per account; a portfolio-wide zero is a suspect sweep.
- **Prove every zero**: state the total, the filter, the excluded count, then the conclusion. A tool that failed or was never called means "unknown".
- **Get the date from the system clock.** Convert tool timestamps to local time and say so.
- **The proof of the sweep is written once**, in the day's sweep page (`sources/YYYY-MM-DD-sweep-<name>.md`), never in the journals.
- **Do, don't recommend**, whatever the routine can do itself (file an attachment, digest a transcript, update a card, create a ticket after a duplicate search). Read the level of each type of task in `wiki/concepts/autonomy.md`, and log what was done without prior approval.
- **Test a doubt a test can lift**, and **repair a limit by another rung** of the tool ladder, then replay the phase. The report gives results; "Limits" holds only what stayed impossible after a second way.

## The report
Rendered inline in the conversation (or the format the preferences page asks for). Order:
0. **New personal plugin build**, when there is one: the files and the one action (install, check enabled).
1. **Only you** — at most 5 points: a decision only the member can take, with the question and the default applied without an answer (structural-debt items that concern the member come first).
2. **To launch on your go-ahead** — every action prepared to the end (the draft with its recipient and link, the invitation ready, the CRM write described): Approve · Adjust · Later · Not interested · Already done.
3. **Done alone by Claude** — actions of the autonomy journal still without feedback: Ok · To correct · Not alone, and a comment.
4. Today's and tomorrow's meetings with prep pages · the team's priorities.
5. Captured and done this morning — one line + link per account.
6. Shipped (always shown; if nothing, the command that proved it).
7. What teammates asked you.
8. Your tasks (overdue first, with age) · deals.
9. Watch list.
10. **Limits** — what could not be done, the second way tried, the result.
11. **Could this run have been better?** — 3 to 5 points: missed, why, fix.
Every topic has a reply field; all replies come back in **one** message.
- **Every task listed arrives with its action prepared** in block 2, or is reported done. A task shown without a prepared action is a hole in the roll-call.
- A proposal a third party would see is worked to the end, fed with everything the wiki and the tools hold on the account. A heavier run is an acceptable price; a thin proposal is not.

## Apply the replies (next turn)
- **Approve** → create the task in ~~task tracker / ~~CRM with the title format of its owner (copy the style of their last completed tasks; 2–6 word title, 2–5 bullet description: what, key date, origin, who is copied). Show the exact title before creating when the person is present.
- **Adjust** → apply the member's words to the prepared action, then treat it as approved if they said so.
- **Later** → write nothing; it is not a rejection.
- **Already done** → close it, with where it was done when known.
- **Ok · To correct · Not alone** on a "Done alone" line → **Record feedback on an action** (`wiki/procedures.md`). "Not alone" sets the type back to Propose at once; "to correct" becomes a rule in the domain skill when it will come back.
- A sentence that changes what Claude may do alone ("do it alone from now on", "ask me first") → the register of `wiki/concepts/autonomy.md`, with the member's words.
- A priority reordered, an element kept, removed or changed → the member's own preferences page.
- **Not interested** → one line in `registers/rejected-recommendations.md`.
- An instruction typed in a line wins over the block header.
- Preference answers → the member's own preferences page only.
- Commit with the three writes.

## Set it up for a member
- Ask the member's three priorities, among the areas the lead listed. Show the catalogue of elements once: silence means Keep; in doubt, Keep.
- Create a **cloud** scheduled task with the pointer prompt (`team-setup/references/scheduled-prompts.md`), weekdays, spaced from other tasks. Record its time in the preferences page and in `wiki/routines/routines-index.md`. The tuning runs inside it by default: one task per member.
- Steps that need the browser (a tool with no connector) go in a small separate task on the member's computer.
- Before the first run, load `environment-check`: a routine without the member's connectors produces an empty report.
