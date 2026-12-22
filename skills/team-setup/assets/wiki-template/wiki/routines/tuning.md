```yaml
type: routine
slug: tuning
title: "Tuning — the trunk"
status: active
last_updated: {{DATE}}
```

# Tuning — the trunk

> The improvement loop. It turns the sessions and corrections since its last run into skill patches, routine changes and autonomy levels, and gets the company plugins ready to ship.
> **Where it runs**: by default as the last collecting phase of each member's morning routine ([[morning]], step 7): one scheduled task per member instead of two, and nothing waits on a second slot. A team that wants a correction shipped a day earlier in team mode keeps it as its own task on weekday evenings (example: 18:12); the member's `tuning` element says which. The steps are the same.

## Step 0 — Continuity
Compare the task's last run with the last `tuning` log entry. A run that left no trace has four usual causes: machine asleep (local tasks), killed at dispatch, account quota hit, limit on concurrent scheduled tasks. Widen the window to every missed day.

## Step 1 — Read the sessions, in two stages
- **The window starts at the last watermark written, never at "yesterday".** The tuning note of each run ends with `Watermark: <date and time>` (the update time of the most recent session read). Without a reading, it does not move.
- **Named coverage**: one line per session or conversation of the window (title, date, state: read in full, member's turns only, partial, not read and why). Partial or not read: it stays in the next run's window. A run that says "sessions read" without that list has not proven it.
- **End of thread**: read the last message of each conversation. An action left blocked, or a question from Claude the member never answered, goes to the report under "To launch on your go-ahead".
1. **Stage 1 (cheap)**: list the sessions of the window with the member's turns verbatim, using the session-history tools available to this run (past-conversation search, session transcripts on the member's computer), plus the log's entries and digests. Flag heavy sessions. A run that cannot read sessions says so and works from the log and digests — never as "no signal".
2. **Stage 2 (fine reading)**: a read-only sub-agent reads the flagged sessions in full — user turns, one line per tool call, tool errors in full — and returns at most 20 lines of signals. Stage 2 is never skipped; a skipped fine reading is never summarised as "no patch".
- Cover the **work done**, not only the skills invoked: for each session, which system was touched, and does that know-how have a home? If not, propose a new skill.
- Every tool error gets a verdict: patched · recurrence · noise · no home. Verdict count = error count.
- Every "I can't", "no access", "there is no" in a transcript is a patch candidate (see the tool ladder).

## Step 2 — Skills
Signals: (1) explicit user correction or a path Claude did not try; (2) a question whose answer is stable → hard-code it; (3) a coverage gap; (4) a tool used but undocumented; (5) a description too long or carrying rules; (6) **recurrence of a rule already written** → diagnose placement before adding text (skill not loaded? rule only in personal memory? buried in prose? no reread step?).
Also process every unprocessed `skill_update_needed` log entry, then log `skill_update_processed`.
Classes:
- **Minor** (example, word, trigger, tool, typo, shorter description keeping every trigger) → apply.
- **Catch-up / meta** (propagating a decision already taken and documented — cite it; fixing the tuning machinery itself) → apply, even unattended.
- **Structural** (changed decision rule, rewritten section, scope change, split/merge, removed trigger, new always/never) → into the report with the raw diff, and into `registers/structural-debt.md`.
Each patch = the four boxes: (1) story in a dated page; (2) that page linked from the domain summary's "What we know"; (3) one line in the skill = one rule + `[[link]]`; (4) a log entry ≤600 characters. **Check a skill patch** ([[procedures]]) before every commit.

## Step 2b — Autonomy, blockages, launches, habits
- **Autonomy**: follow **Review autonomy** ([[procedures]]). Raising a level, lowering it, creating the line of an `unlisted:` type: the tuning applies it itself to the register of [[autonomy]] (block and history) and reports it done. Never above a `ceiling:`, never a line a member lowered. A named type of message that has earned it is proposed to the member, once.
- **In the sessions read**: every sentence of a member such as "do it alone from now on", "ask me first", "why did you do that without me", "you could have done it" becomes a decision in the register if the session did not write it, and a feedback in the journal if it targets a logged action. An action done alone and not logged gets its line, `by: tuning (catch-up)`.
- **"To correct"** feedback becomes a rule in the domain skill (step 2), with a link to the journal line.
- **Blockages**: put a verdict on every open line of `wiki/reports/blockages/` — `false-block` (our rule or our wording stopped something the member wanted: fix the rule now), `legitimate` (the stop was right). Permission prompts and Claude's own refusals are not in this journal, and the tuning never proposes a way around them.
- **Launches**: **Review launches** ([[procedures]]), three at most, the most overdue first. Register in [[launches]] every novelty this run puts in service.
- **Habits**: add each exchange of the window to [[ai-education]], under its habit. A habit taught three times is signal 6 (a rule written and not applied).

## Step 3 — Package
- **Simple mode** (everything is on `main`): for each company plugin whose skills changed, bump to the highest version seen + 1 (**Bump a plugin version** in [[procedures]]), commit the bump, then build each changed plugin once in a scratch folder to prove it packages (delete a bad package). When the tuning runs inside the morning routine, step 8 of that routine presents the member's new build in the same report.
- **Team mode**: the day's patches are still on their branches, so do not bump here. List the changed plugins in the report; the daily arbitration bumps them after it merges.
- Never package from a stale base (see **Open the wiki**).
- Delivery to each employee is not done here: their own morning routine builds their personal version from `main` and presents it (morning step 8). One number always means one content.

## Step 4 — Routines
- Propose trunk changes as diffs. Check each scheduled task is still a **pointer**, not a frozen copy; if a task cannot be edited from here, give the exact prompt text to paste.

## Step 5 — Environment
- Compare each member's installed plugins (enabled?), connectors and tasks with the targets (target version = the version in `wiki/plugins/<p>/.claude-plugin/plugin.json` on `main`; for Totaal itself, the version the lead installed). List what teammates shipped that this member has not adopted, measured from their **last adopted** build, never from a version number.

## Step 6 — Close
- Exit guard: no stray standalone skill files; in simple mode every changed plugin was bumped and packages cleanly.
- Commit (on the run branch in team mode, on `main` in simple mode).
- **What could this run have done better?** A point that repeats becomes a patch to this page.
- Short report (its own block of the morning report when it runs there): at most 3 decisions waiting, at most 5 alerts, one line per area, the coverage list, the levels changed, the verdicts given. **No account topics in the tuning block** — they go to the account journal.
