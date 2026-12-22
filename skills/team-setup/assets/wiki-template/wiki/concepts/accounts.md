```yaml
type: concept
slug: accounts
title: "Accounts — clients, prospects, partners"
status: active
last_updated: {{DATE}}
```

# Accounts

## What we know
- Each account has a folder `entities/accounts/<status>/<slug>/` from its first mention: a card, a journal, contacts, meetings.
- Status folders: `active`, `prospects`, `partners`, `lost`. A folder moves when the status changes; `[[links]]` do not break.
- The journal is newest first, one line per event, never a copied KPI. See the `account-journal` skill.
- Contract end and renewal decision are two distinct dates on every card. The card's properties are their only home: any other page links to the card ([[single-source]]).
- The card points to the journal and never copies its last entry. The proof of a mailbox sweep lives in the day's sweep page, not in the journals.
- `mail_domains` and `keywords` on the card attach a mail, a meeting or a session to the account.

## Accounts
- (listed here as they are created)
