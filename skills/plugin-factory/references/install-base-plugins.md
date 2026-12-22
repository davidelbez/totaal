# Install base plugins into a company wiki

Claude does this itself with its file tools. It is safe to repeat: an existing skill, manifest or table row is kept, never overwritten.

Inputs: the wiki folder, the chosen areas, and the role → areas matrix confirmed by the lead. Settings come from `.wiki.json` (`org`, `org_slug`, `tools`).

The catalogue is `assets/starters/`, in this skill's folder: one folder per area, with `area.json` (title, roles, description, connectors, skills) and `skills/<slug>/SKILL.md`. To show it to the lead, read each `area.json`.

For each chosen area, `<plugin>` being `<org_slug>-<area>`:
1. **Skills.** Copy each starter skill to `wiki/skills/<slug>/`. Skip it if that folder exists, or if another plugin's `skills.txt` already lists the slug, and say so.
2. **Placeholders.** In the copies, replace `{{ORG}}`, `{{ORG_SLUG}}` and `{{DATE}}`, then each `~~category` that has a tool in `.wiki.json` (`~~CRM` → the company's CRM). Match the longest category first: `~~email marketing` is not `~~email`. Leave a category with no tool as it is.
3. **Manifest.** Create `wiki/plugins/<plugin>/.claude-plugin/plugin.json` with `name`, `version` `0.1.0`, the area's `description` and `author.name` (the company).
4. **Skill list.** Add each slug to `wiki/plugins/<plugin>/skills.txt`, one per line.
5. **README.** Create `wiki/plugins/<plugin>/README.md`: who it is for, that it requires `<org_slug>-core`, and the connectors it needs.
6. **Tables.** Add one row for the plugin to the plugin map in `wiki/plugins/index.md`, and one row per skill to `wiki/skills/index.md`.

Then add one row per role to the role table of `wiki/plugins/index.md`: `<org_slug>-core` plus the plugins of its areas. Tell the lead about any installed area that no role receives.

Check before finishing: every slug in a `skills.txt` has its folder in `wiki/skills/`, appears in only one `skills.txt`, and no `{{…}}` remains in the new files.
