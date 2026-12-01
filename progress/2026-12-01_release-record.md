# Backend release record: 48c17ab to 9f3dc0e4 (1 Dec 2026)

> **Update, 1 Dec: rehearsed and fixed.**
>
> I rehearsed the release locally. The database was empty and built the way production is: the `48c17ab` schema plus the three installers Render's build command runs. I then ran every step of the chain except the Render identity guard.
>
> **What the rehearsal found:**
> - **The chain stopped at step 4, not 16.** `seed-susu-foundation` reads `User` through Prisma.
> - **The last step failed too.** `verify-authority-boundary` called production's shape (no activation table, owner connection) DRIFT.
>
> **The fix: backend #425.**
> - The drift installer (step 1, also run at boot) now creates `User.nativeGhsBalance` and `FraudAssessment.asset`/`amountExact`.
> - The `SavedBankBeneficiary` foreign key is added.
> - The verifier reports that shape as ABSENT.
>
> With #425:
> - all 32 steps run from the live schema, and run a second time without error;
> - the only remaining schema difference is the `FiatLiquidityAuthorityActivation` table, a DBA action by design and not needed in legacy mode.
>
> **Still open below:** the environment variables, the scheduler's Redis requirement, how the chain will run on Render, and the open questions. Backend #426 adds `scripts/list-stranded-disputes.js` (read only) for the disputed-trades check.
>
> **Rehearsed again, 1 Dec, on what `main` will be.** That is #423 with #424, #425, #426, #417 (product photos) and #419 (till cash sales) merged.
> - **The release:** all 32 steps ran from the live schema, with the same single remaining difference (the activation table).
> - **The test suite, without a database:** it failed no suite that #423 alone does not, and it added 66 passing tests.

Production runs `48c17ab` (deployed 15 Oct 2026). This release takes it to `9f3dc0e4`, the head of `fix/portal-integration-faults`, which is what `main` will be once #421, #422 and #423 merge. That is 586 commits. On the database side there are **27 changes**: one enum value, nine new tables, new columns or constraints on sixteen existing tables, and one data backfill. Thirteen new installers and two changed ones carry them, and `npm run release` grows from 18 commands to a guard plus 32 commands.

**The release cannot go out as it stands.**
- **Missing column on `User`.** No installer creates `User.nativeGhsBalance`. Prisma selects that column on every User read that does not name its columns, login included, so login and sign-up would fail. The GHS-wallet installer (release step 16) adds a CHECK on that column, so it would fail too and stop the chain there.
- **Two more schema items have no installer.** These are `FraudAssessment.asset`/`amountExact` and the `FiatLiquidityAuthorityActivation` table.
- **The last step will probably fail.** It is `verify-authority-boundary`, and it will very likely report DRIFT on Neon's default owner role.
- **A plain deploy installs none of this.** Render's live Build Command runs three installers. The `npm run release` set as Pre-Deploy never runs on the free plan.

**Outside the database:**
- `QR_CHECKIN_SIGNING_KEY` is new and required: the server will not start without it.
- `OTP_HASH_SECRET` is new and required: SMS codes fail without it.
- Scheduled jobs now stop unless Redis answers over TLS or `SCHEDULER_SINGLE_INSTANCE=true` is set.
- Two one-time steps follow the deploy: grant the `customers.messages` right, and rotate every webhook signing secret.

Conventions used below:
- **Step numbers.** They count commands with the guard excluded, as `DEPLOY_RUNBOOK.md` does. So step N is `&&` segment N+1.
- **Paths.** Paths are in the backend repo unless stated.
- **What "idempotent" means here.** A second run changes nothing and fails nothing.

---

## 1. Every database change

Each row says which installer creates the change (and which `.sql` file, where there is one), and which release step runs it.

