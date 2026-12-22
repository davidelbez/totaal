```yaml
type: concept
slug: procedures
title: "Procedures — how Claude operates this wiki"
status: active
last_updated: {{DATE}}
```

# Procedures — how Claude operates this wiki

> Claude carries these out itself with git and its file tools. There is nothing to install and no program to run. Skills, routines and scheduled tasks name a procedure by its title.
> `.wiki.json` at the repository root holds the settings: `org`, `org_slug`, `repo`, `mode` (`team` or `simple`), `main_branch`, `tools`. Below, **main** means the branch named in `main_branch`.
> A step that failed or was skipped is reported as such, never as a success.

## Open the wiki
Inputs: the member's first name, `session` or `routine`, and a short slug (the account or topic).
1. Take today's date from the system clock. Read `.wiki.json`.
2. Check that git knows the person (`git config user.name`, `git config user.email`). If not, set both in this clone only, with the person's own name and email.
3. `git fetch origin --prune`. If it fails, say so at the top of the answer and write nothing that depends on fresh state.
4. If the clone holds uncommitted changes, list them and settle them first. Never discard them.
5. Pick the branch:
   - **simple mode**: switch to main, then `git pull --ff-only origin <main>`.
   - **team mode**: work on `session/<name>/<date>-<slug>` or `run/<name>/<date>-<slug>`. If the branch exists locally or on origin, continue it. Otherwise create it from `origin/<main>`. In a clone that other runs share, give the branch its own working tree next to the clone (`git worktree add`).
6. In team mode, count the commits of `origin/<main>` missing from the branch. Above zero, the base is **stale**: do not bump or package plugins from it.
7. Do **Read the context**, below. Remember the folder and the branch: every later edit and commit uses them.

Names in branches and files are slugs: no accents, lowercase, hyphens for everything else.

## Read the context
1. Read `wiki/hot.md` in full.
2. In team mode, list the `origin/run/*` and `origin/session/*` branches not merged into `origin/<main>`, newest first: date, last message, files changed under `wiki/`. Read a colleague's page with `git show origin/<branch>:<path>`.
3. For each account named: find `<slug>.md` under `wiki/entities/`, read the card and the first dozen lines of `<slug>-journal.md`. Say when the account sits in `lost/`. No page found is not proof that nothing exists: search synonyms.

## Commit
Inputs: a message `action: object`, a body, and the exact list of files.
1. Check the current branch is the one opened. In team mode, stop if it is main: only the daily arbitration writes there.
2. If other files are already staged, unstage them. Nothing is lost.
3. If an existing skill or `wiki/log.md` changed, do **Check a skill patch** first.
4. Do **Check single source** on the lines added. A blocking breach is fixed before the commit.
5. The commit carries its own traces: the line of each action done without prior approval (**Log an autonomous action**), of each rule of the wiki that stopped useful work (**Log a blockage**), and of each novelty put in service (**Register a launch**).
6. `git add` the listed files only, never everything at once. Commit with the message and body.
7. In simple mode, `git pull --rebase origin <main>`. On a conflict, read both versions and merge by meaning.
8. `git push -u origin <branch>`. Retry once on a network error. Never force-push.
9. Prove it landed: `git ls-remote --heads origin <branch>` shows the same commit as `git rev-parse HEAD`. Otherwise report "push not verified".

## Check a skill patch
Look only at the lines added to existing `wiki/skills/*/SKILL.md` files (a brand-new skill is not checked line by line).
- One rule per line: at most one bold span and at most one `;` outside code.
- Each added rule carries a `[[link]]`, and the page it names exists in `wiki/`.
- Each new log entry is at most 600 characters.
Fix what fails before committing. A justified exception carries `<!-- short-format:exempt -->` on the line and its reason in the commit body.

## Update the index
For each new or changed page, keep one line in the right section of `wiki/index.md`: `- [Title](path/from/wiki.md) — summary`. Replace the line that has the same title; otherwise add it at the end of the section. Create the section if it is missing.

## Log an entry
Insert at the top of the entries in `wiki/log.md`: `## [YYYY-MM-DD] action | title with a [[link]]`, 600 characters at most.
Actions: ingest, query, lint, bootstrap, schema-evolve, note, update, audit, setup, restructure, decision, arbitration, routine, onboarding, skill_update_needed, skill_update_processed, tuning, review, autonomy, launch. `skill_update_needed` is the queue the tuning reads.

## Check a journal line
Before adding a line to a journal, search that journal for the line's identifying details: email addresses, quoted subjects, ticket numbers, ids.
- The same fact is already there → do not add it.
- The line says something is missing or unanswered, or reopens a resolved item, while the journal shows the opposite → check the system of record first.
- No journal file → say so. It does not mean "no duplicate".

## Expire recommendations
In `wiki/registers/recommended-tasks.md`, move each open item whose `added` date is more than 7 days old to `wiki/registers/recommended-tasks-archive.md`, under `## Expired without a decision — <date>` and the member's name. No date on the item → use `git blame`; still unknown → leave it. An expired item is not a rejection. Report how many moved and how many had no date.

