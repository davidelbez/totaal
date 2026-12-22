```yaml
type: routine
slug: morning
title: "Morning routine — the trunk"
status: active
last_updated: {{DATE}}
```

# Morning routine — the trunk

> This page is what every member's morning scheduled task executes. The task prompt is only a pointer: "read wiki/routines/morning.md and wiki/preferences/<me>.md, then run". Never copy this procedure into a prompt: the copy goes stale and wins.
> Every element below has an id, listed in [[routine-elements]]. Elements are ON by default. A member removes or changes one in the `## My elements` table of their preferences page, with a date and a reason. Silence means the element runs.
> **Single-owner elements** act on a shared object (one CRM pipeline, one shared system). They run for exactly one person, so two runs never act twice. Owners (filled at setup):

| Element | Owner |
|---|---|
| `deals` | (to fill) |
| `systems-health` | (to fill) |
| `meetings-booked` | (to fill) |

## Guards (read before step 0)

- **Self-check**: is my prompt a pointer or a frozen copy of this procedure? If it is a copy, run THIS page instead, phase by phase, and report the drift at the top of the report. Only the running task can see its own prompt.
- **Continuity**: compare the last run date in `wiki/log.md` with today. If runs were missed, widen every window to cover the missed days.
- **Date**: take it from the system clock (`date`), never infer it. Convert tool timestamps (often UTC) to local time and say so.
- **Do the work, then report it.** The action rule of the constitution applies to this run. Read the level of each type of task in [[autonomy]]. What the run can do, it does and reports done; it never queues it as a recommendation.
- **Never stop on a question.** Take the most reasonable reading, write which one, put the decision in the report. A step that meets a permission prompt nobody is there to answer is skipped and named under "Limits".
- **Prove every zero**: a tool that failed or was never called means "unknown", never "nothing". State the total, the filter, the excluded count, then the conclusion.
- **Test a doubt that a test can lift.** A connection, a secret, a service, a setting: test it in the run, when the test changes nothing outside. The report gives the result of the test, never "nothing proves that".
- **Repair and replay** (`limits`): a connector in error, a closed session, an incomplete pagination or an unread page is repaired by another rung of the tool ladder, and the phase is replayed, before the report. Only what is still impossible after a second way goes to "Limits", with the way tried. A permission prompt or a "no" is not a limit to repair: the action stops there.
- **Name the lost phases**: connector never installed → note once; was working and now fails → incident; a tool not available in a scheduled run → name the phases that were lost.
- **Run independent gathering in parallel** (sub-agents in one message). A sub-agent's brief carries the rules it needs and the full paths: sub-agents do not read this page.

## 0. Yesterday first (`yesterday`)
- Reread yesterday's run, its report and the member's replies and comments. Apply the replies that were not applied.
- Each instruction the member gave yesterday (in the report, in a session, in a comment) becomes one line of today's checklist, closed with its proof.
- What yesterday's run found undone is done now, not listed again.

## 1. Prepare (`open`)
1. Attach the wiki repository, clone it, and follow **Open the wiki** in [[procedures]] as `<me>`, `routine`. Work only in that folder and branch.
2. Read the context it lists and `wiki/preferences/<me>.md`: the three priorities and the table of elements.
3. **Build the run checklist** ([[procedures]]). The member's priorities order the work and the report.

## 2. Tasks (`tasks`, ~~task tracker / ~~CRM)
- Pull ALL my open tasks with pagination and a full count. Regenerate only my section of `wiki/entities/team/tasks.md` (created on first use, one `## <member>` section each): one line per task, verbatim title, link to the tool, due date. Never edit another member's section. This section is the only place in the wiki where my tasks are listed ([[single-source]]).
- A box I ticked in the wiki while the task is still open in the tool becomes a "close it in the tool" line of the report, never a direct close.
- **Every task that reaches the report arrives with its action prepared** (see the report, "To launch on your go-ahead").

## 3. Calendar and meeting prep (`calendar`, `meeting-prep`, ~~calendar)
- For each external meeting of the next working day: one prep page in `entities/accounts/<status>/<slug>/meetings/YYYY-MM-DD-<slug>.md` (logistics, goal, agenda, talking points, what is decided already). The same page receives the minutes afterwards.
- Write prep AFTER step 4, so already-settled topics are not presented as open.
- `meetings-booked` (single owner): no active account without a dated next meeting; a recurring series is renewed before its last occurrence.

## 4. Account signals (`mail`, `chat`, `meetings`, `tickets`, `releases`, `teammates`)
- **Window = each account's watermark** (`scanned_until`), never a fixed 24h: a fixed window turns a missed run into a permanent gap.
- **Mail**: received AND sent, account by account. A portfolio-wide "0 external signal" is a suspect sweep, not a quiet day.
- **The proof of the sweep is written once**, in `wiki/sources/YYYY-MM-DD-sweep-<me>.md`: mailbox, window, accounts scanned, "scanned, 0 signal" included. **Never in a journal**: a journal receives signals only ([[single-source]]).
- **Chat**: 1:1, group, meeting chats and channels. List chats without a title too: a search by name does not find them.
- **Meetings**: digest transcripts with the meeting-digest method (catch-up by difference, never the AI recap).
- **Tickets**: notable tickets to journals; trends compare two disjoint 7-day windows, in the users' words.
- **Releases**: what shipped since last run, in two plain lists (features, fixes), naming the accounts that asked for them when known.
- **Teammates' requests**: what colleagues asked me over the last 2–3 weeks and is still open.
- Then for each account touched: journal line(s), card summary if the state changed, contact pages fed, `scanned_until` and `last_interaction` updated, product-feedback lines, a ticket for each product fact that needs one (after a duplicate search).
- `renewal-pass`: after each new journal line, route renewal and expansion signals to the card, and propose a dated next action for every deal that has none.
- Attachments seen in an exchange are filed on the shared drive and listed in the card's `## Key documents`.