| # | Change | Installer (SQL file) | Step | Idempotent | Notes |
|---|---|---|---|---|---|
| 1 | Enum value `BizNotifType.DINE_IN_BILL_REQUESTED` | `infra/install-prod-drift-remediation.js` (stage 1, `ALTER TYPE … ADD VALUE IF NOT EXISTS`) | 1 | Yes | Commit 52e8e393. Also runs at every boot (`infra/autoRelease.js`), so a plain deploy adds it. |
| 2 | New table `SavedServiceAccount`: 3 indexes (one of them the partial unique `SavedServiceAccount_one_primary_per_service`), FK to `User`, 2 CHECKs (`_verificationStatus_check`, `_verifiedAt_check`), column `serviceTemplateVersion` | `infra/install-saved-service-accounts-overlay.js` | 8 | Yes (constraints guarded by `duplicate_object`) | Mirrors migrations `20261030120000` and `20261030200000`. |
| 3 | New table `ProviderSettlementWitness` (18 columns); unique `openingDedupKey`, unique `observationKey`, index (`provider`, `openingDedupKey`) | `infra/install-wp-i-settlement-witness.js` | 12 | Yes | Creates two roles and grants only if `WP_I_PROVISION_WITNESS_ROLES=1` (off by default). |
| 4 | `FiatLiquidityReceipt.walletAccount` TEXT, index `FiatLiquidityReceipt_walletAccount_idx`, and a backfill `UPDATE` from `ProviderSettlementWitness` | `infra/install-fiat-liquidity-overlay.js` (changed) | 13 | Yes (fills only NULLs) | Needs step 12 first. Commit e85219d4. |
| 5 | `FiatLiquidityState.authorityActivatedAt` TIMESTAMP(3), nullable | `infra/install-fiat-liquidity-overlay.js` (changed) | 13 | Yes | Commit ed0dd27b. Migration `20261107000000`. |
| 6 | `FiatProviderEvent.walletAccount` TEXT, column comment, index `FiatProviderEvent_walletAccount_idx` | `prisma/sql/2026-11-18-fiat-provider-event-wallet-account.sql`, applied by both `install-fiat-liquidity-overlay.js` (step 13) and `install-wp-i-observation-wallet-overlay.js` (step 14, in one transaction) | 13, 14 | Yes | Declared in the schema since 9227f9f8 (20 Nov). The runbook (lines 237–249) and the step-14 installer's header still say it is not declared; both are out of date. |
| 7 | New table `FxSavedRate`: unique `pair`, index (`pair`, `savedAt` DESC), 3 CHECKs (`_pair_canonical`, `_rate_positive`, `_demo_honesty`) | `infra/install-ghs-wallet-overlay.js` | 16 | Yes (drop-then-add) | Writes a demo rate row only if `DATABASE_URL` contains "test" anywhere (password included) or `DEMO_RATE_SEED` is set. |
| 8 | `User.nativeGhsBalance` DECIMAL(20,8) NOT NULL DEFAULT 0, plus CHECK `User_nativeGhsBalance_nonnegative` | **Column: no installer.** CHECK: `install-ghs-wallet-overlay.js` | 16 | n/a | **Gap.** See below. Commit 7081b55b. |
| 9 | `GlobalSettings.nativeGhsSettlementEnabled` and `GlobalSettings.nativeGhsWithdrawalEnabled`, both BOOLEAN NOT NULL DEFAULT false | `install-native-ghs-settlement-overlay.js` (17) and `install-native-ghs-withdrawal-overlay.js` (18) | 17, 18 | Yes | Both default off. |
| 10 | `Withdrawal.amountGhs` DECIMAL(20,2) and `Withdrawal.settlementCurrency` TEXT | `install-native-ghs-withdrawal-overlay.js` | 18 | Yes | |
| 11 | `TransactionHistory.amountGhs` and `TransactionHistory.settlementCurrency` | `install-native-ghs-withdrawal-overlay.js` | 18 | Yes | |
| 12 | New table `SavedBankBeneficiary`; unique (`userId`, `accountNumberHmac`), index (`userId`, `status`) | `install-native-ghs-withdrawal-overlay.js` | 18 | Yes | **Partial gap.** The FK to `User` and the partial unique index `SavedBankBeneficiary_one_primary_per_user` exist only in migrations `20261103120000` and `20261103190000`. |
| 13 | `BusinessProfile.offeredCategories` `"BusinessCategory"[]` NOT NULL DEFAULT empty array, with a NULL backfill and SET NOT NULL | `install-business-offered-categories-overlay.js` | 25 | Yes (fails closed on type drift) | Also runs at every boot (`infra/autoRelease.js:168-184`). |
| 14 | `BusinessOrder`: `currency` VARCHAR(8), `amountGhs` DECIMAL(20,2), `amountUsdc` DROP NOT NULL, 3 CHECKs (`ck_businessorder_currency_shape`, `_currency_allowed`, `_amount_present`) | `prisma/sql/2026-11-15-business-order-currency-contract.sql` via `install-business-currency-overlay.js` | 26 | Yes (drop-then-add) | Each run re-checks every row while holding a lock that blocks all reads and writes on the table. |
| 15 | New table `AdminMoneySettingRevision`: 2 indexes, 2 CHECKs, function `admin_money_setting_revision_append_only`, 3 triggers (`_no_update`, `_no_delete`, `_no_truncate`) | `install-admin-money-settings-overlay.js` | 27 | Yes | The GHS CHECK is dropped and re-added, so it fails if an existing row breaks it. |
| 16 | `DineInTab`: `currency` plus `subtotalGhs`, `taxTotalGhs`, `tipGhs`, `grandTotalGhs`; CHECKs `ck_dineintab_currency_allowed` and `_currency_shape` | `prisma/sql/2026-11-16-dine-in-currency-contract.sql` via `install-dine-in-currency-overlay.js` | 28 | Yes | Every existing row passes: currency NULL, no cedi values. |
| 17 | `DineInTabItem`: `unitPriceGhs`, `lineTotalGhs`; CHECK `ck_dineintabitem_ghs_complete` | same | 28 | Yes | |
| 18 | `BusinessLedgerEntry`: `currency`; `amount` DROP NOT NULL; 3 CHECKs (`ck_businessledgerentry_*`) | same | 28 | Yes | |
| 19 | `BusinessInvoice`: `currency` plus `subtotalGhs`, `taxTotalGhs`, `tipGhs`, `billTotalGhs`, `customerPaidGhs`; 2 CHECKs | same | 28 | Yes | |
| 20 | `BusinessInvoiceLineItem`: `unitPriceGhs`, `lineTotalGhs`; CHECK `ck_invoicelineitem_ghs_complete` | same | 28 | Yes | |
| 21 | `BusinessInvoiceTaxLine.computedAmountGhs` | same | 28 | Yes | |
| 22 | New table `ActionStepUpGrant`: unique `tokenHash`, 2 indexes, function `azm_step_up_grant_guard`, trigger `ActionStepUpGrant_no_reuse` | `install-action-step-up-grant.js` | 29 | Yes (checks the result and exits 1 if wrong) | |
| 23 | New table `ProviderObservationClaim`: unique `observationKey`, indexes on `purpose` and (`provider`, `createdAt`) | `infra/sql/provider-observation-claim.sql` via `install-provider-observation-claim.js` | 30 | Yes | Runs in one transaction with #24. |
| 24 | **Data:** a backfill writes one claim row for each historical Moolre deposit or witness it finds (purpose `CUSTOMER_DEPOSIT`, `TREASURY_WITNESS` or `QUARANTINE`). It also adds or extends open `ReconciliationException` cases (entityType `DEPOSIT_FIAT`). | `install-provider-observation-claim.js` | 30 | Yes: a re-run inserts nothing; it exits 2 and writes nothing if an existing claim disagrees | Blocks writes to the claim table while it runs: needs a maintenance window (runbook lines 260–268). Needs `ReconciliationException`, created at step 11. |
| 25 | New table `AppUnlockTotpClaim` (Prisma model `TotpStepClaim` via `@@map`): unique (`userId`, `step`), index (`userId`, `createdAt`) | `install-app-unlock-totp-claim.js` | 31 | Yes (checks the result) | |
| 26 | `FraudAssessment.asset` VARCHAR(10) NOT NULL DEFAULT 'USDC' and `amountExact` DECIMAL(30,8) NOT NULL DEFAULT 0, plus an index and a backfill | **No installer.** Migration `20261103220000_fraud_assessment_asset_semantics` only. | none | n/a | **Gap.** Commit 637a1741. |
| 27 | New table `FiatLiquidityAuthorityActivation`: singleton and evidence CHECKs, function `azm_authority_activation_immutable`, triggers | **No release installer.** Migration `20261110230000` only. `install-authority-activation-roles.js` assumes the table already exists. | none | n/a | **Gap (does not break reads).** Commit da969387. |

