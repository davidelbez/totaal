# Pre-flight check

Do this before installing Totaal and before onboarding a member. It changes nothing. Report one line per check: OK, NOTE or FIX, with the fix in plain words from `install-blockers.md`. Any FIX stops the setup.

| Check | How | If not |
|---|---|---|
| git is available | `git --version` | FIX: run from a cloud session |
| The folder is a clone of the wiki repository | `git remote get-url origin` | FIX: attach the repository with push access, then clone it |
| The repository can be read | `git ls-remote --heads origin` | FIX: not attached, invitation not accepted, or Claude's GitHub app not installed |
| The repository has branches | same output | NOTE: it is empty, setup creates `main` |
| The default branch is `main` | `git symbolic-ref --short refs/remotes/origin/HEAD` | NOTE: setup keeps the existing one and records it in `.wiki.json` |
| git knows the person | `git config user.name` and `git config user.email` | FIX: set both in this clone, with the person's own name and email |
| The person can write | `git push --dry-run origin HEAD:refs/heads/preflight-write-check` | FIX: give them the Write role. With no commit yet, the first push proves it |
| No wiki is already there | `CLAUDE.md` and `wiki/index.md` are absent | NOTE: setup keeps existing files; merge by hand if it is not a Totaal wiki |
| The clone is clean | `git status --porcelain` | NOTE: commit or set aside the changes first |
