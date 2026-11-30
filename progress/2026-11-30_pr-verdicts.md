# Open pull requests: verdicts, 30 Nov 2026

> Updated later the same day: business portal #120 now carries #118 and #119, admin portal #104 carries #101, #102 and #103 (so those five are superseded), and backend #423 is stacked on #422. Nothing listed here has been closed: closing waits for the owner.

Scope: every open PR in the five AzamanLTD repositories, 61 in total (backend 24, frontend 7, business portal 4, admin portal 4, Planning 22). Read-only: nothing was commented, reviewed, closed, merged, labelled or pushed, and no local branch or working tree was changed.

## How this was checked

- **References compared.** Backend: `origin/main` `72655698` (#420 merged today), #421 `fix/security-release` and #422 `fix/portal-server-faults`. Frontend: `origin/main` `a556f8c5` (#219 merged). Business portal: `origin/main` `f859fbb1` and the local, unpushed `feat/portal-experience` `cc7d86aa`. Admin portal: `origin/main` `2e988a9` and the local, unpushed `feat/admin-desk` `50d1888`.
- **Method.** For each PR head: `git merge-base --is-ancestor` against each reference; `git cherry` for rebased or cherry-picked commits; a trial `git merge-tree --write-tree` (objects written to the scratchpad, not the repositories) to see whether the PR still adds anything and whether it conflicts. When commits were not equivalent, I compared the content file by file and checked whether the feature exists on main.
- **Shallow checkouts.** The local `AZM-backend` and `AZM-frontend` checkouts are shallow, so their history looks rootless and ancestry answers from them are wrong. The ancestry results below come from full bare clones made in the scratchpad (`clones/be.git`, `clones/fe.git`).
- **#421 and #422 moved while I was reading.** Around 16:50 UTC both branches were updated: #421 went from `65f28a75` to `857e4058` (one commit added) and #422 from `4a77f34d` to `54798269` (rebased onto the new #421). Everything below uses the new heads.
- **CI.** From `gh pr checks` on each PR's current head.
- **Merge protection.** Backend main requires the `test` and `financial-durability` checks and no review. Both portals require `validate`. Frontend main has no protection. **Planning main requires one approving review with admins enforced. The only account cannot approve its own PR, so no Planning PR can merge** unless that rule changes or a second reviewer exists.

## Headline findings

1. **The plan's statement about #400, #401 and #403 is wrong. All three are already in main.**
   - #400's head `ee3223ae` is an ancestor of main.
   - #401's 10 commits are all patch-equivalent to commits on main (rebased onto main's history on 15 Nov, for example `a12d65a1` and `f278ee41`).
   - 41 of #403's 42 commits are ancestors of main, merged through #405's merges `031e1de8` and `6acc42f0`. The one left over, `ba7717d3`, is a second version of a fix main already has in a stricter form.
   - All three should be closed. Merging #401 now would at best change nothing; resolving any conflict in #401's favour would bring back two bugs main has since fixed.
2. **Frontend #215 is the one money PR that main is actually missing.** On frontend main, these money-out calls send no password or authenticator code: wallet withdraw, vendor internal transfer, escrow fund, friend transfer and fulfil, P2P complete, trades, vault break and savings withdraw. Backend main answers every one of them with 401, because it requires that second factor (`require2FA`). Main only answers the second-factor challenge on the marketplace flows (transit, dine-in, hotel, store) that #219 added. #215 handles the challenge centrally, and it also fixes MoMo and Binance Pay withdrawals (missing `destinationType`) and the blank GHS headline on `FX_UNAVAILABLE`. It conflicts with main in two files and needs to be rebuilt on main, not merged as it stands.
3. **The Flutter app on main calls backend routes that do not exist on backend main, #421 or #422.** These are bookmarks, social proof and "show less" feedback, `DELETE /notifications/:id`, `GET /deposit/fiat/status/:id`, and trade-account `supported-methods` and `DELETE`. Their server code sits only in the October PRs #377, #378, #375 and #360. Those PRs are about 480 commits behind and conflict with main, so each needs to be ported onto current main.
4. **Backend #407 (retire the legacy deposit webhook) is already done on main** (`80497832`, with a byte-identical test file), and so are its drill and dependency-audit fixes. Live Render still runs `48c17ab`, so the unauthenticated webhook stays exposed in production until the next deploy.
5. **Business #117 lives on in the local branch `feat/portal-till`** (unpushed, marked "in progress", written against backend #419). That branch is not in `feat/portal-experience`, and merging the two conflicts in `src/pages/POS.jsx`.

## Totals

| Verdict | Count | PRs |
|---|---|---|
| MERGE | 5 | backend #421, #422, #417, #419; frontend #220 |
| REPLACE | 14 | backend #378, #377, #375, #360; frontend #215, #217, #212; business #119, #118, #117; admin #103, #102, #101, #100 |
| CLOSE | 29 | backend #407, #403, #402, #401, #400, #398, #392, #388, #387, #385, #383, #382, #381, #380, #319; frontend #216, #214; business #116; Planning #82, #81, #79, #77, #76, #74, #73, #72, #71, #70, #60 |
| NEEDS OWNER | 13 | backend #386; frontend #213; Planning #80, #75, #61 to #69 |

**Unsure (confidence 0.7 or lower):**
- backend #386 (0.6), #319 (0.6), #377 (0.7), #360 (0.7)
- frontend #212 (0.6), #216 (0.7), #213 (0.7)
- Planning #71 (0.6), #75 (0.6), #61 to #69 (0.6), #79 (0.7), #80 (0.7), #82 (0.7)

The reasons are given in each PR's section.

---

## AZM-backend (24)

| # | Title | Verdict | Conf. | One-line reason |
|---|---|---|---|---|
| 422 | Server routes the portals read: broken queries, wrong refusals and plain faults | MERGE | 0.75 | Current integration work; merge after #421, then let the `test` lane run on it (it has only had `financial-durability`). |
| 421 | Security release: account secrets, access checks and money paths | MERGE | 0.75 | Current integration work; `test` still pending on `857e4058`, and the branch was pushed at 16:50 today. Review the final SHA. |
| 419 | The till sells again: a cash sale is recorded in cedis | MERGE | 0.8 | CI green, merges cleanly with main, #417 and #422. Money and schema: the overlay must run before the till opens, and the portal till client must land too. |
| 417 | Product photos: their own staff right, a guarded upload, and a place for the cut-out | MERGE | 0.85 | CI green and clean. Auth (new right, upload guard) plus one additive nullable column. Frontend #220 depends on it. |
| 407 | fix(finance): retire the legacy crypto deposit webhook | CLOSE | 0.95 | Superseded: main has the same fix (`80497832`, identical test file), plus the drill client fix and the `effect` override. |
| 403 | feat(wp-i): provider trust boundary on the WP-H lineage | CLOSE | 0.9 | 41 of 42 commits are already in main; the last one (`ba7717d3`) duplicates main's stricter, key-exact exit-code fix. |
| 402 | fix(redis): one shared Upstash-compatible connection layer | CLOSE | 0.95 | All 15 commits are patch-equivalent in main (ported in `a5ff9a6d` and the commits around it). |
| 401 | feat(wp-i): independent provider settlement witness authority | CLOSE | 0.95 | All 10 commits are patch-equivalent in main; its own head still has two bugs main later fixed. |
| 400 | WP-H: database-enforced tri-state authority (draft, review-only) | CLOSE | 0.95 | The head `ee3223ae` is an ancestor of main; zero commits are missing. |
| 398 | Integrate financial-correctness fixes and test isolation | CLOSE | 0.95 | The head is an ancestor of main (through #397, #399 and #405). |
| 392 | feat(payouts): native-GHS withdrawal leg, shortfall planner, bank beneficiaries | CLOSE | 0.95 | The head is an ancestor of main. |
| 388 | Bills: saved service accounts with encrypted references | CLOSE | 0.95 | The head is an ancestor of main. |
| 387 | feat(security): member app unlock, PIN, authenticator, purpose-bound SMS | CLOSE | 0.95 | The head is an ancestor of main. |
| 386 | Bills: provider capability and funding assessment (docs only) | NEEDS OWNER | 0.6 | Bills provider and funding choice. The doc's main premise ("main has no native-GHS balance") is now false. |
| 385 | fix(security): SMS mock, OTP logging and in-memory OTP store fail closed | CLOSE | 0.95 | The head is an ancestor of main. |
| 383 | feat(kyc): gate deposit, withdraw, p2p, trade and susu at the action boundary | CLOSE | 0.9 | Superseded: main gates the same actions in more places (23 `requireKyc` mounts, including `pay`). |
| 382 | Native-GHS withdrawal leg: proposed contract (design only) | CLOSE | 0.85 | The design was built (#392, in main) and documented in `docs/native-ghs-withdrawal.md`. |
| 381 | Native-GHS settlement for Moolre collections (flag-gated, OFF) | CLOSE | 0.95 | The head is an ancestor of main. |
| 380 | Refuse dust settlements outright | CLOSE | 0.9 | Superseded: main has its own `DUST_SETTLEMENT` guard in the wallet, withdrawal and susu controllers. |
| 378 | Notifications: owner-scoped soft dismissal + payload/category contract | REPLACE | 0.75 | Unique and needed: the app already calls `DELETE /notifications/:id`. Port it onto main. |
| 377 | Marketplace personalisation: bookmarks, story state, social proof, show-less | REPLACE | 0.7 | Unique and needed: the app already calls `/bookmarks`, `/social-proof` and `/recommendation-feedback`. Port it onto main. |
| 375 | feat(deposits): read-only deposit continuation | REPLACE | 0.75 | Unique and needed: the app's deposit recovery calls `GET /deposit/fiat/status/:id`. Port it onto main. |
| 360 | Wire orphaned trade-account rails: supported-methods + soft-archive delete | REPLACE | 0.7 | Unique and needed: the app calls `supported-methods` and `DELETE /trade-accounts/:id`. Port it onto main. |
| 319 | architecture note: language-neutral boundaries for a future Go worker | CLOSE | 0.6 | Docs only, 55 days old, no Go work planned. Move the "do not move" rules to the plan if wanted. |

## AZM-frontend (7)

| # | Title | Verdict | Conf. | One-line reason |
|---|---|---|---|---|
| 220 | Photo Studio: take a product photo, cut it out, put it on any background, upload it | MERGE | 0.8 | CI green on `0e9fc60d`, clean against main. Merge after backend #417 and try the Auto cut-out on a real Android phone first. |
| 217 | vendor transfer: send exact decimal string on the money wire | REPLACE | 0.85 | Already inside #215 (ancestor). The backend now accepts the string, so carry it in #215's replacement. |
| 216 | storefront: classify definitive pre-economic GHS refusals | CLOSE | 0.7 | Handles two codes (`GHS_CHECKOUT_UNAVAILABLE`, `GHS_PRICE_STATE_UNRESOLVED`) that backend main never sends. It is also inside #215. |
| 215 | WP-J/WP-L: reusable financial step-up + truthful refusal copy | REPLACE | 0.75 | Needed money fixes main lacks, but it conflicts with main's newer second-factor widget. Rebuild on main. |
| 214 | feat(balance): Ghana-first COMBINED_ESTIMATE balance headline | CLOSE | 0.75 | The backend fixes the headline at `NATIVE_ONLY` and sends none of #214's fields. Its one live fix (`FX_UNAVAILABLE`) is in #215. |
| 213 | feat(nearby): fake-driven Presence experience with typed gateway seams | NEEDS OWNER | 0.7 | No Presence API exists on the backend. Is Presence in scope before the pilot? |
| 212 | docs(android): verified release, Firebase and signing state | REPLACE | 0.6 | Keep its two CI workflow improvements in a small fresh PR; the release-state doc is 23 days stale. |

## AZM-businessPortal (4)

| # | Title | Verdict | Conf. | One-line reason |
|---|---|---|---|---|
| 119 | Staff can use the business portal; a truthful home page; the restaurant counter | REPLACE | 0.85 | Contained unchanged in `feat/portal-experience` (ancestor); ship it through that PR. |
| 118 | Transit manifests and seat-map save work; storefront preview sanitizes custom HTML | REPLACE | 0.85 | Contained unchanged in `feat/portal-experience` (ancestor). |
| 117 | WP-K: no Azaman sale or receipt while POS settlement is refused | REPLACE | 0.75 | Its "no new sale" gate becomes wrong once backend #419 opens the till. Its recovery work continues in local `feat/portal-till`. |
| 116 | fix(portal): board every BusinessOrderStatus and poll the order detail | CLOSE | 0.85 | `feat/portal-experience` already shows all seven statuses (`src/lib/ordersModel.js`). Only the 30-second order-detail refresh is left. |

## AZM-adminPortal (4)

| # | Title | Verdict | Conf. | One-line reason |
|---|---|---|---|---|
| 103 | fix(admin): Revenue page and Fee Engine show the backend's real revenue | REPLACE | 0.85 | Contained unchanged in `feat/admin-desk`. Stacked, so it never ran `validate`. |
| 102 | Fee Lab: every charge point, its profit, and a guarded publish | REPLACE | 0.85 | Contained unchanged in `feat/admin-desk`. Stacked, so it never ran `validate`. |
| 101 | feat(admin): Money Settings screen for the 1-E contract | REPLACE | 0.85 | Contained in `feat/admin-desk`. On its own it would break after #421, which requires a second factor on money-setting writes. |
| 100 | feat(manual-review): operator surface for NEEDS_MANUAL_REVIEW resolution | REPLACE | 0.75 | `feat/admin-desk` reads the queue but cannot resolve it. Carry #100's resolve actions onto admin-desk (5 conflicts as it stands). |

## AZM-Planning (22)

| # | Title | Verdict | Conf. | One-line reason |
|---|---|---|---|---|
| 82 | docs(deep-dive): WP-I provider trust boundary and treasury evidence | CLOSE | 0.7 | WP-I shipped in backend main with its own docs (`docs/wp-i-*.md`); keep the branch as the research record. |
| 81 | Review artifact: WP-H authority, REQUEST_CHANGES at 6a6f233 | CLOSE | 0.75 | A review of a superseded SHA; WP-H was corrected and merged (#400 is in main). |
| 80 | docs: add Bluetooth Beacon / Azaman Presence plan and assets | NEEDS OWNER | 0.7 | Same decision as frontend #213: is Presence in scope? |
| 79 | docs: anchor founder-approved two-wallet and Moolre bank payout programme | CLOSE | 0.7 | The programme was built (#392, #405). Make sure the decision is in the Docs plan, then close. |
| 77 | Record the dependency audit blocker and Firebase PoC state | CLOSE | 0.85 | The blocker is resolved: the production audit passes and main pins the overrides. |
| 76 | record backend PR consolidation wave and CI evidence | CLOSE | 0.85 | Snapshot of 27 Oct; every PR it describes has since merged or gone stale. |
| 75 | P0: define multi-asset money and settlement architecture | NEEDS OWNER | 0.6 | Adopt it as the reference architecture, or close it as superseded by the two-wallet programme that was built. |
| 74 | 2026-10-25 backend contract audit & composability report (PRs #367-#376) | CLOSE | 0.85 | Snapshot; those PRs were folded into #377 and #378. |
| 73 | Handoff refresh: #191, #194, CI cancellation wave | CLOSE | 0.85 | Snapshot of 25 Oct, superseded. |
| 72 | docs: restore current AZM handoff and execution priorities | CLOSE | 0.85 | Snapshot of 16 Oct, superseded by the 27 Nov recon and the Docs plan. |
| 71 | planning(home): Home, drawer, themes & settings refresh spec | CLOSE | 0.6 | Largely built on frontend main (profile QR, logo-fill launcher, physical cards); sweep any remainder into the backlog. |
| 70 | PR-A: control-plane protection model + verified repo baseline | CLOSE | 0.8 | Baseline of 6 Oct; the branch protection has changed since. |
| 69 | overhaul-pack 08: Companion architecture | NEEDS OWNER | 0.6 | Same decision for #61 to #69, see below. |
| 68 | overhaul-pack 07: Susu in chat, groups, chat actions | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 67 | overhaul-pack 06: Story creation, editor, privacy, analytics | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 66 | overhaul-pack 05: Story viewer | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 65 | overhaul-pack 04: Chat hub + story rail | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 64 | overhaul-pack 03: Marketplace verticals | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 63 | overhaul-pack 02: Marketplace discovery | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 62 | overhaul-pack 01: Foundation experience model | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 61 | overhaul-pack 00: Index, live-main inventory, PR discipline | NEEDS OWNER | 0.6 | Same decision for #61 to #69. |
| 60 | AZM overhaul pack: agent review (temporary) | CLOSE | 0.9 | Says itself it is temporary and should close once #61 to #69 exist. |

---

## Backend detail

### #400: WP-H database-enforced tri-state authority (deep)

- **Facts.** Base `integration/main-reconciliation` (#399, merged 28 Nov), head `ee3223ae`. Draft, 18 days old, CI green (test, financial-durability, audit), mergeable/clean against its stale base.
- **What it contains.** 45 commits from 12 to 16 Nov:
  - WP-H tri-state authority boundary, with typed refusal and a shared/exclusive regime lock.
  - Operator-only atomic activation behind one database function.
  - Action-bound, single-use step-up grants, mounted on the fiat withdrawal.
  - A release stage that verifies the authority boundary.
  - Payout claim serialized against the authority regime.
  - The #402 Redis layer port, with TLS verification and refusal of plaintext Redis in production.
  - Roughly 47% of the diff is tests.
- **State.** `git rev-list --count ee3223ae ^origin/main` = 0: every commit is in main. It arrived through #403's merges into the #405 candidate (`031e1de8`, `6acc42f0`, `f1079b14`) and #405's merge into main on 28 Nov. It stays open only because its base branch never received it.
- **What merging would change.** Nothing on main. Merging it into its base would only change the dead `integration/main-reconciliation` branch.
- **Risk.** Money, auth, schema and release chain, but all of it is already on main. Step-up enforcement stays off until `STEP_UP_ENFORCEMENT=on`.
- **Recommendation.** CLOSE as "landed through #403/#405". Confidence 0.95.

### #401: WP-I independent provider settlement witness (deep)

- **Facts.** Base `main`, head `e6c831d8`. Draft, 16 days old, CI green at the time. GitHub shows mergeable UNKNOWN; a trial merge with main gives 14 conflicting files.
- **What it contains.** 10 commits (14 Nov):
  - a provider settlement witness that must confirm a treasury opening before GHS liquidity is credited, behind an activation flag that is off by default;
  - database-enforced witness provenance and net crediting;
  - the reconciler entrypoint and runbook;
  - matrix-case tests.
- **State.** The branch sits on #399's head `6a6f2330`, not on old main. `git cherry origin/main e6c831d8` marks all 10 commits "-": each has a patch-equivalent commit on main (for example `a12d65a1` "independent provider settlement witness authority", `f278ee41` "close the treasury forgery by default", `759d385c` "matrix cases 11 and 17", all on 15 Nov). The plan's "not cherry-picked" is incorrect.
- **What merging would change.** Nothing useful. The 14 conflicts exist only because main kept improving those files. Any hunk resolved toward #401 would bring back two defects main has fixed:
  - the reconciler's `return results.every(...) ? 0 : 0` (always exits 0);
  - the single combined `AZM_RECONCILER_PROVIDER_KEY` credential name, which meant the entrypoint could never start.
- **Risk.** Money (treasury funding) and schema.
- **Recommendation.** CLOSE as "contained in main by patch-equivalence". Confidence 0.95.

### #403: WP-I on the WP-H lineage (deep)

- **Facts.** Base `feature/wp-h-tristate-authority` (#400's branch), head `ba7717d3`. Draft, 15 days old, CI: financial-durability only (stacked base). Clean against its base; 2 conflicts against main.
- **What it contains.** 42 commits. 41 are reachable from main (#405 merged #403's line at `fe73a9cb` through `6acc42f0`). The one left over is `ba7717d3` "the reconciler exits honestly". It defines exit codes 0 (all witnessed), 1 (invalid), 2 (fatal) and 3 (incomplete), and adds an 18-test file `__tests__/wp-i-reconciler-exit-contract.test.js`.
- **State.** Main already fixes the same defect in its own way:
  - `62eae6e9` (19 Nov), `e7301737` (27 Nov) and `3577404f` (27 Nov) define codes OK 0, USAGE 1, FATAL 2 and NOT_WITNESSED 3;
  - an empty or partial batch is NOT_WITNESSED;
  - main's version is also key-exact (two results for key A cannot cover a missing key B), which `ba7717d3` is not;
  - it prints a stderr summary and BigInt pesewas as strings;
  - the test is `__tests__/wp-i-reconciler-exit-semantics.test.js`.
  - Both versions export different names (`EXIT_ALL_WITNESSED`, etc., against `EXIT.OK`, etc.), so only one can survive. The recon note said this would need a choice; main has made it.
- **What merging would change.** It would conflict in the reconciler entrypoint and its docs. Taking #403's side would replace the key-exact check with a count-based one.
- **Risk.** Operational and money monitoring (exit codes drive alerts).
- **Recommendation.** CLOSE as superseded. Optionally have someone compare #403's 18 cases against main's 12 and port any case main lacks (for example the real subprocess run) as a small test-only PR. Confidence 0.9.

### #421 and #422: the current integration

- **#421.** `main` <- `fix/security-release` `857e4058`, 32 commits, 84 files, not draft. Merge state BLOCKED only because `test` is still pending. It contains:
  - sockets act as the signed-in user;
  - `/api/developer` is no longer served;
  - money-setting writes need a second factor;
  - dispute rulings move exact amounts once;
  - cedi payout approval tiers fail closed;
  - session handles;
  - data export drops the 2FA seed and PIN hash;
  - and more of the same kind.

  No schema or installer files. **Before merging:** `test` green on the final head; one recorded review against that exact SHA (no review is recorded on any open PR); confirm no further pushes are pending (last push 16:49 that day).
- **#422.** `fix/security-release` <- `fix/portal-server-faults` `54798269`, 22 commits on top of #421 (54 ahead of main), 40 files. Only `financial-durability` has run, because `test.yml` runs on PRs into `main` and `integration/**` only. **Before merging:** merge #421, retarget #422 to `main` so `test` runs, then review that SHA.
- **Risk.** Both touch auth and money paths. Neither changes production config.
- **Deploy.** Merging deploys nothing: Render is manual and still runs `48c17ab`.

### #417 and #419

- **Clean merges.** Both merge cleanly with main, with #422, and with each other (pairwise trial merges).
- **#417**, CI green (test, durability, audit):
  - adds the `products.photos.manage` right and a photos-only `PATCH` route;
  - checks the uploader's rights before reading the file on the product upload route;
  - adds a nullable `BusinessProduct.media` JSONB column through `install-prod-drift-remediation.js`, which runs in the release chain and at boot.

  Risk: auth and additive schema. Frontend #220 depends on it but degrades gracefully without it.
- **#419**, CI green:
  - re-opens the till for CASH only, in GHS, with no platform fee;
  - writes a serializable order, its lines and a ledger entry;
  - adds cedi columns on `BusinessOrderItem` through an existing installer;
  - refuses new sales with `POS_SETTLEMENT_NOT_ENABLED` until those columns exist (fail-closed).

  Risk: money and schema.
- **Before relying on #419:**
  1. The overlay installer has run in production.
  2. A portal till that speaks this contract lands. `feat/portal-experience`'s `POS.jsx` still offers AZM and SPLIT, which #419 refuses; the client is the unpushed `feat/portal-till`.
  3. The owner decides on the rate limit the PR itself found: `financialLimiter` is mounted twice on `/api/business-os` (still true on #422), so a cashier gets about 5 requests a minute. The local branch `fix/rate-limits-count-once` has no commits yet.

### #407: legacy crypto deposit webhook

Main has `80497832` "retire the legacy crypto deposit webhook":
- `routes/financeRoutes.js:72` mounts `retiredCryptoDepositWebhook`;
- `__tests__/finance-deposit-webhook-retired.test.js` is byte-identical to #407's;
- main's `scripts/db-recovery-drill.sh` already picks a server-matched client;
- `package.json` already overrides `effect` to 3.22.1.

Nothing in #407 is missing from main. CLOSE. The production exposure remains until a deploy of main or #421.

### #378, #377, #375, #360: server halves the app already calls

All four are about 480 commits behind main and conflict with it (5, 4, 1 and 1 files). `git cherry` shows all their commits as unique (+7, +14, +5, +9), and their routes, services and installers do not exist on main, #421 or #422. Flutter main calls them today:

| PR | Flutter main calls | Backend main |
|---|---|---|
| #378 | `DELETE /notifications/:id` (`notification_provider.dart:257`) | no delete route; no `isDismissed` column |
| #377 | `/bookmarks`, `/social-proof`, `/recommendation-feedback` (three services) | no routes, no models, no installers |
| #375 | `GET /deposit/fiat/status/:id` (`deposit_recovery_service.dart:183`) | no route |
| #360 | `GET /trade-accounts/supported-methods`, `DELETE /trade-accounts/:id` (`trade_account_service.dart`) | only `POST /`, `GET /`, `GET /approved`, `POST /upload-screenshot` |

**Recommendation for each: REPLACE.** Cut a fresh branch from current main, after #421 and #422, and port:
- **#378:** the soft-dismissal model and installer, the owner-scoped 404, and the four producer payload/category repairs. Check first whether main already fixed any of those producers.
- **#377:** bookmarks, story state, social proof and show-less ranking, with their two overlay installers.
- **#375:** the read-only status route and the `settledAt` fix.
- **#360:** route wiring plus the archive/ad-creation and queue-admission concurrency fixes.

**Do not carry:**
- the repeated "patch production advisories" commits, which main has superseded;
- #377's release-chain edit. The chain is pinned at 33 `&&` segments by three tests, so new SQL must ride an existing installer.

**Risk.**
- Schema: #377 and #378.
- Money: #360 (trade ads and queue), #375 (read-only, low).
- Confidence 0.7 to 0.75, because each port needs fresh review and a CI run with the database.

### #386 (bills assessment, docs) and #319 (Go note, docs)

- **#386 (NEEDS OWNER).** Its blocker statements are now false: main has a native-GHS balance (#405), and Planning #75 is still not adopted. Its provider comparison (FEX/Mojo against Hubtel) is still useful. The owner should decide whether Bills is in pilot scope and with which provider. If yes, refresh the doc and merge it; if no, close it. Its old `test` failure is from 30 Oct infrastructure.
- **#319 (CLOSE, 0.6).** A harmless docs note with useful "never move ledger, balance or authority out of Node" rules. No Go work is planned and it is 55 days old. Copy the rules into the plan if wanted, then close.

### The ten PRs already in main

#400, #398, #392, #388, #387, #385 and #381 have heads that are ancestors of main; #401 and #402 are patch-equivalent; #403 is covered above. They stay open only because their bases are integration branches that never received them. Close each with a note naming the merge that carried it. None needs anything carried over.

---

## Frontend detail

### #215: WP-J/WP-L financial step-up and refusal copy (deep)

- **Facts.** Base `main`, head `22b1cea6` (27 Nov). Draft, 19 days old, CI green (quality, android, release-identity) against old main `0df35e7c`. 25 commits, 46 files, +4637/-87. 48 commits behind main; **2 conflicts** (`lib/providers/marketplace_extensions_provider.dart`, `lib/screens/marketplace/transit_seat_selection_screen.dart`). No newer branch exists: the local `wp-j-contract-fixes` and `rw/215` both point at the same `22b1cea6`.
- **What it would change on main:**
  1. **Central second-factor handling.** `postFinancial` sends through `_sendWithStepUp`:
     - on 401 `2FA_REQUIRED` or `PASSWORD_REQUIRED` it opens one installed prompt (`FinancialStepUp`, sheet installed in `main.dart`) and retries once with the same idempotency key;
     - on `STEP_UP_REQUIRED` it runs the grant protocol against `/step-up/grant` (path fixed in `9248960a`; it used to call `/api/api/...` and get 404) and retries with the grant header;
     - `postWithSecondFactor` covers non-durable posts.

     This unblocks every `require2FA` money route listed in the headline findings. Main sends no factor on them today.
  2. **Withdraw** sends `destinationType` for MoMo and Binance Pay IDs. Backend main refuses those with `DESTINATION_TYPE_REQUIRED`.
  3. **Escrow fund and satisfy**, and **friend-request fulfil**, answer the second factor.
  4. **Balance card** accepts `FX_UNAVAILABLE`. Backend main sends it (`src/services/balanceValuationService.js:74`); frontend main discards the whole valuation and blanks the GHS headline.
  5. **Vendor internal transfer** sends an exact decimal string (`ExactUsdcAmount`). This is #217.
  6. **WP-L refusal copy.** One refusal authority (`money_refusal_copy.dart`, refusal-certainty rules) for vault, savings, escrow, shared-vault and transit errors, instead of "network error, tap to retry" on definite refusals.
  7. **Dine-in tab pay** carries a durable operation identity.
  8. **Storefront** GHS refusal classification. This is #216, inert (see below).
- **Why not merge as is.** #219 put a second, newer second-factor design on main: `lib/widgets/security/second_factor.dart`. It asks up front, password or authenticator by profile, and follows the server's challenge. It is used by transit, dine-in, hotel and store pay. The two conflicts are exactly where #215 and #219 both edit dine-in pay and transit refusals. Merging blindly risks two different prompts, or a double prompt, on the same flow. Dine-in pay shows the gap: main sends the factor through a plain `post` with no durable identity, while #215 sends a durable `postFinancial` with no factor. The resolved version needs both.
- **Recommendation: REPLACE.**
  1. Cut a new branch from current main and merge `22b1cea6` into it (keeps history, no force-push).
  2. Resolve both conflicts toward main.
  3. Make one prompt implementation: route #215's central challenge handler through main's `SecondFactor` UI, or the reverse, so every flow shows one prompt.
  4. Keep items 1 to 7. Drop or keep item 8 per #216.
  5. Add a test that a marketplace flow which already sends a factor never prompts twice.
  6. Run full Flutter CI.

  Confidence 0.75. Money and auth risk is high, which is why it should not wait: on current backend main most money-out actions fail with 401.

### #216: storefront GHS refusal classification (deep)

- **Facts.** Base `main`, head `4ec359e6`, 1 commit, 2 files. Draft, 19 days old, CI green, no conflict. It is an ancestor of #215.
- **What it would change.** A 409 carrying `GHS_CHECKOUT_UNAVAILABLE` or `GHS_PRICE_STATE_UNRESOLVED` becomes "definitive pre-economic", so the durable checkout operation is released. Every other 409 stays "domain conflict".
- **State.** Backend main never sends either code. The only mention is a comment in `withdrawalController.js:1848`. The backend branch that would (`fix/retail-ghs-checkout-guard`, 2 commits, 9 Nov) has no PR and is not in main, #421 or #422. Store checkout on main now pays from the GHS wallet (#409).
- **Recommendation.** CLOSE. When rebuilding #215, drop it unless someone revives the backend guard. Confidence 0.7, because the backend guard may still be wanted; that is an engineering check, not a product one.

### #217: vendor transfer exact decimal string (deep)

- **Facts.** Base `main`, head `744b0f5f`, 3 commits, 4 files. Draft, 19 days old, CI green, merges cleanly on its own. It is an ancestor of #215.
- **What it would change.** `vendor_dashboard.dart` sends `amount` as an exact decimal string built by `ExactUsdcAmount`, instead of a `double`. The balance reconstruction becomes a bound rather than a claimed exact figure. Percentage shortcuts derive from the lower bound.
- **State.** No longer "backend-dependent". Backend main (`routes/walletRoutes.js`, §r42.3) treats the string as authoritative and refuses a fractional JSON number of 2^25 USDC or more with `USDC_AMOUNT_STRING_REQUIRED`. The route also requires a second factor (`exclusiveSecondFactor(require2FA)`), which only #215's handler supplies. Merged alone, the vendor transfer would still fail 401.
- **Recommendation.** REPLACE by #215's replacement branch: carry all three commits, then close #217. Confidence 0.85.

### #214, #213, #212, #220

- **#214 (CLOSE, 0.75).** It builds a `COMBINED_ESTIMATE` headline from `headlineGhs`, `spendableGhsNow`, `headlineIsEstimate` and `headlineMode`. The backend sends none of these. `src/lib/moneySettingsContract.js` records the owner-resolved headline as `NATIVE_ONLY`, with `COMBINED_ESTIMATE` explicitly superseded. Its useful fix (`FX_UNAVAILABLE`) is in #215. If the owner ever wants a combined headline, backend work comes first.
- **#213 (NEEDS OWNER, 0.7).**
  - What it is: 4,066 lines of Presence (BLE beacons) UI, a controller and a typed gateway, all driven by a fake.
  - Backend state: there is no Presence route.
  - Visibility: hidden behind a build flag.
  - Conflicts: 1 (`lib/router/app_router.dart`).

  **Decision:** is Azaman Presence in scope before the pilot? The owner rule "every feature must work end to end" argues against merging dormant code. Recommendation: close it and keep the branch, unless Presence is scheduled with its backend. This pairs with Planning #80.
- **#212 (REPLACE, 0.6).** It contains:
  - `flutter-ci.yml` also runs on push to main, and never cancels those runs;
  - `android-integration.yml` gets a Google Sign-In readiness summary;
  - an Android release, Firebase and signing state doc dated 8 Nov.

  Carry the two workflow changes in a small fresh PR (main lacks both). Refresh or drop the dated doc, which describes a state from before #218 and #219.
- **#220 (MERGE, 0.8).** It is known. Before merging:
  1. Merge backend #417 first. Without it the cut-out is not saved; the owner flow still works.
  2. Test the ML Kit "Auto" cut-out on a real Android phone, as the PR itself asks.

  No money paths. It uploads files, so it touches auth only through #417's guard.

---

## Business portal detail

- **#118 and #119 (REPLACE by the coming `feat/portal-experience` PR, 0.85).** Both heads are ancestors of `feat/portal-experience`, so nothing needs carrying. Their backend dependencies (#412, #414, #418) are merged. #119 is stacked on #118 and never ran `validate`; `feat/portal-experience` adds "CI runs on every pull request, whatever its base". Practical tip: retarget #119 to `main` before merging the portal-experience PR with a merge commit. GitHub will then mark both #118 and #119 as merged instead of leaving #119 open.
- **#116 (CLOSE, 0.85).** `feat/portal-experience` already lists all seven `BusinessOrderStatus` values, including DISPUTED and REFUNDED, in `src/lib/ordersModel.js`. Merging #116 into it conflicts in both files. The only thing not there: `refetchInterval: 30_000` and `refetchOnWindowFocus` on the order detail query, a two-line follow-up if wanted.
- **#117 (REPLACE by `feat/portal-till`, 0.75).** #117 (head `05859069`, CI green) does three things:
  - stops offering a new sale while the backend refuses POS settlement;
  - archives rather than deletes resolved queued sales;
  - adds the merchant-cash disclosure and prices the catalogue from the real product contract.

  Backend #419 re-opens the till for cedi cash, so #117's "no new sale" gate becomes false the day #419 merges. The local, unpushed `feat/portal-till` (`44c7ac3b`, 29 Nov) already merges `wp-k-pos-contract` (= #117) and adds a till model and components for #419. Its commit says `POS.jsx` is not wired yet, and it conflicts with `feat/portal-experience` in `src/pages/POS.jsx`.

  Carry over from #117: archive-not-delete resolution, the cash disclosure, catalogue pricing, the browser recovery E2E. Drop: `POS_NEW_SALE_COMMITTABLE=false` and the AZM/Split paths. Finish the till on top of portal-experience; it ships together with backend #419.

## Admin portal detail

- **#101, #102 and #103 (REPLACE by the coming `feat/admin-desk` PR, 0.85).** All three heads are ancestors of `feat/admin-desk` (24 commits ahead of main). Their backend dependencies (#405, #411, #413) are merged. #102 and #103 are stacked and never ran `validate`. #101 alone would break once backend #421 lands, because #421 requires a second factor on money-setting writes; admin-desk has that (`3aad353`). Same tip as above: retarget #102 and #103 to `main` before merging admin-desk with a merge commit.
- **#100 (REPLACE, 0.75).** It adds the operator actions for payouts parked in NEEDS_MANUAL_REVIEW:
  - RESUME, REJECT or ESCALATE, each with a required reason;
  - the backend's 409 blockers shown on the row.

  The backend route `POST /api/admin/withdrawals/:id/resolve-review` exists on main. `feat/admin-desk` reads the needs-review queue (`readers/ops.hooks.js`) but has no resolve action. Merging #100 into it conflicts in 5 files, and the 27 Nov recon found #100 shows any error as "no parked payouts". Carry the resolve facade, the zod contracts and the action UI onto admin-desk after it lands, with a separate error state. The backend side still has the recon's open point: eligibility is computed outside the transaction, with no second approver.

## Planning detail

- **Merging is blocked.** Planning main requires one approving review with admins enforced, so none of these 22 can merge as things stand. Closing a PR keeps its branch, so nothing is lost by closing.
- **Status snapshots (#70, #72, #73, #74, #76, #77): CLOSE.** They record PR, CI and handoff states from 6 Oct to 4 Nov that have all moved on. The 27 Nov recon report and the Docs plan replace them.
- **#79: CLOSE (0.7).** It records the founder-approved two-wallet GHS/USDC programme in `START_HERE.md`. The programme was built and merged (#392, #405). Confirm the decision is written in the Docs plan, then close.
- **#81 and #82: CLOSE (0.7 to 0.75).** Review and deep-dive records for WP-H and WP-I at SHAs that were later corrected and merged. Keep the branches as the audit trail.
- **#71: CLOSE (0.6).** Spec of 12 Oct for Home, drawer, themes and settings. Frontend main has the profile QR (`azaman://user`), the logo-fill launcher and physical cards; an accent palette was not found. Sweep anything unbuilt into the backlog, then close.
- **#60: CLOSE (0.9).** Temporary by its own description; #61 to #69 replace it.
- **#61 to #69: NEEDS OWNER (0.6).** These are the 4 Oct overhaul pack:
  - foundation;
  - marketplace discovery and verticals;
  - chat hub and story rail;
  - story viewer and editor;
  - susu in chat;
  - companion.

  The app has changed a lot since (#209, #210, #218, #219). **Decision:** is the overhaul pack still the product direction? If yes, record it in the Docs plan and sweep its open items into the backlog. Either way, close the PRs (they cannot merge) and keep the branches.
- **#75: NEEDS OWNER (0.6).** The multi-asset money and settlement architecture of 26 Oct. **Decision:** adopt it as the reference money architecture, or close it as superseded by the two-wallet design that was built.
- **#80: NEEDS OWNER (0.7).** The Bluetooth Beacon / Presence plan package (21 files including assets). Same decision as frontend #213.