None of the above is applied by a plain deploy, except #1 and #13 (at boot).

### Gaps: in the schema, but no installer creates them

1. **`User.nativeGhsBalance` (#8): this blocks the release.**
   - **Login and sign-up break.** Login (`controllers/authController.js:312`) and many middleware reads do `prisma.user.findUnique` without naming columns, so every one of them selects this column. User creates return all columns too, so sign-up breaks as well.
   - **The installer header assumes `db push`.** `infra/install-ghs-wallet-overlay.js:13` says the column "is created by prisma db push". Production gets no `db push`.
   - **The chain stops at step 16.** That installer's first statement is the CHECK on this column (lines 40–42), so it fails there. Steps 1–15 stay applied; steps 16–32 never run. `FxSavedRate` (#7) is created after that statement, so it is not created either.
   - **CI does not catch it.** CI runs `prisma db push --accept-data-loss` before the installers (`.github/workflows/test.yml:187`), so the column always exists there.
2. **`FraudAssessment.asset` and `amountExact` (#26).**
   - **New assessments are silently lost.** Every new assessment write fails, and the error is swallowed (`services/fraudDetectionService.js:524-549`).
   - **The admin list fails.** The admin list `GET` (`routes/fraudRoutes.js:32` → `getAssessments`) errors.
   - **I cannot tell whether the table exists on production at all.** It was created by migration `20260728_add_fraud_detection`; no installer creates it.
3. **The `FiatLiquidityAuthorityActivation` table (#27).**
   - **It breaks no reads.** No Prisma model read touches it.
   - **Legacy mode tolerates its absence.** The default `AUTHORITY_ENFORCEMENT_MODE` (legacy) never needs it. With `tri_state`, every authority read would answer UNKNOWN.
   - **It stays missing.** The DBA activation installers assume it exists, so nothing on the production path ever creates it.
   - **It affects step 32.** See section 2.
4. **`SavedBankBeneficiary` FK and one-primary index (#12).**
   - **What this leaves open.** Deleting a user leaves orphan payees, and two "make primary" requests can race to two primaries.
   - **Reads are unaffected.** Nothing here breaks a read.

`docs/release-baseline.md` says the chain assumes "every table Prisma declares … is already provisioned at the release commit". In other words, it assumes a `db push`. The runbook says `db push` is not a production DDL path. The two documents disagree, and the three gaps above sit exactly between them.

### Created by an installer, but not declared in the schema

None of these affects Prisma reads.
- **CHECK constraints.** The CHECKs in #2, #7, #8, #14–#20. Prisma cannot express CHECKs.
- **Functions and triggers.** Those in #15 and #22.
- **A partial unique index.** `SavedServiceAccount_one_primary_per_service`.
- **Undeclared indexes.** `FiatProviderEvent_walletAccount_idx` and `FiatLiquidityReceipt_walletAccount_idx`.
- **Column comment.** The comment on `FiatProviderEvent.walletAccount`.
- **A database default.** `ProviderObservationClaim.updatedAt` gets one; the schema only has `@updatedAt`.
- **Optional witness roles.** Created at step 12, only on request.
- **Backfilled rows.** The rows from #4, #13 and #24.

---

## 2. Installer order

### `npm run release` at HEAD (package.json), compared with 48c17ab

Legend for the "Run elsewhere" column:
- **BUILD**: run today by Render's live Build Command.
- **BOOT**: run at every process start by `infra/autoRelease.js` or `src/boot/businessOS.js`. These are non-fatal, background, and no barrier before traffic.

| Seg | Step | Command | At 48c17ab | Run elsewhere |
|---|---|---|---|---|
| 1 | guard | `infra/verify-release-target.js` | new | none |
| 2 | 1 | `install-prod-drift-remediation.js` | step 1 (one enum value added) | BOOT |
| 3 | 2 | `install-susu-overlay.js` | step 2 | BOOT |
| 4 | 3 | `install-transaction-quote-overlay.js` | step 3 | BOOT |
| 5 | 4 | `seed-susu-foundation.js` | step 4 | BOOT, only if the treasury row is missing |
| 6 | 5 | `install-business-os-overlay.js` | step 5 | BOOT (`src/boot/businessOS.js:51`) |
| 7 | 6 | `install-inventory-restock-overlay.js` | step 6 | **BUILD** |
| 8 | 7 | `install-reservation-capacity-overlay.js` | step 7 | **BUILD** |
| 9 | 8 | `install-saved-service-accounts-overlay.js` | **new** | none |
| 10 | 9 | `install-e2ee-server-blind-overlay.js` | step 8 | **BUILD** |
| 11 | 10 | `install-phase3-overlay.js` | step 9 | none |
| 12 | 11 | `install-payout-reconciliation-infra.js` | step 10 | none |
| 13 | 12 | `install-wp-i-settlement-witness.js` | **new** | none |
| 14 | 13 | `install-fiat-liquidity-overlay.js` | step 11 (changed) | none |
| 15 | 14 | `install-wp-i-observation-wallet-overlay.js` | **new** | none |
| 16 | 15 | `install-model-b-settlement-overlay.js` | step 12 | none |
| 17 | 16 | `install-ghs-wallet-overlay.js` | **new** | none |
| 18 | 17 | `install-native-ghs-settlement-overlay.js` | **new** | none |
| 19 | 18 | `install-native-ghs-withdrawal-overlay.js` | **new** | none |
| 20 | 19 | `install-r16-execution-identity-overlay.js` | step 13 | none |
| 21 | 20 | `install-r19-smartroute-execution-snapshot-overlay.js` | step 14 | none |
| 22 | 21 | `install-r42-idempotency-overlay.js` | step 15 | none |
| 23 | 22 | `install-payment-requests-overlay.js` | step 16 | none |
| 24 | 23 | `install-business-price-overlay.js` | step 17 | none |
| 25 | 24 | `install-marketplace-discovery-overlay.js` | step 18 (last) | BOOT |
| 26 | 25 | `install-business-offered-categories-overlay.js` | **new** | BOOT (new) |
| 27 | 26 | `install-business-currency-overlay.js` | **new** | none |
| 28 | 27 | `install-admin-money-settings-overlay.js` | **new** | none |
| 29 | 28 | `install-dine-in-currency-overlay.js` | **new** | none |
| 30 | 29 | `install-action-step-up-grant.js` | **new** | none |
| 31 | 30 | `install-provider-observation-claim.js` | **new** | none |
| 32 | 31 | `install-app-unlock-totp-claim.js` | **new** | none |
| 33 | 32 | `verify-authority-boundary.js` (checks only, creates nothing) | **new** | none |

What the table shows:
- **The old commands keep their order.** The 18 commands of 48c17ab keep their relative order.
- **What is new.** 14 commands plus the guard are new.
- **Boot-only steps.** Boot also runs four steps that are not in the chain: retail-checkout-integrity, the wallet-address overlay, the azamanId backfill and the idNumber encryption.

### Order dependencies and hazards (read from the code)

- **The guard must pass before anything runs.** The guard (`infra/lib/releaseTargetGuard.js`) needs all of these:
  - the Render service `srv-da1pvvrncjis73fru9fg`, branch `main`, and `IS_PULL_REQUEST=false`;
  - the database at `ep-crimson-cell-ab81e3bp…/neondb:5432`;
  - an Ed25519 `AZM_DEPLOY_AUTH_TOKEN` signed for that exact `RENDER_GIT_COMMIT`.

  It also refuses any `DATABASE_URL` query parameter outside `sslmode`, `sslcert`, `sslrootcert`, `application_name`, `connect_timeout` and `schema` (lines 63, 280–281).
- **Steps that need an earlier step.**
  - Step 13 needs step 12: its backfill reads `ProviderSettlementWitness`.
  - Step 14 needs step 13: it refuses if `FiatProviderEvent` is absent.
  - Step 30 needs step 11 (`ReconciliationException`) whenever it has cases to record, and step 12.
- **Step 16 fails on production** while #8 has no installer. Everything after it is not applied.
- **Step 32 will very likely fail on production.**
  - **What the check records.** `inspectEnforcement` (`src/services/authorityActivationEnforcement.js:690-723`) records `SESSION_IDENTITY_PRIVILEGED` when the connecting role has CREATEROLE or CREATEDB. Roles that Neon creates normally have both; I have not confirmed the production role's attributes, so run check B2. It then records `TABLE_MISSING` and returns early, because #27 is absent.
  - **How that becomes DRIFT.** `infra/verify-authority-boundary.js:49-64` only passes as ABSENT when TABLE_MISSING is the *only* problem. The early return also leaves out the two "never installed" findings. So the verdict is DRIFT, and the step exits 1.
  - **Where that leaves things.** All earlier DDL would already be committed, but the Render build would fail and the old version would keep serving.
  - **What the tests cover.** `__tests__/wp-h-authority-release-stage.test.js` has no case with both problems.
  - **How to confirm.** Use the role check in section 3.
- **The full chain has never run on production.** Pre-Deploy never executes on the free plan, so the first run will also run the 18 older commands.
  - Some of their objects may have arrived by other paths: the guarded workflows, the converge workflow, or boot. Which ones did, I cannot tell from code.
  - One older step is not just additive. Step 21 (r42) drops the legacy `IdempotencyKey` table if it is empty, and refuses if it holds rows (runbook lines 500–512).
- **What a plain deploy of HEAD does today** (live Build Command, see `DEPLOY_RUNBOOK.md:38`):
  1. The build runs steps 6, 7 and 9, all unchanged since 48c17ab.
  2. Boot adds #1 and #13.
  3. Everything else is missing, so Prisma reads fail on all of these:
     - `User`, which never gets the column in any case;
     - `GlobalSettings`, `Withdrawal`, `TransactionHistory`;
     - `BusinessOrder`, `DineInTab`, `DineInTabItem`, `BusinessLedgerEntry`;
     - `BusinessInvoice`, `BusinessInvoiceLineItem`, `BusinessInvoiceTaxLine`;
     - `FiatProviderEvent`, `FiatLiquidityReceipt`, `FiatLiquidityState`, `FraudAssessment`;
     - the nine new tables.
- **Commands deliberately outside the chain.** Each is run by hand, and none belongs in this release except the last two:
  - `infra/install-authority-activation-roles.js`, `infra/install-authority-activation-function.js`, `scripts/p5d-authority-activate*.js` (DBA authority activation);
  - `infra/wp-i/install-witness-provenance.js` (witness role grants);
  - `infra/scripts/backfill-customer-messages-right.js` (in this release; see section 6);
  - `scripts/rotate-webhook-secrets.js` (in this release; see section 6).

---

## 3. Read-only checks after the release

All are `SELECT`s against catalogs or row counts. Run the "before" checks first: they decide whether the release can proceed at all.

**Before the release**

```sql
-- B1. Does the column the chain assumes exist? 0 rows = step 16 will fail.
SELECT 1 FROM information_schema.columns
 WHERE table_schema='public' AND table_name='User' AND column_name='nativeGhsBalance';

-- B2. Role attributes of the production connection (step 32). Any of createrole/createdb/
--     replication/bypassrls true, with #27 absent, gives DRIFT.
SELECT session_user, current_user, rolsuper, rolcreaterole, rolcreatedb, rolreplication, rolbypassrls
  FROM pg_roles WHERE rolname = session_user;

-- B3. Objects the older chain should have made (which never ran on Render).
SELECT t, to_regclass(format('public.%I', t)) IS NOT NULL AS present
  FROM unnest(ARRAY['FinancialOperation','PaymentRequest','IdempotencyKey','FiatProviderEvent',
                    'FiatLiquidityReceipt','FiatLiquidityState','ReconciliationException',
                    'BusinessPrice','CatalogSectionTaxonomy','FraudAssessment']) AS t;
-- If IdempotencyKey is present: SELECT count(*) FROM "IdempotencyKey";  (rows => step 21 refuses)
```

**After the release, one check per change**

```sql
-- #1
SELECT 1 FROM pg_enum e JOIN pg_type t ON t.oid=e.enumtypid
 WHERE t.typname='BizNotifType' AND e.enumlabel='DINE_IN_BILL_REQUESTED';            -- 1 row

-- #2
SELECT to_regclass('public."SavedServiceAccount"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE schemaname='public' AND indexname IN
   ('SavedServiceAccount_userId_serviceCode_accountFingerprint_key',
    'SavedServiceAccount_userId_serviceCode_createdAt_idx',
    'SavedServiceAccount_one_primary_per_service')) AS idx,                           -- 3
 (SELECT count(*) FROM pg_constraint WHERE conname IN ('SavedServiceAccount_userId_fkey',
   'SavedServiceAccount_verificationStatus_check','SavedServiceAccount_verifiedAt_check')) AS cons; -- 3

-- #3
SELECT count(*) FROM information_schema.columns
 WHERE table_schema='public' AND table_name='ProviderSettlementWitness';              -- 18
SELECT indexname FROM pg_indexes WHERE schemaname='public' AND tablename='ProviderSettlementWitness';
-- pkey, _openingDedupKey_key, _observationKey_key, _provider_openingDedupKey_idx

-- #4 (run the second query only if the first returns 1, 1)
SELECT (SELECT count(*) FROM information_schema.columns WHERE table_schema='public'
          AND table_name='FiatLiquidityReceipt' AND column_name='walletAccount') AS col,
       (SELECT count(*) FROM pg_indexes WHERE indexname='FiatLiquidityReceipt_walletAccount_idx') AS idx;
SELECT count(*) FROM "FiatLiquidityReceipt" r JOIN "ProviderSettlementWitness" w
    ON w."openingDedupKey"=r."dedupKey" WHERE r."walletAccount" IS NULL;               -- 0

-- #5
SELECT data_type, is_nullable FROM information_schema.columns WHERE table_schema='public'
   AND table_name='FiatLiquidityState' AND column_name='authorityActivatedAt'; -- timestamp without time zone, YES
SELECT id, "authorityActivatedAt" FROM "FiatLiquidityState";                         -- NULL (never activated)

-- #6
SELECT (SELECT count(*) FROM information_schema.columns WHERE table_schema='public'
          AND table_name='FiatProviderEvent' AND column_name='walletAccount') AS col,
       (SELECT count(*) FROM pg_indexes WHERE indexname='FiatProviderEvent_walletAccount_idx') AS idx; -- 1, 1

-- #7
SELECT to_regclass('public."FxSavedRate"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE indexname IN ('FxSavedRate_pair_key','FxSavedRate_pair_savedAt_idx')) AS idx, -- 2
 (SELECT count(*) FROM pg_constraint WHERE conname IN
   ('FxSavedRate_pair_canonical','FxSavedRate_rate_positive','FxSavedRate_demo_honesty')) AS checks;             -- 3
SELECT count(*) FROM "FxSavedRate" WHERE "isDemoSeed";                               -- 0 on production

-- #8
SELECT data_type, numeric_precision, numeric_scale, is_nullable, column_default
  FROM information_schema.columns WHERE table_schema='public' AND table_name='User'
   AND column_name='nativeGhsBalance';                                                -- numeric 20 8 NO 0.0
SELECT pg_get_constraintdef(oid) FROM pg_constraint WHERE conname='User_nativeGhsBalance_nonnegative'; -- 1 row

-- #9
SELECT column_name, is_nullable, column_default FROM information_schema.columns
 WHERE table_schema='public' AND table_name='GlobalSettings'
   AND column_name IN ('nativeGhsSettlementEnabled','nativeGhsWithdrawalEnabled');    -- 2 rows, NO, false
SELECT id, "nativeGhsSettlementEnabled", "nativeGhsWithdrawalEnabled" FROM "GlobalSettings"; -- false, false

-- #10, #11
SELECT table_name, column_name, data_type, numeric_scale FROM information_schema.columns
 WHERE table_schema='public' AND table_name IN ('Withdrawal','TransactionHistory')
   AND column_name IN ('amountGhs','settlementCurrency');                              -- 4 rows

-- #12
SELECT to_regclass('public."SavedBankBeneficiary"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE indexname IN ('SavedBankBeneficiary_userId_accountNumberHmac_key',
   'SavedBankBeneficiary_userId_status_idx')) AS idx,                                  -- 2
 (SELECT count(*) FROM pg_indexes WHERE indexname='SavedBankBeneficiary_one_primary_per_user') AS one_primary, -- 0 today (gap)
 (SELECT count(*) FROM pg_constraint WHERE conname='SavedBankBeneficiary_userId_fkey') AS fk;                   -- 0 today (gap)

-- #13
SELECT a.attnotnull, format_type(a.atttypid, a.atttypmod), pg_get_expr(d.adbin, d.adrelid)
  FROM pg_attribute a LEFT JOIN pg_attrdef d ON d.adrelid=a.attrelid AND d.adnum=a.attnum
 WHERE a.attrelid='public."BusinessProfile"'::regclass AND a.attname='offeredCategories' AND NOT a.attisdropped;
-- true, "BusinessCategory"[], ARRAY[]::"BusinessCategory"[]

-- #14
SELECT column_name, character_maximum_length, is_nullable FROM information_schema.columns
 WHERE table_schema='public' AND table_name='BusinessOrder'
   AND column_name IN ('currency','amountGhs','amountUsdc');            -- currency 8 YES, amountGhs YES, amountUsdc YES
SELECT conname FROM pg_constraint WHERE conname IN ('ck_businessorder_currency_shape',
  'ck_businessorder_currency_allowed','ck_businessorder_amount_present');               -- 3

-- #15
SELECT to_regclass('public."AdminMoneySettingRevision"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE tablename='AdminMoneySettingRevision') AS idx,                       -- 3 (pkey + 2)
 (SELECT count(*) FROM pg_constraint WHERE conname IN ('admin_money_setting_value_carrier_check',
   'admin_money_setting_ghs_canonical_check')) AS checks,                                                    -- 2
 (SELECT count(*) FROM pg_trigger WHERE NOT tgisinternal AND tgname LIKE 'admin_money_setting_revision_no_%') AS trg, -- 3
 (SELECT count(*) FROM pg_proc WHERE proname='admin_money_setting_revision_append_only') AS fn;              -- 1

-- #16 to #21: columns (17 rows expected), BusinessLedgerEntry.amount nullable, 9 CHECKs
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema='public'
   AND (table_name, column_name) IN (
   ('DineInTab','currency'),('DineInTab','subtotalGhs'),('DineInTab','taxTotalGhs'),('DineInTab','tipGhs'),
   ('DineInTab','grandTotalGhs'),('DineInTabItem','unitPriceGhs'),('DineInTabItem','lineTotalGhs'),
   ('BusinessLedgerEntry','currency'),('BusinessInvoice','currency'),('BusinessInvoice','subtotalGhs'),
   ('BusinessInvoice','taxTotalGhs'),('BusinessInvoice','tipGhs'),('BusinessInvoice','billTotalGhs'),
   ('BusinessInvoice','customerPaidGhs'),('BusinessInvoiceLineItem','unitPriceGhs'),
   ('BusinessInvoiceLineItem','lineTotalGhs'),('BusinessInvoiceTaxLine','computedAmountGhs'));
SELECT is_nullable FROM information_schema.columns WHERE table_schema='public'
   AND table_name='BusinessLedgerEntry' AND column_name='amount';                       -- YES
SELECT conrelid::regclass, conname FROM pg_constraint WHERE conname IN
  ('ck_dineintab_currency_allowed','ck_dineintab_currency_shape','ck_dineintabitem_ghs_complete',
   'ck_businessledgerentry_currency_allowed','ck_businessledgerentry_currency_shape',
   'ck_businessledgerentry_amount_present','ck_businessinvoice_currency_allowed',
   'ck_businessinvoice_currency_shape','ck_invoicelineitem_ghs_complete');               -- 9

-- #22
SELECT to_regclass('public."ActionStepUpGrant"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE indexname IN ('ActionStepUpGrant_tokenHash_key',
   'ActionStepUpGrant_userId_idx','ActionStepUpGrant_expiresAt_idx')) AS idx,           -- 3
 (SELECT count(*) FROM pg_trigger WHERE NOT tgisinternal AND tgname='ActionStepUpGrant_no_reuse') AS trg, -- 1
 (SELECT count(*) FROM pg_proc WHERE proname='azm_step_up_grant_guard') AS fn;         -- 1

-- #23
SELECT to_regclass('public."ProviderObservationClaim"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE indexname IN ('ProviderObservationClaim_observationKey_key',
   'ProviderObservationClaim_purpose_idx','ProviderObservationClaim_provider_createdAt_idx')) AS idx; -- 3

-- #24 (compare with the installer's printed depositClaims / witnessClaims / quarantined)
SELECT purpose, count(*) FROM "ProviderObservationClaim" GROUP BY purpose;
SELECT count(*) FROM "ReconciliationException" WHERE "entityType"='DEPOSIT_FIAT' AND status='OPEN';

-- #25
SELECT to_regclass('public."AppUnlockTotpClaim"') IS NOT NULL AS tbl,
 (SELECT count(*) FROM pg_indexes WHERE indexname IN ('AppUnlockTotpClaim_userId_step_key',
   'AppUnlockTotpClaim_userId_createdAt_idx')) AS idx;                                -- 2

-- #26 (expect 2 rows once a gap fix ships; 0 rows means the admin fraud list still fails)
SELECT column_name, data_type, column_default FROM information_schema.columns
 WHERE table_schema='public' AND table_name='FraudAssessment' AND column_name IN ('asset','amountExact');

-- #27 (NULL today; no installer)
SELECT to_regclass('public."FiatLiquidityAuthorityActivation"');
```

The build log should also show:
- the guard's `RELEASE_TARGET_PRODUCTION` line;
- the step-30 summary with `installed=true conflicts=0`;
- the step-32 verdict (`ABSENT`, `NOT_PROVISIONED` or `SOUND`; anything else exits 1).

---

## 4. Going back to 48c17ab

**The general rule.**
- **Old code ignores what it does not know.** 48c17ab's Prisma client never selects a column or table it does not know, so every addition above can stay in place.
- **New CHECKs accept old writes.** Every new CHECK accepts what 48c17ab writes: currency NULL, USDC amount present, no cedi values.
- **The real risk is new-shaped rows.** Rows written by the new code in the new shapes are the risk, so count them before rolling back.
- **No DDL to undo.** No DDL needs undoing for 48c17ab to start.

**A rollback deploy under the proposed Build Command.** It would run 48c17ab's own 18-step chain. That chain has no target guard: it is additive and idempotent, but unguarded. Under the live Build Command it would run the three build installers only.

| # | 48c17ab with it in place | Undo |
|---|---|---|
| 1 | Safe, unless a `BusinessNotification` row has the new type: the old client fails reading such a row. Check `SELECT count(*) FROM "BusinessNotification" WHERE type='DINE_IN_BILL_REQUESTED'`. | PostgreSQL cannot drop an enum value without rebuilding the type. Delete or relabel those notification rows instead. Leave the value. |
| 2, 3, 7, 12, 15, 22, 23, 25 (new tables) | Safe. Old code never reads them. | Leave. Dropping them would destroy saved accounts, payees, witnesses, money-setting history, grants and claims. Money settings saved in the new admin screens simply stop applying under old code. |
| 4, 5, 6 | Safe. Nullable, unread by old code. | Leave. |
| 8, 9 | Safe while both flags are false. If GHS settlement was switched on, customers' cedi balances would be invisible to old code. Check `SELECT count(*) FROM "User" WHERE "nativeGhsBalance" <> 0` (once the column exists). | Leave. Do not roll back after cedi balances exist without an owner decision. |
| 10, 11 | Safe while `nativeGhsWithdrawalEnabled` is false. A cedi payout row (`settlementCurrency='GHS_NATIVE'`, amount 0) would be misread by old code. Check `SELECT count(*) FROM "Withdrawal" WHERE "settlementCurrency" IS NOT NULL`. | Leave. |
| 13 | Safe. NOT NULL with a default, so old inserts work. | Leave. |
| 14 | Safe for old writes. A cedi order written by new code has `amountUsdc` NULL, and the old client fails on that row. Check `SELECT count(*) FROM "BusinessOrder" WHERE "amountUsdc" IS NULL`. | If the count is 0, leave. If not, no automatic undo: putting a USDC figure on a cedi order is a money decision. |
| 16, 17, 19, 20, 21 | Safe to read. Cedi tabs and bills show zero USDC under old code: wrong totals, but no failure. Check `SELECT count(*) FROM "DineInTab" WHERE currency='GHS'` and the same for `"BusinessInvoice"`. | Leave. |
| 18 | A cedi ledger row has `amount` NULL, and the old client fails on that row. Check `SELECT count(*) FROM "BusinessLedgerEntry" WHERE amount IS NULL`. | As #14. |
| 24 | Safe. Old code ignores claims. The open `DEPOSIT_FIAT` cases may show in old reconciliation views. | Leave. Deleting claims would let one provider payment be used twice. |
| 26, 27 | Not installed. | Nothing to undo. |

---

## 5. Environment variables

These are new names read by non-test code since 48c17ab (`git grep process.env`, plus names read through constants). One was removed: `SSO_DEV_FALLBACK`, which was dev-only.

**Web server: set before deploy**

| Variable | Read by | Missing in production |
|---|---|---|
| `QR_CHECKIN_SIGNING_KEY` (≥32 bytes) | `server.js:50-62`, `services/qrCheckInService.js` | **Server refuses to start** (`process.exit(1)`). This is the only new start-up refusal. |
| `OTP_HASH_SECRET` (≥16 chars) | `services/smsService.js:432-445` | Starts, but every SMS code send and check fails with `OTP_HASH_SECRET_MISSING`. |
| `SCHEDULER_SINGLE_INSTANCE` | `src/lib/bullScheduler.js:137-149` | **Behaviour change.** At 48c17ab, no `REDIS_URL` meant local scheduling. Now, with no `REDIS_URL` and this not `true`, **no scheduled jobs run**. Redis configured but unreachable also means no scheduling. |
| `REDIS_ALLOW_PLAINTEXT`, `REDIS_TLS_CA` | `src/lib/redisConnection.js:63-90, 212-227` | A `redis://` URL in production is now refused unless `REDIS_ALLOW_PLAINTEXT=true`. The Socket.IO adapter falls back to memory; the scheduler stops (row above). |
| `REDIS_REQUIRED` | `src/routes/health.js:51` | Optional. `1` makes `/readyz` fail without Redis. |

**Web server: features that refuse per request without their keys (all default off or unused today)**

| Variable(s) | What fails without them |
|---|---|
| `SAVED_SERVICE_ENCRYPTION_KEY`, `SAVED_SERVICE_FINGERPRINT_KEY` (32 bytes each); optional `SAVED_SERVICE_ENCRYPTION_KEYS_JSON`, `SAVED_SERVICE_ENCRYPTION_KEY_VERSION` (default `1`) | Saved bill accounts (`services/bills/savedServiceCrypto.js`) |
| `BANK_BENEFICIARY_HMAC_KEY` (≥16); `BANK_BENEFICIARY_KEY_ID` (default `k1`) | Saved bank payees (`src/services/savedBankBeneficiaryService.js:30-44`) |
| `BANK_PAYOUT_FEE_GHS`, `MOOLRE_BANK_PAYOUT_ENABLED`, `MOOLRE_BANK_ENDPOINT_FAMILY_CONFIRMED`, `MOOLRE_BANK_CHANNEL2_ELIGIBILITY_CONFIRMED` | Bank payouts answer 503 (`controllers/withdrawalController.js:1928-1938`, `services/moolreBankPayoutService.js`) |
| `GHS_RISK_AMOUNT_POLICY` (JSON `largeGhs`, `hugeGhs`, `newAccountMinGhs`) | Cedi payouts are refused by the risk gate (`services/fraudDetectionService.js:186`). Malformed JSON is an error, not a skip. |
| `STEP_UP_ENFORCEMENT` | Gates are no-ops unless `on`. Leave off for this release. |
| `AUTHORITY_ENFORCEMENT_MODE` | Legacy unless `tri_state`. Leave unset: #27 is absent. |
| `AZM_WP_I_WITNESS_REQUIRED` | Default **on**: a treasury opening needs a witness (`src/services/fiatLiquidityService.js:1140`). `0` restores the old, forgeable behaviour. |
| `KYC_GATED_ACTIONS` | Optional; adds to a fixed baseline. |
| `FX_SAVED_RATE_MAX_AGE_MS` | Optional; a bad value falls back to the default. |
| `APP_UNLOCK_PIN_MAX_ATTEMPTS`, `APP_UNLOCK_PIN_WINDOW_MS`, `APP_UNLOCK_TOTP_MAX_ATTEMPTS`, `APP_UNLOCK_TOTP_REPLAY_TTL`, `APP_UNLOCK_TOTP_WINDOW_MS`, `OTP_MAX_ATTEMPTS`, `SMS_SENDER_ID` | Tunables with defaults. |

**Release time only (Render build)**
- `AZM_DEPLOY_AUTH_TOKEN` is required by the guard. Mint it per release; Save only.
- `RENDER`, `RENDER_SERVICE_ID`, `RENDER_GIT_BRANCH`, `RENDER_GIT_COMMIT` and `IS_PULL_REQUEST` are set by Render.
- `AZM_DEPLOY_PRIVATE_KEY_FILE` is read on the operator's machine by `infra/sign-deploy-authorization.js`.
- `AZM_RELEASE_TARGET_POLICY` is for test targets only.
- `WP_I_BACKFILL_STATEMENT_TIMEOUT_MS` defaults to 900000 (step 30).
- `WP_I_PROVISION_WITNESS_ROLES`, `WP_I_RUNTIME_ROLE` and `WP_I_RECONCILER_ROLE` are opt-in for step 12.

**Must stay unset in production**
- `DEMO_RATE_SEED`: it would write a demo FX rate.
- `AZM_TEST_INJECT_FAILURE_AFTER_CLAIMS`: a test fault for step 30.

**Not this release (separate processes or DBA scripts)**
- `WITNESS_DATABASE_URL`, `AZM_RECONCILER_*` and `WITNESS_ACCOUNT_CURRENCY_MAP` are for the reconciler worker, which is not wired into the web server.
- `AUTHORITY_*` and `AZM_WITNESS_*_ROLE` are read by the DBA installers.

---

## 6. Release steps that are not schema changes

1. **Decide how the chain runs.**
   - Today nothing runs it. The runbook's proposal (`DEPLOY_RUNBOOK.md:50-64`) is an operator change in Render: Build Command `npm install && npm run build && npm run release`, and remove the dead Pre-Deploy.
   - Before that, close the gaps in section 1 (an owner decision, then code).
2. **Run the pre-release checks** B1–B3 in section 3.
3. **Rehearse the claim backfill read-only.**
   - Run `node infra/install-provider-observation-claim.js --dry-run`. It writes nothing; it reports candidates, conflicts and quarantines.
   - Decide the doubtful-evidence default (runbook lines 272–277: "Decision required before the backfill runs on production").
   - Book a maintenance window, because step 30 blocks claim writes while it runs.
4. **Set environment variables with Save only.** `QR_CHECKIN_SIGNING_KEY`, `OTP_HASH_SECRET`, and a scheduler decision (a TLS `REDIS_URL`, or `SCHEDULER_SINGLE_INSTANCE=true` on a single instance).
5. **Make the signed release.** Follow runbook steps 1–6 (`DEPLOY_RUNBOOK.md:96-131`):
   1. Pick the full SHA.
   2. Mint the token offline with `node infra/sign-deploy-authorization.js --key … --commit <sha> --ttl-minutes 10`.
   3. Save the token only.
   4. Deploy exactly that commit.
   5. Verify the build log and run the section 3 checks.
   6. Delete the token, Save only.
6. **Grant the chat right, once, right after deploy.**
   - Why: from commit f09ffb88, staff need `customers.messages` to read customer chats.
   - How: `npm run backfill:customer-messages` (dry run), then with `--apply`.
   - Who gets it: active staff in MANAGER, SUPERVISOR, RECEPTIONIST and CONCIERGE roles, plus anyone who has answered a customer chat of their business (`infra/scripts/backfill-customer-messages-right.js:25-26`).
   - It leaves an `AuditLog` marker (`PERMISSION_BACKFILL`), so a second run does nothing.
   - `--apply` is behind the release target guard, so it only runs in the approved Render context with a valid token.
7. **Rotate every webhook signing secret.**
   - Why: `/api/developer` is live on production (mounted at 48c17ab `src/routes/index.js:149`). It let any signed-in user read any business's webhook secrets. It is removed in 2b34df90.
   - How:
     1. Run `node scripts/rotate-webhook-secrets.js` (dry run: lists every webhook, prints no secrets).
     2. Review the URLs, and turn off any that are not the business's own with `--deactivate <ids> --yes`.
     3. Run `--apply --yes`.
   - This script is not behind the guard; it prints the database host first.
   - Each business then has to press "rotate secret" (`POST /api/webhooks/:id/rotate-secret`) to see its new secret. Until it does, its receiver rejects our signatures, so tell businesses before you run it.
8. **Staff rights.**
   - **Admin rights need no data step.** They are role templates in code (`controllers/adminRbacController.js`). Finance Admin gains `money.settings.view`/`write` and `reconciliation.view`; Read-Only Admin gains `money.settings.view`; Compliance Admin gains `reconciliation.view`.
   - **Money-setting writes need a second factor** (22c22cd3), so Finance Admins need 2FA set up before they can change one.
   - **`team_access.manage` is retired.** Stored copies now grant nothing, so no step is needed.
   - **New business-staff keys work alongside the old ones.** Routes accept the old broad key or the new precise one (9615e533), so nobody loses access.
9. **Keep off in this release.** These remain separate, reviewed operations:
   - `STEP_UP_ENFORCEMENT`, `AUTHORITY_ENFORCEMENT_MODE`, and both native-GHS flags in `GlobalSettings`;
   - authority activation (`install-authority-activation-*`, `p5d-authority-activate*`);
   - witness provenance roles;
   - the reconciler worker.
10. **Fix stale documentation.**
    - The runbook (lines 237–249) and `install-wp-i-observation-wallet-overlay.js` still say `FiatProviderEvent.walletAccount` is not in the schema. It has been since 9227f9f8.
    - `render.yaml` says "31 steps"; the chain is 32.

---

## Open questions for the owner

1. **How should the three gap items reach production?**
   - The items: `User.nativeGhsBalance`, `FraudAssessment.asset`/`amountExact`, and the `FiatLiquidityAuthorityActivation` table.
   - Option 1: new installers, as the runbook requires.
   - Option 2: a one-time `prisma db push` at the release commit, which `docs/release-baseline.md` assumes but the runbook forbids.
   - Should the `SavedBankBeneficiary` FK and one-primary index go into the installer too?
2. **Does the production database role have CREATEROLE or CREATEDB (check B2)?** If so, step 32 fails. Should the verifier treat "table missing plus privileged session" as not provisioned?
3. **Which of the older 18 installers have actually reached production?** They have never run through Render. Is `IdempotencyKey` empty?
4. **Does the production `DATABASE_URL` carry any query parameter outside the guard's allow-list?** Neon's default `channel_binding=require` is one; the guard would refuse it.
5. **Who holds the private key for the Ed25519 public key pinned in `infra/lib/releaseTargetGuard.js`?**
6. **Is `REDIS_URL` set on production, and is it `rediss://`?** If not, should scheduling run with `SCHEDULER_SINGLE_INSTANCE=true`?
7. **What should the claim backfill do with doubtful Moolre evidence: skip it or quarantine it?** And when is the maintenance window?
8. **How should the guarded `customers.messages` backfill be run on a free-plan service with no shell?**
9. **Should anything else exposed before the security release be rotated or reset?** These were sent before the fixes: kiosk PIN hashes, 2FA seeds in data exports, vendors' payment details, push tokens. The code has no script for these.
