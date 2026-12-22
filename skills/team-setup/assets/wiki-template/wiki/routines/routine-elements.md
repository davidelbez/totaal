```yaml
type: routine
slug: routine-elements
title: "Morning routine — the catalogue of elements"
status: active
last_updated: {{DATE}}
linked_pages: [morning, tuning, autonomy]
```

# Morning routine — the catalogue of elements

> Every element of the morning routine, one per line, each with a stable id. The trunk ([[morning]]) says how an element runs; this page says what exists. Each member sets each element in their preferences page, table `## My elements`. It also gives every run its checklist: nothing is forgotten, and what was skipped is named.

## Three settings

| Setting | Effect |
|---|---|
| **Keep** (or silence) | the element runs as the trunk describes |
| **Remove** | the element does not run; the reason and the date are written, and it is never asked again |
| **Change** | the element runs with the member's instruction (scope, form, threshold, time); the instruction wins over the trunk's default, never over a hard rule (proving a zero, the acts that wait for approval, the out-of-scope content) |

- **In doubt, Keep.** A run never writes Remove on a member's behalf. An uncertain setting stays Keep, and the member's next report shows their table once so they can remove or change.
- A **single-owner** element runs only for its owner. Another member can keep it as a read-only line: they read the owner's result.
- A `required` element cannot be removed.

## The member's priorities steer the whole routine
Each member has **three priorities, ranked**, in their preferences page (`## My priorities`), chosen among the areas the lead listed at setup (for example: accounts, users and support, product, growth, acquisition, security). The run orders its work and its report on them.
- The member reorders them when their week changes. There is no separate "priority of the week".
- When the owner of an area is away, the routine of the member who covers proposes moving that area to priority 1, and proposes the usual order again when they are back.
- The report shows the team's priorities in one small table. Only the member's own row can be changed from their report.

## The checklist and the roll-call
- At the start: **Build the run checklist** ([[procedures]]) crosses this page with the member's table and yesterday's instructions, and gives the list of elements due, with their instructions.
- At the end: each element due is marked **held**, **degraded** (what is missing) or **not held** (why). That roll-call is the log entry of the run and the completeness check of the report. An element due and absent from the roll-call is a problem to report.

## Collecting and writing

| Id | Element | Default | What can be changed |
|---|---|---|---|
| `yesterday` | Reread yesterday's run, its report and the member's replies; each instruction becomes a checklist line with its proof | required | depth (one or two days back) |
| `open` | Open the wiki, read the context, build the checklist | required | — |
| `tasks` | The member's open tasks, their section of the tasks page | on | source, horizon shown |
| `calendar` | Today's and tomorrow's external meetings | on | accounts covered |
| `meeting-prep` | A prep page for each external meeting of the next working day | on | meeting types, figures included or not |
| `mail` | Mailbox sweep, received and sent, account by account | on | accounts covered, window |
| `chat` | Chats, group threads and channels | on | threads and channels named |
| `meetings` | Recordings and transcripts digested | on | spaces covered |
| `tickets` | Notable tickets, weekly trend | on | alert threshold, cover when the owner is away |
| `releases` | What shipped since the last run | on | — |
| `teammates` | What colleagues asked the member and is still open | on | — |
| `renewal-pass` | After each new journal line: renewal and expansion signals routed, a dated next action proposed for each deal without one | on | accounts covered |
| `meetings-booked` | No active account without a dated next meeting; recurring series renewed before their last occurrence | single owner | accounts covered, rhythm |
| `time-per-account` | The member's time per account for the day ([[time-per-account]]) | off until the lead fills the settings; then required | — |
| `time-check` | Is every member's time file up to date? The member's own days are caught up in the run | with `time-per-account` | — |
| `deals` | Deals: stage moves on a clear signal, next action dated | single owner | read-only for others |
| `systems-health` | Did the instruments run, not only what they say | single owner | — |
| `tuning` | The tuning, as the last collecting phase ([[tuning]]) | on | which parts, which sessions read; or moved to its own evening task |
| `education` | Exchanges with Claude compiled into habits ([[ai-education]]) | on | — |
| `launch-reviews` | Reviews due in [[launches]], three at most | on | — |
| `environment` | Plugins installed, enabled and current; connectors; scheduled tasks | on | lateness threshold |
| `limits` | Every limit of the run is repaired by another way and the phase replayed; what remains is in "Limits" with the way tried | required | — |
| `verify` | Self-review against the known error classes, then the read-only verifier | on | — |
| `commit` | One commit of the run's branch, with the roll-call | required | — |
| `alert` | One alert to the team chat if something failed | on if a channel is set | channel |

## Sections of the report

| Id | Section | Default | What can be changed |
|---|---|---|---|
| `r-only-you` | Only you: at most 5 points, each with its question and its default | required | — |
| `r-go-ahead` | To launch on your go-ahead: every prepared action | required | cap on the number shown |
| `r-done-alone` | Done alone by Claude: actions waiting for feedback | required | — |
| `r-meetings` | Meetings, with their prep pages | on | position |
| `r-priorities` | The team's priorities | on | — |
| `r-captured` | Captured this morning, per account | on | accounts |
| `r-shipped` | What shipped | on | — |
| `r-teammates` | What teammates asked | on | — |
| `r-tasks` | My tasks, each with its prepared action | on | horizon |
| `r-deals` | Deals | owner | — |
| `r-watch` | Watch list | on | — |
| `r-limits` | Limits: what could not be done, the way tried, the result | required | — |
| `r-better` | Could this run have been better? | required | — |
