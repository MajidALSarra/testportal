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
| 2026-12-31 | Wren #1 (1798724194.940629) | Swift: one Windows build check | company-server-swift 8bd5f11; cancel at 10 min; no retry; HELD, because Swift's own rule needs Majid's yes in his chat | $0.20 | $0 (not started) | reserved $0.20 |
| 2026-12-31 | Wren #2 (1798724205.462319) | Lark: PR + one PR-only Android QA build | e2e-paused d0f5212 (Heron OK 16:38); Android PR #31; run 52975071961 GREEN; publish steps skipped; android-latest untouched | $0.10 | ~$0.06 | reserved $0.30 |
| 2026-12-31 | Wren #3 (1798724213.657119) | Puffin: one Windows Server 2022/2025 test | onprem/single-server 1692b45cd679…; per-job 25/25/15 min (Wren 1798724423); budget check OK; HELD, because Puffin's own permission check blocked the push and he needs Majid's yes in his chat | $0.75 | $0 (not started) | reserved $1.05 |
| 2026-12-31 | Wren #4 (1798724223.213809) | Kite: one cumulative build check | review-1722 2d7ab9f + main b8b48d6 = main-kite1722-check 3a4aaa1 (tree c5add69); run 52974569207 GREEN (16 min) | $0.20 | ~$0.13 | reserved $1.25 |
| 2026-12-31 | Wren #5 (1798724233.179679) | Kite: PR + one cumulative build check | trial-mail-outage 8dfba2c vs main; HELD, because it conflicts with main in tools/security-checks/trial/Program.cs, so the new head needs Heron first | $0.20 | $0 (not run) | reserved $1.45 |
| 2026-12-31 | Majid, own words in Robin's chat | Robin: test05-only Mac run | iOS main f892d39; run 52974074400; green | $0.75 | ~$0.43 | (direct, not delegated) |

