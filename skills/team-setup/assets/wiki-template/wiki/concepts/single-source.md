```yaml
type: concept
slug: single-source
title: "Single source — one home per piece of information"
status: active
last_updated: {{DATE}}
linked_pages: [accounts, autonomy, launches]
```

# Single source

## The rule
**Each piece of information has one home. Everywhere else, point to it (a `[[link]]`, a link to the tool, a view), never copy it.** A copy always ends up differing from its original: a due date, a contract end or a status that is right on one page and stale on three others.

## The homes — the register
**This block is the only place that says where things live.** People read it, and so does **Check single source** ([[procedures]]): at every commit, on the lines added, and at the daily arbitration or weekly hygiene, on the whole wiki.
- An entry with a `pattern` is checked. `level: blocking` stops the commit; `level: alert` is listed.
- `since`: a line or a dated page older than that date is not a breach (a photo from before the rule).
- A new type of information, or a new format that a routine reads back, **is added here in the same commit**. Otherwise nothing protects it.
- A justified exception carries `<!-- single-source:exempt -->` on the line and its reason in the commit body.

The lead adapts the homes at setup (where tasks live depends on the task tool).

```homes
- id: task
  information: A task, whoever owns it
  home: the task tool (~~task tracker); in the wiki, one line per task in the owner's section of entities/team/tasks.md, with its link to the tool
  elsewhere: a link to that line, never a copied checkbox
  pattern: '^\s*- \[ \] '
  in: wiki/entities/accounts/*, wiki/notes/*, wiki/reports/*
  except: wiki/entities/team/tasks.md, wiki/registers/*
  level: blocking
- id: contact-details
  information: Role, email, phone of a contact
  home: the contact's own page in contacts/
  elsewhere: a [[link]] to the page, never the address
  level: alert
- id: contract-dates
  information: Contract end, renewal decision, amount
  home: the properties at the top of the account card
  elsewhere: a link to the card; a portfolio page is a view, never a retyped table
  level: alert
- id: account-event
  information: An event on an account (mail, call, meeting, decision)
  home: one line + link in the account's journal
  elsewhere: a link; the card points to the journal and never copies its last entry
  pattern: '^\s*(Last entry|Previous entry)'
  in: wiki/entities/accounts/*
  except: wiki/entities/accounts/*-journal.md
  level: blocking
- id: sweep-proof
  information: Proof that a mailbox or a chat was swept (window, accounts scanned, "scanned, 0 signal")
  home: the day's sweep page sources/YYYY-MM-DD-sweep-<name>.md, and the card's scanned_until property
  elsewhere: nothing in a journal when there was no signal
  pattern: '^\s*- \*\*20\d\d-\d\d-\d\d \[sweep\]\*\*'
  in: wiki/entities/accounts/*-journal.md
  level: blocking
- id: renewal-and-risk
  information: Renewal status, expansion signals, risks of an account
  home: the matching sections of the account card
  elsewhere: a link; a contact page only says that a risk concerns it
- id: product-fact
  information: A bug, a friction, a request, a user feedback
  home: one line in registers/product-feedback.md (and its ticket, when there is one)
  elsewhere: a link; a journal says in one line that the account raised it
- id: autonomy-level
  information: What Claude may do alone, per type of task
  home: the register of concepts/autonomy.md
  elsewhere: the page that tells the story points to the line
- id: autonomous-action
  information: An action Claude did without prior approval, and the feedback on it
  home: reports/autonomy/YYYY-MM.md
  elsewhere: the report shows the open ones as a view
- id: blockage
  information: A rule of the wiki that stopped useful work, and the verdict on it
  home: reports/blockages/YYYY-MM.md
  elsewhere: a link
- id: launch
  information: Something new put in service, what is expected of it and its reviews
  home: one line in registers/launches.md
  elsewhere: a link from the page that describes it
- id: rule
  information: A working rule
  home: one line in the domain skill, with a [[link]] to the page that tells its story
  elsewhere: other skills point to it in one line; concepts/ai-education.md keeps the lesson, never a copy of the rule
- id: member-setting
  information: A member's priorities, routine elements, schedule, refusals
  home: their page in preferences/
  elsewhere: nothing; only the member, or a run acting on their reply, changes it
- id: time-per-account
  information: Time spent per account, per member and per day
  home: reports/time-per-account/<name>.csv
  elsewhere: views computed from the file, never retyped figures
```

## What we know
- The check reads only added lines at commit, so it never blocks a member on old content. The stock is treated by the arbitration or the weekly hygiene, a few pages per run.
- When two homes seem right, keep the one closest to the system of record and make the other a link.
