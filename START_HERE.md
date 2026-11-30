# AZAMAN Engineering Brain — START HERE

**Status:** ACTIVE — PRIMARY CONTINUATION ENTRYPOINT  
**Last verified:** 2026-11-30 UTC  
**Repositories:** `AZM-backend`, `AZM-adminPortal`, `AZM-businessPortal`, `AZM-frontend`, `AZM-Planning`

> Any agent continuing AZAMAN engineering MUST start here, then read `ROADMAP.md`, `CURRENT_STATE.md`, `ACTIVE_LOOP.md` and `EXECUTION_LEDGER.json`. Do not restart from historical session journals.

## Mission

Bring AZAMAN to production-ready correctness by establishing who owns truth, who may mutate it, how state transitions, how concurrency behaves, and how every client converges after failure/realtime loss.

## Current priority

Read `CURRENT_STATE.md` first: what is live, merged, open, switched on, tested together and blocked, as of 30 Nov 2026. The working plan (stages 0 to 5, the backlog and the owner's decisions) is in the shared Docs plan.

Stage 0 (the portals redesigned page by page) and stage 1 (integrated, tested together against a real local backend, reviewed) are done: backend #421, #422, #423 and portals #120 and #104 are open and reviewed (`progress/2026-11-30_stage1-integration.md`). Next is stage 2, a production release the owner authorises and runs: the live backend is still the 15 Oct build.

## Non-negotiable engineering loop

**Research → trace producers/consumers → inspect schema/authorization/state machine → implement one coherent batch → test → exact-head CI → diff audit → merge → verify `main` → update Planning → continue.**

Never declare completion from discussion, code existence, or a non-exact CI result. Never duplicate a completed implementation. Close stale/superseded PRs instead of carrying parallel branches.

## Planning rules

- GitHub `main` plus exact CI is implementation evidence; Planning files describe active navigation and residual risk.
- Reconcile PRs, branches, current heads and implementations before starting a new branch.
- Do not weaken tests or type checking to obtain green CI.
- When CI runs, do independent research instead of waiting idle.
- Every substantial merge updates `CURRENT_STATE.md`, `ACTIVE_LOOP.md` and `EXECUTION_LEDGER.json`.
