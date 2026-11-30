# Stage 1: integrated and tested together (30 Nov 2026)

Stage 1 of the plan: no new features; get what was built onto one clean branch per repository, tested together against a real backend, reviewed, and up for merge.

## What was done

1. **Portal CI on every pull request.** Both portals' `ci.yml` ran only for pull requests into `main`, so stacked pull requests (business #119, admin #102 and #103) never ran CI. Every pull request now gets the full run.
2. **A real backend, locally.** No Postgres or Docker on the machine, so the database is PGlite behind a small TCP shim that serialises connections, keeps a connection inside a transaction until it ends, and renames each connection's prepared statements. Built the production way:
   - the Prisma schema (`prisma db push`);
   - the 26 installers CI runs, in CI's order (`.github/workflows/test.yml`);
   - the 9 the production release runs that CI does not (`npm run release`: prod-drift remediation, susu overlay and seed, saved service accounts, phase 3, settlement witness, observation wallet, execution identity, step-up grant);
   - the demo seed (`prisma/seed-demo.js`, which needed two fixes to run on today's schema: a stale adapter import, and bookings that overlapped in time, which the reservation-capacity installer refuses).

   The backend runs on it with every provider mocked and no Redis (no scheduled jobs). Each test run uses its own copy of a snapshot.
3. **Both portals against it** (`npm run test:real` in each portal; skipped without `REAL_API_URL`).
   - **Business portal:** 183 checks, covering:
     - every menu page as the owner of each kind of business, staff with and without each right, and an admin looking in;
     - writes: a product, a title edit by a manager without the payroll right, an invoice, a kitchen ticket, a check-out, a trip, the look.
   - **Admin portal:**
     - every menu page as the super admin;
     - the role-sensitive pages as finance, compliance, support and read-only admins;
     - the Fee Lab chain end to end, 13 of 13 (permission; wrong, right and used codes; the password path; two admins publishing at once; the audit history; bounds; a publish whose answer is lost);
     - Money Settings the same way, with scheduled changes.
4. **What that found on the server** (fixed in backend #423):
   - rate limits that refused most portal pages;
   - the login answer missing who signed in, so every staff admin was refused at sign-in;
   - an owner of several businesses moved between them;
   - an admin looking in refused on many routes;
   - money-settings double saves, and a code spent on a refused value;
   - unguarded admin lists;
   - ads posted for another business, or for an unverified one by an admin;
   - the role and rights ceiling, feedback and time-off identity, hiring with pay;
   - housekeeping, trips paging, ingredient stock, analytics revenue, the dispute's frozen amount;
   - check-in and boarding acting on the owner's other business.
5. **Reviews, recorded on the pull requests.** Independent reviews of each portal branch and of each backend branch. Every finding fixed, then a second check that each was closed at the final commit:
   - business portal #120: a stored-XSS bypass in the storefront preview, edits wiped on focus, and others;
   - admin portal #104: a stored XSS through document links, double-sendable confirms, money moved on one click, and others;
   - backend #421, #422 and #423 (two reviews of the security release).
6. **Every open pull request given a verdict:** `2026-11-30_pr-verdicts.md`.

## Pull requests (in merge order)
- Backend #421 (security release) → #422 (portal server faults) → #423 (what the portals met on a real server).
- Business portal #120 (supersedes #118, #119). Admin portal #104 (supersedes #101, #102, #103).
- The portals deploy from `main`: they merge after the backend release (stage 2).

## Lessons
- **Stubbed tests miss schema faults.** Stubbed-Prisma tests pass queries the real schema refuses. The local real stack caught what they did not (see the many "always failed" routes in #422).
- **A local real run must include the release installers, not only CI's.** Production runs both.
- **The shim's single session has limits.** Code that, inside a transaction, waits on a query sent over another connection hangs on it. It would not on a real server, so do not report that as a server fault.
