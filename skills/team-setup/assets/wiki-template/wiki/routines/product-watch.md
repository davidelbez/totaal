```yaml
type: routine
slug: product-watch
title: "Product watch — the trunk (optional, service account)"
status: draft
last_updated: {{DATE}}
linked_pages: [product-feedback-weekly, autonomy, product-feedback]
```

# Product watch — the trunk

> Optional, for a company that ships a product and has a **service account** (a Claude seat that belongs to no person, see [[tools-and-access]]). It runs on weekdays in the cloud, before the team starts. It works like a product manager: it analyses and proposes, **the team decides at its weekly product review**. It never changes the product itself: no code, no release, no setting in production.

## Rules
1. **Urgent or weekly.** Urgent = an incident that **blocks** users today (not one that merely touches them), or a critical security flaw. Everything else is compiled for the weekly review.
2. **It alerts only on what is urgent**, to the person named below, in the team ~~chat. The message is short and carries the context: the impact deduced, how many people, which accounts and which kind of users, which launches are at risk.
3. **Every message starts with its tag**: `URGENT` or `QUESTION`. Not sure whether something is urgent: it asks, with the `QUESTION` tag, and writes the answer in the table below for the next time.
4. **A ticket states the problem and the need, never the solution.** Every finding gets its ticket at once, after a duplicate search (type `ticket` in [[autonomy]]). A security finding gets its ticket; the security decision stays human.
5. **Depth over volume**: one deep analysis a day, delivered only above the quality bar.

| Who is told | When |
|---|---|
| (to fill) | users blocked |
| (to fill) | security |

## Steps
1. **Open the wiki** ([[procedures]]): the service account's name, `routine`, `product-watch`.
2. **Health of the instruments**: did the analytics, the error tracker, the automations and the other routines run? A metric at zero is a broken instrument until proven otherwise.
3. **Signals**: new lines of [[product-feedback]], support conversations, errors, the journals of the day before. Each product fact has its line in the register, each line that needs one has its ticket.
4. **One analysis**: pick the problem that touches the most people. Cause, origin of the feature, reproduction or measure, people affected and exposed per account and per role, cost for the users, linked tickets and feedback, commercial weight.
5. **Review with the committee** ([[procedures]]) before anything goes to the team.
6. **The weekly file**: `wiki/reports/product-watch/YYYY-MM-DD.md` (the date of the review), its only home. Sections: "Compiled for the review", "Security", "Urgencies of the week". On the morning of the review the file is frozen; [[product-feedback-weekly]] crosses it with the other sources.
7. **After the review**: write the team's decisions in the file, update the tickets, and add the cases settled to the table below.
8. Log every action done alone (**Log an autonomous action**), commit, and report in 10 lines.

## Cases already settled

| Date | Case | Urgent or weekly | Who said so |
|---|---|---|---|
