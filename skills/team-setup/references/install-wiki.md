# Install the company wiki

Claude does this itself with git and its file tools, after the interview. It is safe to repeat: existing files are kept, never overwritten. Stop at the first problem, explain it in plain words, and resume from that step.

Inputs: the clone, the company name, the repository (`owner/name`), the mode, the areas, the role matrix, the lead's name and role, and the tool for each category.

1. **Pre-flight.** Follow `preflight.md`. Keep the repository's default branch; in an empty repository, create `main`.
2. **Settings.** Write `.wiki.json` at the root of the clone:
   `{"org": "…", "org_slug": "…", "repo": "owner/name", "mode": "team or simple", "main_branch": "main", "tools": {"CRM": "…"}, "installed": "YYYY-MM-DD", "method": "totaal"}`
   `org_slug` is the company name without accents, lowercase, with hyphens.
3. **Wiki pages.** Copy from `assets/wiki-template/`, in this skill's folder:
   - `README.md`, `raw/` and `wiki/` to the same place in the clone;
   - `constitution.md` to `CLAUDE.md` at the root of the clone, so that every session on the wiki reads it;
   - write `AGENTS.md` at the root of the clone, with two lines only: "The constitution of this wiki is `CLAUDE.md`, at the root of this repository. Read it in full before any action and apply it as it is: it holds for every agent." Never a copy of the constitution;
   - `core-plugin/manifest.json` to `wiki/plugins/<org_slug>-core/.claude-plugin/plugin.json`, with `core-plugin/README.md` and `core-plugin/skills.txt` in `wiki/plugins/<org_slug>-core/`;
   - `core-plugin/context-skill.md` to `wiki/skills/<org_slug>-context/SKILL.md`.
4. **Page headers.** In the templates, the properties of a page are a `yaml` code block at the very top. In each installed page, turn that block into frontmatter: the same lines between a first line `---` and another `---`, without the code fences.
5. **Placeholders.** In the installed files, replace `{{ORG}}`, `{{ORG_SLUG}}`, `{{DATE}}` (today), `{{MODE}}`, `{{REPO}}`, and `{{MODE_RULE}}` with the sentence for the mode:
   - team: "Team mode: each run writes on its own branch and pushes it; **nobody pushes to `main`** — the daily arbitration merges."
   - simple: "Simple mode: everyone commits on `main`; rebase before pushing. Reconcile any conflict by meaning."
   Then replace each `~~category` that has a tool, longest category first (`~~email marketing` is not `~~email`). List the categories left.
6. **Ignored files.** Create `.gitignore` in the clone with `.DS_Store`, `.obsidian/workspace*.json`, `.obsidian/graph.json` and `.obsidian/cache`.
7. **Base plugins.** Follow `plugin-factory/references/install-base-plugins.md` for the chosen areas. With no area, only the core plugin is installed.
8. **The lead's preferences page.** Copy `wiki/preferences/_template.md` to `wiki/preferences/<name>.md`, replace `<name>`, and set `plugins` to the core plugin plus those of the lead's role.
9. **First build.** Follow **Build plugins** in the clone's `wiki/procedures.md` for the lead.
10. **Check.** No `{{…}}` is left in the clone, every page header is valid frontmatter, and every link of `wiki/index.md` leads to a page. The blocks of `wiki/concepts/autonomy.md` (` ```autonomy `), `wiki/concepts/single-source.md` (` ```homes `) and `wiki/registers/launches.md` (` ```launches `) are still there: the procedures read them. Folders for accounts, notes, sources and reports appear with their first page.

Nothing is committed yet: review the files with the lead, then make the bootstrap commit.
