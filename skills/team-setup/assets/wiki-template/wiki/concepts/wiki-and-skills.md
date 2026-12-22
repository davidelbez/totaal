```yaml
type: concept
slug: wiki-and-skills
title: "Wiki and skills — how this system works and improves"
status: active
last_updated: {{DATE}}
```

# Wiki and skills

## What we know
- Three levels of knowledge, all in the wiki: the index (level 0) → one domain summary page per domain with "What we know" (level 1) → dated detailed pages (level 2).
- A skill holds rules, one per line, each with a `[[link]]` to the page that tells its story. Stories never go into skills.
- Company skills live once in `wiki/skills/<slug>/` (catalogue: `wiki/skills/index.md`). Company plugins (`wiki/plugins/`: a core plugin + area plugins) list them in `skills.txt`; the skills are copied in when a plugin is built.
- Each employee installs a personal build: the plugins of their role minus the skills they refused (`wiki/preferences/<name>.md`). Differences between two employees come only from their preferences.
- Totaal is the only external plugin. Sessions and routines never bump plugin versions; they log `skill_update_needed`. The tuning turns corrections into patches; versions are bumped once a day on `main`; each employee receives their personal build in their morning report.
- A scheduled task holds a pointer to its trunk in `wiki/routines/`, never a copy.
- The mechanics (open, commit, index, log, lint, build) are written in [[procedures]]. Claude carries them out itself; there is no program to run.
- A rule broken twice is a placement problem before it is a content problem.
- Each piece of information has one home; the register of homes is in [[single-source]], and it is checked at every commit.
- What Claude does alone, and at which level, is in [[autonomy]]. Its actions done alone and the rules of the wiki that stopped useful work are logged; the tuning moves the levels from the team's feedback.
- Anything new put in service has a line in [[launches]] and is reviewed at day 7 and day 30. Silence is a failure.
- What the team taught Claude is kept habit by habit in [[ai-education]].
- The morning routine is a list of elements ([[routine-elements]]). Each member keeps, removes or changes each one; the same list is the run's checklist.
