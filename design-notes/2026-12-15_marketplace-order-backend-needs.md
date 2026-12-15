# Marketplace order: what the backend needs

Date: 15 Dec 2026. Written with the portholes build (AZM-frontend, branch `feat/marketplace-portholes`).

## What the app does today

The user can hold and drag the five marketplace portholes (Eat, Shop, Stay, Ride, Fuel) into their own order. The order is stored on that phone only (SharedPreferences key `azaman_marketplace_porthole_order`, a list of the five lower-case names). It does not follow the account to a new phone.

## Why it is not on the server yet

`PUT /api/users/preferences` (`AZM-backend/controllers/userPreferencesController.js`, `updateAll`) writes the request's `preferences` object straight into `User.settingsPreferences`, replacing the whole blob. The app already puts `currencyDisplay` in that blob. Adding a `marketplaceOrder` key from the app would erase the other keys on every save, and the currency push would erase the order. Nothing was changed on the server.

## What is needed

1. A merge write for the preferences blob: either `PATCH /api/users/preferences` that merges the keys it is given into `settingsPreferences`, or `updateAll` changed to merge. Unknown keys must be kept.
2. Validation for one new key, `marketplaceOrder`: an array of exactly the five strings `eat`, `shop`, `stay`, `ride`, `fuel`, each once. Anything else is a 400.
3. `GET /api/users/preferences` already returns the blob, so it needs no change.
4. A test for the merge (the currency key survives a `marketplaceOrder` write, and the other way round).

## App follow-up once it exists

Read the server order after sign-in, keep the local copy as the fallback, and write on "Done". The local key stays the authority while offline. Until the server answers, the app shows no "saved to your account" claim.
