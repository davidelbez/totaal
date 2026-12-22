```yaml
type: concept
slug: tools-and-access
title: "Tools and access"
status: draft
last_updated: {{DATE}}
```

# Tools and access

> Every tool the company uses, how Claude reaches it (the tool ladder: connector → API → browser → human), and who grants access. The `environment-check` skill reads this table to tell each member what to connect.

| Category | Tool | Rung (connector / API / browser) | Connector status | Who grants access | Needed by roles |
|---|---|---|---|---|---|

## What we know
- Connectors first. A tool without a connector is reached with an API key from the secret store, then with the browser.
- Secret values never live in the wiki: write where the key is stored.
- **A permission prompt that keeps coming back** is solved by a higher rung, in this order: an API with its key in the secret store, then a connector. Never by letting Claude click freely without asking: the prompt is a guard, and a trapped page can influence an agent. This is about the application's own prompts: what the team lets Claude do without asking is set in [[autonomy]], and does not remove them.
- **Service account** (optional): a Claude seat that belongs to no person, for the routines nobody should carry (daily arbitration, weekly hygiene, product watch). Recorded here: its name, who administers it, which routines it runs. It proposes and the team decides ([[autonomy]]).

## Repeated permissions — cases
| Date | What kept asking | How it was solved | Page |
|---|---|---|---|
