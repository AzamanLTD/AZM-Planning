# AZAMAN current state

**Last reconciled:** 2026-11-30 UTC
**What this is:** the one record of what is merged, what is live, what is switched on, what has been tested together, and what is blocked. The working plan (stages 0 to 5, the backlog and the owner's decisions) is in the shared Docs plan. The record this file replaced, last reconciled on 2026-10-01, is in `archive/CURRENT_STATE_2026-10-01.md`.

Evidence rule: a line here names a commit, a pull request, a check run or a test run. "Not verified" says so.

## 1. Live (production)

| Surface | Live version | How it gets there | Notes |
|---|---|---|---|
| Backend (Render, `AZM-backend`) | `48c17ab`, deployed 2026-10-15 (manual) | Manual deploy by the owner; the production release runs `npm run release` (installers) and follows `DEPLOY_RUNBOOK.md` | Nothing merged since 15 Oct is live. Render's Free plan does not run the Pre-Deploy Command, so a plain deploy would skip the newer database installers. |
| Business portal (`AZM-businessPortal`) | `main` `f859fbb1` | Vercel builds `main` | Not verified on 30 Nov that Vercel's live build is that commit. |
| Admin portal (`AZM-adminPortal`) | `main` `2e988a9` | Vercel builds `main` | As above. |
| App (`AZM-frontend`) | Not in the stores | Owner to open the store accounts | `main` `a556f8c5` (#219 merged). |

Known exposure while the backend stays at `48c17ab`: the unauthenticated legacy deposit webhook (retired on `main` by #407's change, `80497832`), and every fault fixed by #421 (below).

## 2. Merged on `main`, not live

- Backend `main` `72655698` (2026-11-30): includes #405 (WP-H/WP-I), #407's webhook retirement, #416 (stay penalties), #418 (staff counts by right), #420 (a business's portal look kept on the server; no database change).
- Planning `main` `e14fe16` (2026-10-06): this repository; its `main` needs one approving review with admins enforced, and the only account cannot approve its own pull requests, so nothing merges here until that rule or the reviewers change.

## 3. Open, reviewed, waiting to merge (in order)

| # | What | State |
|---|---|---|
| Backend #421 `fix/security-release` | The security release: account secrets no longer sent (2FA seed, PIN hashes, refresh tokens, push tokens, vendors' payment details, customers' account rows), access checks on sockets, trades, chats, webhooks and staff data, and the money paths (dispute rulings settle the trade's own frozen amount exactly and once; cedi payouts sized for approval at a fresh rate, failing closed; treasury needs fees.manage; money settings need the second factor) | Two independent reviews, every finding fixed. CI: see the PR. Releasing it is the owner's. |
| Backend #422 `fix/portal-server-faults` (on #421) | Server routes the portals read that failed for everyone (wrong models, fields, statuses), figures that were zeros, wrong refusals, plain faults | Reviewed, findings fixed. Full test workflow run by hand (stacked PRs into a non-main base do not trigger it). |
| Backend #423 `fix/portal-integration-faults` (on #422) | Faults found by running both portals against a real local server: rate limits that refused most portal pages, an owner of several businesses moved between them, admin look-in refused, login answer missing who signed in (every staff admin locked out of the admin portal), money-settings double saves, unguarded admin lists, ad posts for another business, role and rights ceiling, and more | Reviewed; findings fixed. |
| Business portal #120 `feat/portal-experience` | The new portal: the desk, the look engine, every page reading the server's real answers, staff by right, the real-backend test suite. Carries #118 and #119. | Independent review, findings fixed and verified at the final commit. |
| Admin portal #104 `feat/admin-desk` | The same for the admin portal, with the Fee Lab chain proven end to end and Money Settings' second factor and revision guard. Carries #101, #102, #103. | Independent review, findings fixed and verified at the final commit. |
| Backend #417, App #220 | Photo Studio (staff right, guarded upload, cut-out) | Reviewed earlier; CI green. Owner to try on an Android phone. |
| Backend #419 | Cedi till sales | Needs its blocking fault fixed (stage 3). |

Order: #421, then #422, then the stage 1 server fixes, then the two portal pull requests (they deploy from `main`). The admin portal's Money Settings needs the server's revision guard and second factor, and works against the current server too.

## 4. Switched on

Not verified on 30 Nov. Production flags and provider modes (e.g. `STEP_UP_ENFORCEMENT`, `KOTANI_PROVIDER`, `MOOLRE_PROVIDER`, `REDIS_URL`) are the owner's to read and record here. Known: without a fresh Kotani rate, cedi quotes and deposits fail closed, and with #421 cedi payouts need top-tier approval.

## 5. Tested together

- **Both portals against a real backend (2026-11-30).** A production-shaped database built locally (PGlite; the Prisma schema, the 26 installers CI runs, the 9 the production release adds, the demo seed), with the backend at `fix/portal-server-faults` plus the stage 1 fixes and every provider mocked.
  - Business portal `npm run test:real`: 183 checks across every menu page as the owner of each kind of business, staff with and without each right, and an admin looking in, plus writes (a product, a title edit without the payroll right, an invoice, a kitchen ticket, a check-out, a trip, the business's look). 182 passed; 1 pinned as failing until an owner of several businesses can keep the one they work in.
  - Admin portal `npm run test:real`: every menu page as the super admin and the role-sensitive pages as finance, compliance, support and read-only admins; the Fee Lab chain (permission, wrong/right/used code, password path, two admins at once, audit history, bounds, a publish whose answer is lost) passed 13 of 13; Money Settings 7 of 8 before the server's revision guard, which fixed the eighth.
  - How to rebuild the local stack: the portals' `e2e/real/` READMEs and the stage 1 record below.
- **Not yet tested together:** the app against the release candidate; a deployed staging environment; real providers in sandbox.

## 6. Blocked, and on whom

- **Owner:** authorise and run the production release (stage 2); open the store accounts; try Photo Studio on Android; the decisions listed in the Docs plan (notifications for staff, the second factor on the remaining money writes, the admin demo credit, Presence, the bills provider, the October overhaul pack, vendor approval's right, the self-ordering screen); close the 29 pull requests marked CLOSE (`progress/2026-11-30_pr-verdicts.md`); Planning's review rule.
- **Release checks:** production has the Staff & Access tables (created only by migration `20260828040000`); rotate webhook secrets and review webhooks; disputed trades an earlier ruling emptied need a person.
- **App:** money-out flows send no second factor (app #215 to be rebuilt on `main`, stage 3); routes the app calls that the server lacks (bookmarks, social proof, notification delete, deposit status, trade-account methods: backend #375, #377, #378, #360 to port).
- **Known open faults:** a staff member's business for owners of several businesses on a few transit and reservation services (being fixed in the stage 1 server pull request); the Fee Lab has no scheduled changes and refusals leave no audit row (product choices).
