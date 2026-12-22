# Optional: a service account

**Recommended above ~5 people, never required.** Some routines belong to nobody: the daily arbitration, the weekly hygiene, the product watch. Carried by a person, they stop when that person is away, and they act with that person's accesses. A service account is a Claude seat of its own (for example `ai@<company>`), with only the accesses those routines need.

Propose it at setup (phase 6), in one sentence: "Do you want the shared routines to run under an account that belongs to no one, so they do not depend on anybody's holidays or accesses?"

## Conditions
- One more Claude seat, on a plan that allows scheduled tasks, and its own GitHub account invited to the wiki repository (Write role; Admin if it carries the daily arbitration on a protected `main`, see `protect-main.md`).
- A named human administrator, written in `wiki/concepts/tools-and-access.md`, who reads its reports and can stop its tasks.
- Connectors: only those its routines read. No personal mailbox.

## What it does, and what it never does
- It runs the trunks named in `wiki/routines/routines-index.md`: arbitration, hygiene, and `product-watch` if the company ships a product.
- **It proposes, the team decides.** It analyses, writes tickets that state the problem and the need, and compiles a weekly file for the team's review. It does not change the product, a client-facing setting or a contract.
- It alerts only on what is urgent (users blocked today, a critical security flaw), with the tag `URGENT`, and asks with the tag `QUESTION` when it is not sure. The answer becomes a case in its trunk.
- Its levels are lines of `wiki/concepts/autonomy.md` like anyone's (`who:` names it). Everything it does alone is in the autonomy journal, and its administrator gives the feedback.
- A proposal that changes the product or the offer passes **Review with the committee** (`wiki/procedures.md`) before it reaches the team.

## Set it up
1. The lead creates the seat and the GitHub account, and connects GitHub in that seat's Claude.
2. In that seat: install Totaal, attach the wiki repository, create its preferences page (`wiki/preferences/<its-name>.md`) and a page in `entities/team/` that says it is a service account and who administers it.
3. Create its scheduled tasks there, with the pointer prompts of `scheduled-prompts.md`. Record them in `wiki/routines/routines-index.md`.
4. **Register a launch** for each routine it takes over: what is expected, how it is measured.

## Without a service account
Nothing is lost: the lead (or another admin) owns the arbitration or the hygiene, and the product-feedback synthesis stays weekly.