## Rotate the log
Keep in `wiki/log.md` the current month and the last 7 days of the previous month. Move older entries to `wiki/log/YYYY-MM.md`, skipping those already there. List any moved `skill_update_needed` entry as a checkbox in `wiki/log/archives.md`. Count entries before and after: kept + moved must equal the total, or restore the file and report it.

## Lint
Write the result in `wiki/reports/lint/lint-YYYY-MM-DD.md`, with the number of pages read. Say what was not checked, never "0 block" for it.
**Block** (fix before closing):
- frontmatter that is unclosed or is not valid YAML, including an unquoted value starting with `{`;
- a relative link in a page or in the index whose target does not exist (examples in code aside);
- `wiki/index.md` missing; `wiki/hot.md` above 800 words;
- a leftover conflict marker in any file;
- a line of `wiki/registers/launches.md` without `goal`, `measure` or `threshold`;
- an entry of the register of `wiki/concepts/autonomy.md` without `id`, `task` or `level`, or with a level above its `ceiling`.
**Quality** (list, fix when obvious):
- a page missing from the index, or linked from nowhere;
- a page under 50 words, registers aside;
- a file name that is not a lowercase slug, or a `slug` that differs from it;
- an account without `last_interaction` or `scanned_until`, or swept more than 21 days ago: re-sweep it, it is not "calm";
- no log entry for 30 days.
Skip `reports/`, `skills/`, `plugins/`, `log/` and `templates/` for the page checks.

## Check single source
The homes are the block of `wiki/concepts/single-source.md`. It is the only list.
1. **At a commit**: look only at the lines added. For each entry that has a `pattern`, search the added lines of the files matching `in` and not matching `except`. A line older than the entry's `since` is not a breach.
2. `level: blocking` → replace the copy by a link to the home, then commit. `level: alert` → list it in the commit body.
3. An entry without a pattern is checked by reading: does an added line retype an address, a date, an amount or a status whose home is elsewhere? Then link instead.
4. **On the whole wiki** (daily arbitration, weekly hygiene): same search without the "added lines" limit, a few pages of the old stock per run. Report how many copies became links and how many remain.
5. A new type of information, or a new format a routine reads back, is added to the block in the same commit.
A justified exception carries `<!-- single-source:exempt -->` on the line and its reason in the commit body.

## Log an autonomous action
For every action done without a member's prior approval, one line at the end of `wiki/reports/autonomy/YYYY-MM.md` (created on first use, titled "Actions done alone — YYYY-MM"), in the same commit as the work:
`- [aut-YYYYMMDD-HHMM-xxx] YYYY-MM-DD HH:MM · by: <session or routine, member> · for: <member> · type: <id of the register, or unlisted:slug> · account: <slug or —> · did: <one sentence> · proof: <link, branch or id in the tool> · undo: <how to reverse it> · feedback: —`
- Read the type's level in `wiki/concepts/autonomy.md` first. `level: 0` → do not act, and say so. No line for the type → act if the action rule of the constitution allows it, with `unlisted:<slug>`.
- `xxx` is three random characters, so two runs never share an id. Never rewrite a line; only its `feedback:` field changes.

## Record feedback on an action
When a member approves or corrects a logged action (in a session, or in the "Done alone by Claude" block of their report), replace the `feedback: —` of that line by `feedback: <ok | to-correct | not-alone> · <member> · <date> · <their words, short>`.
- An action prepared for approval (level 1 or 3) gets its line when the member answers, with its feedback at once: approved as it was → `ok`; approved after a change → `to-correct`; refused as wrong → `not-alone`. "Later" and "Not interested" write nothing. That is how a type earns the next level.
- `to-correct` → the correction also becomes a rule in the domain skill, when it will come back.
- `not-alone` → set the type back to level 1 (Propose) in the register at once, with a row in its history.

## Review autonomy
At each tuning. For each type that has lines in the journals of the last two months:
1. Take its last 5 actions. 5 with feedback, at least 4 `ok`, no `not-alone`, and the actions are internal and reversible → from level 1 to 2. Never above `ceiling`, never a line a member lowered, never a level 3 or 4, never a send outside. Such a type meeting the same count → propose opening it, once, under "Only you".
2. Three `to-correct` in the last 5, or an incident the action caused → back to level 1.
3. An `unlisted:` type seen twice → create its line at level 2 if every action was internal and reversible; otherwise at level 1 with `ceiling: 1`.
4. Write each change in the register and in its history (date, type, before → after, "tuning", the journal lines). Report: one line per type changed, and the count of actions still without feedback.