## 4b. Time per account (`time-per-account`, `time-check`)
- Only when the settings of [[time-per-account]] are filled. Follow **Estimate time per account** ([[procedures]]) for my own days since my last line, then check every member's file: mine is caught up in the run; a colleague's delay is shown at the top of the report as "N of M up to date".

## 5. Deals (`deals`, single owner, ~~CRM)
- Stage moves on a clear signal are done directly, logged and announced. Every deal has a dated next action. Renewal cadence (90/60/30 days before contract end) produces prepared actions. Contract end and renewal decision are two distinct dates.

## 6. Health of shared systems (`systems-health`, single owner)
- Check that the instruments ran, not only what they say: when volume drops close to zero, every rate looks healthy.

## 7. Tuning (`tuning`, `education`, `launch-reviews`)
- Execute [[tuning]] here, as the last collecting phase, unless the member keeps it as a separate evening task (their `tuning` element says so).
- It runs before step 8, so that in simple mode the builds it produces are presented in this same report.

## 8. Is my environment up to date? (`environment`)
- **My personal plugins**: if `main` holds a newer version of any plugin in my `plugins:` than my last adopted build (preferences page), build only those (**Build plugins** in [[procedures]]) and present the files at the top of the report with the one action: install, then check each is enabled. Record the build as adopted only once I confirm.
- Compare installed plugins (and check they are **enabled**, not only installed), connectors and my scheduled tasks with the targets. **Propose** the changes, never apply them unasked. Missing connectors are proposed every time until connected or refused. A choice is stored in my preferences page so nothing is asked twice; a critical reminder at most once every 7 days.

## Before commit (`verify`, `commit`)
- **Roll-call**: mark each element of the checklist held, degraded or not held ([[routine-elements]]). Replay what is not held and can be.
- Self-review against the known error classes above. Optionally hand the diff to a read-only verifier sub-agent.
- **Check a journal line** ([[procedures]]) for every new journal line: already logged, or asserting an absence that the journal contradicts.
- **Log an autonomous action** ([[procedures]]) for each action of this run done without prior approval, and **Log a blockage** for each rule of the wiki that stopped useful work.
- **Expire recommendations** ([[procedures]]) (lines older than 7 days are archived, not counted as rejections).
- Update index, log (one entry with the roll-call), rewrite `hot.md`.
- **Commit** ([[procedures]]) with the message `routine: morning <me> <date>` and the roll-call as body.

## 9. The report (`report`)
Format: the one the preferences page asks for (inline by default; a page when the member prefers one, with its link at the top). Order:
0. New personal plugin build, when there is one. "Time files: N of M up to date", when one is late.
1. **Only you** — at most 5 points. A decision only I can take (a price, a contract, a commitment, a security or privacy choice, words only I have): the question, and the choice Claude recommends. Nothing is committed until I answer. Structural-debt items from `registers/structural-debt.md` that concern me come first.
2. **To launch on your go-ahead** — every action prepared to the end: the draft with its recipient and its link, the invitation ready, the CRM write described. Each with **Approve · Adjust · Later · Not interested · Already done**. An approval is answered by "ok", never by more work from me.
3. **Done alone by Claude** — the actions of the autonomy journal still without feedback, each with **Ok · To correct · Not alone** and a comment field.
4. Today's and tomorrow's meetings, with their prep pages · the team's priorities.
5. What was captured and done this morning (per account, one line + link).
6. What shipped (always shown; if nothing, the command that proved it).
7. What teammates asked me.
8. My tasks (overdue first, with their age) · deals.
9. Watch list.
10. **Limits** — what the run could not do, the second way tried, the result.
11. **Could this run have been better?** 3–5 points: what was missed, why, the fix.

Rules of the report:
- **Every task listed has its line in block 2, or is reported done in block 3 or 5.** A task without a prepared action is a hole, counted in the roll-call. A decision of price or contract goes to block 1 with its question and a recommendation.
- A proposal that a third party would see is worked to the end, with all the context the wiki and the tools hold (the account's journal, the last exchange, what is already settled). A heavier run is an acceptable price.
- Every topic carries a reply field. All answers come back in ONE message, applied on the next turn. A line's own instruction wins over the block header.

## 10. Alert (`alert`)
- Only if something failed: one card to ~~chat. Nothing is sent otherwise.

## Prepared actions and inferred tasks — rules
- **What Claude can do never enters a queue.** It is done in the run and reported done (block 3 when it was done without prior approval, block 5 otherwise), according to its level in [[autonomy]].
- A task inferred for a person (from mail, transcript, ticket, cadence) is level 3 by default: it goes to `wiki/registers/recommended-tasks.md` under the owner's section and to block 2 of their report, never straight into the tool. A task the member explicitly ordered is created at once. A ticket is created at once, after a duplicate search.
- Each line: `- [ ] <title> — owner, due, account, source (added YYYY-MM-DD)`. Unknown → "to confirm", never invented.
- Before proposing: dedupe against the queue and open tasks, search `rejected-recommendations.md`, and check other channels for the action already being done.
- Filter before display: is it the routine's own job (then do it)? Right owner? Can they do it? Does the source name someone?
- The choice is pre-set on Approve when the reader is the owner. Approve = create. Later = nothing written, never a rejection. Not interested = one line in the rejection register. Already done = closed, with where it was done when known.
- Never create a task for a teammate: propose it in their section.
