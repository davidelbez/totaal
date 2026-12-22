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
4. `git add` the listed files only, never everything at once. Commit with the message and body.
5. In simple mode, `git pull --rebase origin <main>`. On a conflict, read both versions and merge by meaning.
6. `git push -u origin <branch>`. Retry once on a network error. Never force-push.
7. Prove it landed: `git ls-remote --heads origin <branch>` shows the same commit as `git rev-parse HEAD`. Otherwise report "push not verified".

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
Actions: ingest, query, lint, bootstrap, schema-evolve, note, update, audit, setup, restructure, decision, arbitration, routine, onboarding, skill_update_needed, skill_update_processed, tuning, review. `skill_update_needed` is the queue the evening tuning reads.

## Check a journal line
Before adding a line to a journal, search that journal for the line's identifying details: email addresses, quoted subjects, ticket numbers, ids.
- The same fact is already there → do not add it.
- The line says something is missing or unanswered, or reopens a resolved item, while the journal shows the opposite → check the system of record first.
- No journal file → say so. It does not mean "no duplicate".

## Expire recommendations
In `wiki/registers/recommended-tasks.md`, move each open item whose `added` date is more than 14 days old to `wiki/registers/recommended-tasks-archive.md`, under `## Expired without a decision — <date>` and the member's name. No date on the item → use `git blame`; still unknown → leave it. An expired item is not a rejection. Report how many moved and how many had no date.

## Rotate the log
Keep in `wiki/log.md` the current month and the last 7 days of the previous month. Move older entries to `wiki/log/YYYY-MM.md`, skipping those already there. List any moved `skill_update_needed` entry as a checkbox in `wiki/log/archives.md`. Count entries before and after: kept + moved must equal the total, or restore the file and report it.

## Lint
Write the result in `wiki/reports/lint/lint-YYYY-MM-DD.md`, with the number of pages read. Say what was not checked, never "0 block" for it.
**Block** (fix before closing):
- frontmatter that is unclosed or is not valid YAML, including an unquoted value starting with `{`;
- a relative link in a page or in the index whose target does not exist (examples in code aside);
- `wiki/index.md` missing; `wiki/hot.md` above 800 words;
- a leftover conflict marker in any file.
**Quality** (list, fix when obvious):
- a page missing from the index, or linked from nowhere;
- a page under 50 words, registers aside;
- a file name that is not a lowercase slug, or a `slug` that differs from it;
- an account without `last_interaction` or `scanned_until`, or swept more than 21 days ago: re-sweep it, it is not "calm";
- no log entry for 30 days.
Skip `reports/`, `skills/`, `plugins/`, `log/` and `templates/` for the page checks.

## Bump a plugin version
Once a day, on main only (evening tuning in simple mode, daily arbitration in team mode). For each plugin whose skills changed, read its version on main and on every `origin/run/*` and `origin/session/*` branch, take the highest and add 1 to the last number. Write it in `wiki/plugins/<plugin>/.claude-plugin/plugin.json` and commit before building.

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
