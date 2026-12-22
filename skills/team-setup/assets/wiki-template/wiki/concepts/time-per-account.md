```yaml
type: concept
slug: time-per-account
title: "Time per account — where the team's hours go"
status: draft
last_updated: {{DATE}}
linked_pages: [accounts, single-source]
```

# Time per account

> Optional, off until the lead fills the settings below. It answers two questions: what does each account cost us, and when in the year will we lack capacity. It is an **estimate from traces**, not a timesheet. It serves the load per account and the team's capacity, **never the evaluation of a person**.

## How it works
- Each member's morning routine computes **its own member's** day, from that member's own traces. A run never reads a teammate's mailbox.
- Traces and their weight (the lead sets them; the values are starting points):

| Trace | Counted as |
|---|---|
| Meeting in the ~~calendar | its real duration, plus the preparation time below for an external meeting |
| Mail sent | a flat number of minutes |
| Chat message sent | a flat number of minutes |
| Task closed | a flat number of minutes |
| Working session with Claude | its active duration |

- **Attachment to an account**: first the mail domains of the people involved (`mail_domains` on the account card), then keywords (the slug, the title, `keywords` on the card). A trace with no account is filed by activity: product, strategy, tooling, team, other.
- **A minute counts once**: a mail or a task done during a meeting or a session already counted adds nothing; parallel sessions share the time.
- **Invisible work** (thinking, unplanned calls) is a coefficient applied on top, not something anyone has to record.
- The computation follows **Estimate time per account** in [[procedures]], with code, never by adding figures by hand.

## Settings (the lead fills them)

| Setting | Value |
|---|---|
| Minutes per mail sent | |
| Minutes per chat message sent | |
| Minutes per task closed | |
| Preparation and follow-up per external meeting | |
| Invisible-work coefficient | |
| Weekly capacity per member (hours on accounts) | |

## Where it lives
- Data: `wiki/reports/time-per-account/<name>.csv` (day, account or activity, source, minutes). Raw minutes; coefficients are applied when reading.
- Views, always computed from the file: the "Time per account" section of the day's sweep page, the weekly account update, the capacity view. Never a retyped figure.

## What we know
- A member whose file is late is a hole in every account's cost. The routine catches up its own member's days in the run, and shows "N of M up to date" at the top of the report.
- Revenue per hour for an account = the amount on its card spread over the contract period, divided by the hours.
