```yaml
type: routine
slug: product-feedback-weekly
title: "Weekly product-feedback synthesis — the trunk"
status: active
last_updated: {{DATE}}
```

# Weekly product-feedback synthesis — the trunk

> For companies that ship a product. One owner, cloud, weekly (start of the week).

1. **Open the wiki** ([[procedures]]): `<owner>`, `routine`, `feedback`.
2. Read [[product-feedback]] (all lines since the last synthesis) and the account journals of the week.
3. Cross-check with ~~ticketing, the issue tracker and releases: a shipped fix updates the line's status.
4. **Every source is mandatory**: the register, the error tracker, product analytics, the support inbox, the automations, the service account's weekly file if there is one ([[product-watch]]). A source not read is a hole named in the report, not an option.
5. Write `wiki/reports/YYYY-MM-DD-product-feedback.md` to steer the product review, not to list tickets: **count in people affected**, segment by segment (account, programme, role), along the user's journey from sign-up to the core action. Then new requests, what shipped, verbatims (no end-user names), and 3 recommendations for the product owner.
6. After the review: write its decisions on the page, update the lines and tickets they concern.
7. Merge duplicate lines (dates added to the existing line), commit, log `review`.