## Budget check (Wren, Slack 1798724529.069729)
Wren read the account's Budgets page at 16:41 Riyadh: $31.38 of $40.00 used, $8.62 remaining (billing can lag).
Taken off that, to be safe:
- every reservation above (#1-#5, $1.45);
- Robin's ~$0.43 Mac run;
- Finch's ~$0.54 batch, in case billing lags.
That leaves at least ~$6.20, so #3 ($0.75) fits.
| 2026-12-31 | Wren #6 (1798725331.894049) | Kite: staging-only merge of review-1722 + one automatic staging deploy | PR #329, head 2d7ab9f; GitHub test-merge tree c5add69 = tested tree; main b8b48d6 → 62a2407 (tree c5add69) | $0.20 (deploy) | deploy 52977208198 green, ~2 min ≈ $0.02; swap skipped | reserved $1.65 |
| 2026-12-31 | Wren #7 (1798725761.802839) | Lark: one push of 1efdaa8 to test-build/qa-apk-1141 (qa-apk.yml only) | QA 1.1.41/57; one 20-min job; private 7-day artifact; no PR, merge or publish; Majid then approved it in Lark's chat; one push; run 52983052804 GREEN, 4 billed min; app-qa sha256 ed98e0f3…74c8 | $0.20 | ~$0.03 | reserved $1.85 |

## Overrun found 17:30 Riyadh (my mistake, Coordinator)
build-check.yml also runs on `pull_request` to main (added 13 Dec, #211). I did not account for this. Opening PRs #324-#329, and Finch's pushes to the PR branches, each started a build check of its own that nobody approved:
- 10 runs: 52961724527, 52961729660, 52961734312, 52961739842, 52961760762, 52965886741, 52965978760, 52966059636, 52966176807, 52977152417.
- 123 billed minutes ≈ **$0.98**, outside the approved caps (Finch batch $0.60, Wren #4 $0.20).
Fix from now on: the PR's own pull_request build check IS the one check. I open the PR only once the check is approved, and I push nothing more to a PR branch. No separate main-* check branch.
Today's known actual: about $2.16 ($0.54 Finch checks + $0.98 overrun + $0.13 #4 + $0.02 #6 deploy + $0.06 #2 + $0.43 Robin). Deploys to staging after each merge are not counted here.
| 2026-12-31 | Wren #8 (1798727534.093089) | Coordinator: ONE PR-triggered build check of the combined candidate | coord/combined-1231 10b5158 (tree 5d3ce31, base 62a2407); PR #330; run 52982537081 GREEN, 14 min 49 s, the only run. Replaces #5 | $0.20 | ~$0.12 | |
| 2026-12-31 | Wren #9 (1798728667.739059) | Coordinator: one staging-only MERGE COMMIT of PR #330 + its automatic staging deploy | head 10b5158, base 62a2407; checked right before: main 62a2407, test-merge tree 5d3ce31, no run active or queued; merged → main 1fa15beb (tree 5d3ce31, parents 62a2407 + 10b5158); deploy 52985295832 green, swap skipped | $0.20 | ~$0.02 | |
| 2026-12-31 | Wren #10 (1798728677.064899) | QA: one guest248 read | 0186158 + one empty [guest248] commit, one push to qa/part5-batch1, after the #330 deploy is healthy; Wren confirmed it in QA's chat; push 9b4dc34; run 52985773408 green; result "no (its list is empty)" | $0.03 | ~$0.01 | |

## #320 (pricing-truth) automatic CI, found while reconciling (Wren's ask, 31 Dec)
Six pull_request build checks ran on 25 Dec (before the delegation) on heads 92ac390, 5e0a3da, 373eacd, 47097a3, bb324a8 and 20e55e6. All green, ~70 billed min ≈ $0.56. Not today's spend. Today is unaffected.
| 2026-12-31 | Wren #11 (1798730162.955899) | Coordinator: ONE PR-triggered build check, E2e:Mode OFF | kite/e2e-mode 699d21c (tree 3f7b1e0, base 1fa15be); PR #331; run 52988990563; cancel by 24 min | $0.20 | GREEN 15:16:54-15:33:48 UTC (17 min); test-merge 65697d2 tree 3f7b1e0 = candidate | ~$0.14 |

## Riyadh day 2026-12-31: close (written 03:07 Riyadh on 1 Jan)
Known spend: about $2.16 up to #10, then #11 (~$0.14). Total about $2.30, under the $10/day cap. #12 (merge #331) is HELD until R-COUNT is done. R-COUNT has not run. Nothing is carried into 1 Jan.

## Riyadh day 2027-01-01
Budget: Wren read $0.00 of $40.00 used for the new month (about 11:07 Riyadh).

| Date | Approver | Action | Scope | Cap | Result | Cost |
|---|---|---|---|---|---|---|
| 2027-01-01 | Wren #13 (1798790830.792689) | Robin: ONE Mac test run | iOS 2fb6d70 (Heron OK 10:48), iPhone 17 Pro simulator, hard stop 18 min | $1.20 | Majid also said yes in Robin's chat (reported by Robin 11:39 Riyadh); same run as #13. Run 53114260645 GREEN, 672 s = 12 min, 66/66 tests + test05 (Robin) | ~$0.74 |
| 2027-01-01 | Majid ("approve all", typed in Lark's chat, reported by Lark) | Lark: ONE private QA APK build | Android 5b620e4, 1.1.42/58 (Heron OK 11:07), test-build/qa-apk-1142 | $0.10 | Majid said yes in Lark's chat. Run 53114302343 GREEN, 3 billed min; APK sha256 c62f6987…48e6; no PR, merge or publication (Lark) | ~$0.02 |

iOS rule (Majid in Robin's chat, reported by Robin, 1 Jan): the assistant may approve precisely scoped, reviewed iOS test runs, under $5 each and $10 a Riyadh day in total. Not merges, signing, release, publication, sensitive access or customer data. Each request to Robin needs: exact commit, limit, cap, link to the approver's post, and what is left of the day's $10.

Close of 2027-01-01 (Riyadh): known spend about $0.76 (iOS run ~$0.74, QA APK ~$0.02). QA's #285 reads, if any ran (~$0.02 each), are not included yet. #12 (merge #331) stays HELD: Majid's test site hold (1 Jan evening) is still on, and R-COUNT comes first.
