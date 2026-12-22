---
name: tuning
description: The self-improvement loop — turns user corrections and the sessions since its last run into skill patches, routine changes, autonomy levels and updated company plugins, so a correction never has to be given twice. It also reviews what was put in service and puts a verdict on every time Claude was stopped. Use on an explicit correction ("no, that's not it", "I already told you", "wrong again"), on "tune the skills", "run the tuning", "run the evening tuning", "update the plugin", "why does Claude keep doing this", and when the scheduled tuning fires.
---

# Tuning — never make the same mistake twice

Every correction a person gives is the most valuable signal the system receives. Tuning captures it in the right place, ships it in the next daily build, and checks it is not broken again. The scheduled version executes `wiki/routines/tuning.md` (the trunk), by default as the last collecting phase of each member's morning routine, or as its own evening task when the member prefers; this skill is the method behind it and the inline mode.

## Mode 1 — Inline, on a correction (right now)
Trigger: the person corrects Claude ("no", "that's not what I said", "I already told you X", or points to a path Claude did not try).
1. Fix the work first.
2. Find the one skill (or routine trunk) that should have prevented it.
3. Apply **one** patch with the four boxes (below), commit, log it.
4. Say in one line where the rule now lives.
If the rule already existed, this is **signal 6** — see placement below.

## Mode 2 — The scheduled run
Execute `wiki/routines/tuning.md`. The essentials it encodes:
- **The window starts at the last watermark written**, never at "yesterday", and the note lists every session of the window by name with its state (read in full, member's turns, partial, not read and why). A session not read stays in the next window.
- **Read the end of each thread**: an action left blocked or a question nobody answered goes to the member's report, prepared.
- **Read the raw sessions, not the log** — the log is a summary of a summary. Stage 1 lists sessions and the person's verbatim turns; stage 2 has a read-only sub-agent read the flagged sessions in full and return at most 20 lines of signals. Never skip stage 2; never summarise a skipped reading as "no patch".
- **Cover the work, not only the skills invoked.** Which system was touched in each session, and does that know-how have a home? If not, propose a new skill (load `skill-writer`).
- **Every tool error gets a verdict**: patched · recurrence · noise · no home. Every "I can't" or "no access" is a patch candidate: was the tool ladder walked?
- Process every unprocessed `skill_update_needed` entry, then log `skill_update_processed`.

## Signals
1. Explicit correction, or a path Claude did not try.
2. A question Claude asked whose answer is stable → hard-code the answer.
3. A coverage gap.
4. A tool or connector used but not documented in the skill.
5. A description that is too long or carries rules.
6. **A rule already written, broken again.** Diagnose placement before adding text: the rule is in a skill that was not loaded (move it, or add a pointer where it is needed) · it lives only in someone's personal memory (bring it into the shared skill) · it is buried in prose (promote it) · it is well placed but no step rereads it (patch the routine). Count full reads of very large pages as recurrence too.

7. **Feedback on what Claude did alone.** "Ok", "to correct", "not alone", and every sentence such as "do it alone", "ask me first", "you could have done it": **Review autonomy** (`wiki/procedures.md`) moves the levels of `wiki/concepts/autonomy.md`, applied directly and reported done. Never above a ceiling, never against a member's decision.
8. **A blockage.** Each open line of `wiki/reports/blockages/` gets its verdict: `false-block` (fix our rule now) or `legitimate`. Only rules of the wiki are in it: never permission prompts or Claude's own refusals.
9. **A launch due for review.** **Review launches**: measured at the source, verdict `kept`, `not-kept`, `silent` or `not-measurable`. `silent` is a failure.
10. **An exchange that teaches a habit** goes to `wiki/concepts/ai-education.md`, under its habit. Three exchanges on the same habit are signal 6.

## Classes
- **Minor** (example, word, trigger, tool name, typo, shorter description keeping every trigger) → apply.
- **Catch-up / meta** (propagating a decision already taken and documented — cite it; fixing the tuning machinery itself) → apply, even unattended. Without this class, a fix to the tuner waits for a validation that never comes and the loop closes on itself.
- **Structural** (changed decision rule, rewritten section, reordered workflow, scope change, split or merge, removed trigger, new always/never) → the person validates, one question at a time with the raw diff. Unattended runs never ask: the item goes to the report and to `registers/structural-debt.md`.

## A patch = the four boxes
1. The story in a dated wiki page.
2. That page linked from its domain summary's "What we know".
3. One line in the skill: one rule + `[[link]]`, with a dated marker comment in the body (e.g. `<!-- PATCH-<topic>-<date> -->`), never in the frontmatter.
4. A log entry: title + link, ≤600 characters.
Before committing, follow **Check a skill patch** in `wiki/procedures.md`.

## Shipping
- Sessions and routines never bump versions; they log `skill_update_needed`.
- Versions are bumped once a day, on `main` only: by the tuning in simple mode, by the daily arbitration in team mode (right after it merges the day's branches, so every patch of the day is in). Each employee receives their personal build through **their own morning routine** (step 8), which builds it from `main` and presents the files in the report.
- New version = highest version seen for that plugin on `main` and on every `origin/run/*` and `origin/session/*` branch, + 1. One number always means one content.
- Never package from a stale base (the branch misses commits of `main`).
- Any session may build a personal version at any time (**Build plugins** in `wiki/procedures.md`): it packages the current version on `main` for that person, without bumping. Present the `.plugin` files themselves — never "remember to reinstall".
- A member's plugin is derived from the reference plugin plus their preferences (skills removed); hand edits to an installed plugin are forbidden.

## Routines (the routine half)
- A scheduled task holds a pointer to its trunk; check it still does. A frozen copy is replaced by the pointer text, given for the person to paste if the task cannot be edited from here.
- Changes anyone makes are proposed to everyone (peer to peer). A version already proposed is not proposed again; refusals are respected; a critical reminder at most once every 7 days. Adoption is measured from the member's **last adopted build**, never a version number.
- **Extend before creating**: a phase added to an existing routine costs far less than a new scheduled task, which pays its start-up cost on every run. Every new-routine proposal carries that comparison.

## What the tuning itself puts in service
- A new skill, a rule that changes a behaviour, a routine phase: **Register a launch** in the same commit, with its goal, its measure and its threshold.

## Close
- "What could this run have done better?" — a point that repeats becomes a patch to the trunk.
- Short report: at most 3 decisions waiting, at most 5 alerts, one line per area. No account topics here: they go to the account journal.
