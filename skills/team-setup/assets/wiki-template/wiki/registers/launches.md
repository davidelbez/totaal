```yaml
type: note
slug: launches
title: "Launches — what was put in service, and whether it works"
status: active
last_updated: {{DATE}}
```

# Launches

> **Everything new put in service gets a line here, in the same commit as the thing itself**: a new skill, a rule that changes a behaviour, a routine or a phase of a routine, an automation, a level opened in [[autonomy]]. The line says what is expected, how it is measured and when it is looked at. A fix of form (typo, link, rewording) gets no line. The test: should something happen differently tomorrow? Then one line.

## Reviews
- **Day 7 and day 30** after the launch, by default. Something that runs once a week takes the date of its first run as its first review.
- **Who**: the tuning of the owner. Lines whose owner has no tuning go to the lead's. Three reviews per run at most, the most overdue first (**Review launches** in [[procedures]]).
- **How**: measure at the source named in `measure`, never from memory, and write the verdict in the line.
- **Verdicts**, one word:
  - `kept` — the threshold is reached;
  - `not-kept` — it runs, but below the threshold;
  - `silent` — nothing proves it ever triggered. **This is a failure, not a quiet period**;
  - `not-measurable` — the planned measure does not work. The run fixes `measure` at once. Twice in a row counts as `silent`.
- **After the verdict**: `kept` at the last review → `status: validated`. `not-kept` or `silent` → `status: to-fix`; the run makes the fix when it is within its reach, then adds a review 7 days after the fix. Otherwise the line goes to the top of the report. Abandoned → `status: withdrawn`, with the reason.

## Fields of a line
`id` (kebab-case) · `what` · `type` (skill, rule, routine, automation, autonomy) · `launched` (date) · `owner` · `page` (the page that describes it) · `goal` (what must change, one sentence) · `measure` (source and method, precise enough to be replayed) · `threshold` (what counts as kept) · `reviews` (optional, default day 7 and day 30) · `status` (watching, to-fix, validated, withdrawn) · `verdicts` (date, verdict, note).
A line without `goal`, `measure` or `threshold` is refused by the lint.

## The register

```launches
```