## Log a blockage
When a rule of the wiki or of a company skill stopped work the member wanted, one line at the end of `wiki/reports/blockages/YYYY-MM.md` (created on first use):
`- [blo-xxxxxxxx] YYYY-MM-DD HH:MM · by: <member> · where: <cloud or computer> · rule: <page or skill, and the line> · what: <what was stopped, one sentence> · answer: <the member's words, or —> · verdict: —`
- Never for a permission prompt or a refusal by Claude: those are respected as they are, and this journal does not track them.
- A one-time "do it" goes in `answer:` and approves that action only. A decision for the next times goes in the register of `wiki/concepts/autonomy.md`, in the member's words, for one named type of task.
- The tuning fills `verdict:` with `false-block` (and corrects the wording of the rule) or `legitimate`.

## Register a launch
In the same commit as the novelty, one entry in the block of `wiki/registers/launches.md`:
`- id: … · what: … · type: … · launched: YYYY-MM-DD · owner: … · page: [[…]] · goal: … · measure: … · threshold: … · status: watching · verdicts: —`
`goal`, `measure` and `threshold` are mandatory. A measure is a source and a method precise enough to be replayed by another run.

## Review launches
1. List the entries whose review is due (day 7 and day 30 after `launched`, or the dates in `reviews`), for this owner. Three per run, the most overdue first.
2. Measure at the source named in `measure`. Never from memory.
3. Add `date, verdict, note` to `verdicts`: `kept`, `not-kept`, `silent` or `not-measurable`. Set `status` as `wiki/registers/launches.md` says.
4. `not-kept` or `silent` and the fix is within reach → fix it now, and add a review 7 days later. Otherwise it goes to the top of the report.

## Build the run checklist
At the start of a routine run.
1. Read the tables of `wiki/routines/routine-elements.md` and the `## My elements` table of the member's preferences page. Due = every element not set to Remove, with the member's instruction when set to Change; single-owner elements only for their owner; `required` elements always.
2. Add one line per instruction the member gave since the last run (report replies, comments, sessions).
3. Order the collecting by the member's three priorities.
4. At the end, the **roll-call**: each line is `held`, `degraded` (what is missing) or `not held` (why). Replay what can be. The roll-call is the body of the commit and of the log entry.

## Estimate time per account
Only when the settings table of `wiki/concepts/time-per-account.md` is filled. For one member, from their own traces, one day at a time since their last line.
1. Collect the day's traces: meetings held (real duration), mails sent, chat messages sent, tasks closed, working sessions with Claude (active duration).
2. Attach each trace to an account: mail domains of the people involved (`mail_domains` on the card), then keywords. No account → an activity (product, strategy, tooling, team, other).
3. Lay the traces on the day's timeline with code, never by adding figures by hand. A minute counts once: meetings first, then sessions, then flat weights only outside time already counted.
4. Append to `wiki/reports/time-per-account/<name>.csv`: `day,account_or_activity,source,minutes` (raw minutes; replace the lines of a day computed again).
5. Render the day's view in the sweep page. State what was not read: a source not read is a hole, never zero minutes.

## Review with the committee
Before a proposal that changes the product or the offer goes to the team, read it once from each seat and write one line per seat, then the points on which two seats disagree:
account manager (what clients will say) · sales (what it does to the pipeline) · IT and security (data, access, risk) · economics (cost and margin) · lead developer (feasibility, debt) · product manager (priority, measure of success) · user experience (what the user sees and understands).
The company adds or removes seats on this page. The committee informs; the team decides.

## Bump a plugin version
Once a day, on main only (the tuning in simple mode, the daily arbitration in team mode). For each plugin whose skills changed, read its version on main and on every `origin/run/*` and `origin/session/*` branch, take the highest and add 1 to the last number. Write it in `wiki/plugins/<plugin>/.claude-plugin/plugin.json` and commit before building.

## Build plugins
A personal build is one `.plugin` file per plugin of the person. Never build from a stale base.
1. Read `plugins` and `removed_skills` in `wiki/preferences/<name>.md`. To deliver an update, keep only the plugins whose version changed.
2. For each plugin, read `wiki/plugins/<plugin>/skills.txt`, one skill per line. Check that each skill exists in `wiki/skills/` and that no skill is listed by two plugins. Stop on an error and report it.
3. In a scratch folder outside the wiki, assemble: the plugin's `.claude-plugin/plugin.json` and `README.md`; `skills/<slug>/` copied from `wiki/skills/<slug>/` for each listed skill, minus the removed ones; `BUILD.json` with the commit, whether there were uncommitted changes, the date, the member and the removed skills; `MEMBER-PREFS.md`, which names the member and points to their preferences page.
4. Zip the **contents** of that folder, so that `.claude-plugin/plugin.json` sits at the root of the archive, and name the file `<plugin>.plugin`.
5. List the archive to check it: the manifest is at the root, the skills are exactly the expected ones, the size is above zero. Delete a file that fails and say which.
6. Present the files themselves to the person.

## Clean up working trees
After the daily arbitration has pushed main, remove each extra working tree whose branch is merged into `origin/<main>` and which has no uncommitted change. Keep and name the others.
