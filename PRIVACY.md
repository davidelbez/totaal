# Privacy policy — Totaal

Last updated: 2026-12-22

Totaal is a Claude plugin made of instructions (skills) and Markdown templates. It has no server, no account and no analytics of its own. The authors of Totaal receive no data from anyone who uses it.

## What it reads
When you ask Claude to, Totaal reads your company's tools through the connectors you choose to connect (for example email, calendar, CRM, chat, meeting recorder), with your own permissions. This can include personal data such as the names, roles and email addresses of clients and colleagues.

## What it stores, and where
Totaal writes what the team learns into a company wiki: Markdown files in a private Git repository that your company creates and owns, usually on GitHub. That can include contact pages (name, role, organisation, work email) and summaries of exchanges. Nothing is stored anywhere else.

The wiki also keeps two journals about Claude itself: the actions it did without prior approval (what, for whom, the proof, how to undo it, the member's feedback) and the rules of the wiki that stopped useful work. They name the member concerned and may quote their answer to Claude in a few words. A third page keeps, in the same way, what the team taught Claude: the correction or instruction, who gave it and when. To write it, the tuning rereads the member's own sessions with Claude and the chat threads where they corrected it. Everyone who can access the wiki can read these pages.

If your company turns on the optional estimate of time per account, each member's routine reads **that member's own** calendar, sent mail, chat, task activity and working sessions with Claude, and stores minutes per day, per member and per account in the wiki, where the team can read them. It is off by default. It is meant for the cost of an account and the team's capacity, and by rule never for the evaluation of a person.

By rule, the wiki never stores: personal data about colleagues beyond their role, HR matters, health information, named performance evaluations, salaries, bank details or secret values such as passwords and API keys.

## What it sends
Its only network traffic is git (fetch, commit, push) to your company's own wiki repository. It makes no other network calls and sends no telemetry.

## Retention and deletion
Your company decides how long the wiki keeps anything. Delete a page or the whole repository, and the data is gone from Totaal's side; Totaal keeps no copy.

## Your choices
You choose which connectors to connect, who can access the repository, and what the wiki may contain (see the hard-rules page created at setup). By default Claude never sends or publishes on anyone's behalf without that person's go-ahead on the final version. A direct order to send ("answer her", "send it") counts as that go-ahead. This is a default you can change: each member can let one named type of message leave in their own name, one type at a time. A price, a contract, a deletion, a release and a security decision are approved case by case. Claude's permission prompts stay on: Totaal never answers them in advance and never turns them off. Each decision is written in your wiki, can be taken back at any time, and every action done that way is logged. Claude can widen this by itself only for internal and reversible work, from the team's feedback; for a send, it can only propose. Claude also has its own limits, for example on signing, paying or typing a password: they come from Claude, not from Totaal.

## Contact
Questions about this policy: open an issue at https://github.com/davidelbez/totaal/issues
