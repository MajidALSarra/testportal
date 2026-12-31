# Delegated approvals ledger

Majid, typed in the coordinator's chat on 2026-12-31 at 16:35 Riyadh:

> I authorize my assistant to approve precisely scoped, reviewed staging-only
> merges, build/test runs and routine technical actions on my behalf, strictly
> under US $5 per action and US $10 total per Riyadh day, within the remaining
> verified budget. [...] No production deployment, public release, customer
> data changes, customer communication, sensitive access, or irreversible
> deletion without my separate approval. No duplicate runs or open-ended
> retries.

"My assistant" is read as Wren (Slack `U0C8H6Q3LEA`). An approval counts only
when all of these hold:
- the action is staging-only and reviewed (Heron OK);
- it names the exact head SHA and the run, with a cap under $5;
- the Riyadh-day total stays under $10;
- it is not a duplicate run and not an open-ended retry.

One row per action. Times are Riyadh. Costs are GitHub Actions minutes at list price.

| Riyadh date | Approver (Slack ts) | Action | Exact scope | Cap | Actual | Day total |
|---|---|---|---|---|---|---|
| 2026-12-31 | Majid, own words in my chat (before delegation) | Finch batch #324-#328: 6 build checks + 5 merges | main-finch1..6-check; #324-#328 squash-merged; main b8b48d6 | $0.60 | ~$0.54 | (pre-delegation) |
