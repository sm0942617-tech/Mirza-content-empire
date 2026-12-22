# MIRZA Open Banking — UK rollout plan

**Status:** Product scope and UX planning. No live bank connection is implemented.

## Institution coverage priority

The order below is the product rollout priority requested for MIRZA. It is a planning order, not a claim that a provider has confirmed API coverage or that every institution is available through one integration.

| Wave | Institutions |
|---|---|
| 1 — first wave | Barclays, Monzo, Revolut |
| 2 — next wave | HSBC, Lloyds, Halifax |
| 3 — expansion | Starling, NatWest, Santander |
| Ongoing | Other UK banks supported by the selected provider |

## Integration principles

1. Use an FCA-authorised / appropriately regulated Open Banking provider and verify its current permissions, coverage, commercial terms and production requirements before selection.
2. Use the provider's supported account-information consent and bank-authorised redirect/app hand-off. MIRZA must never collect bank login credentials, PINs, one-time passcodes or security answers.
3. Keep provider secrets and access/refresh tokens on a secured backend. Never embed client secrets in the iOS bundle or commit secrets to source control.
4. Request the minimum account and transaction scopes needed. Show the user which accounts are connected and the consent expiry / renewal state.
5. Provide clear disconnect, consent revocation, data deletion and privacy-retention controls.
6. Treat provider errors, expired consent, partial account coverage and delayed transaction feeds as normal states; never silently fabricate balances or transactions.
7. Do not make investment, credit or personalised financial-product recommendations. Savings insights should be transparent budgeting information with clear assumptions.

## Proposed delivery sequence

- **Phase A — provider due diligence:** compare authorised providers for UK bank coverage across all priority waves, account/transaction endpoints, sandbox quality, pricing, consent lifecycle, data residency, support and production onboarding.
- **Phase B — backend foundation:** authentication, encrypted token vault, provider adapter, audit events, consent lifecycle, deletion and monitoring.
- **Phase C — first-wave pilot:** connect and test Barclays, Monzo and Revolut in provider sandbox / approved production environment; validate account lists, balances, transactions, pagination, refresh and disconnect.
- **Phase D — remaining coverage:** add wave 2, wave 3 and supported additional UK institutions based on verified provider availability.
- **Phase E — release readiness:** threat modelling, penetration testing, privacy review, accessibility, operational monitoring and App Store review.

## Minimum acceptance criteria

- No banking credentials or one-time codes enter MIRZA.
- No provider secret or token is stored in the mobile app or repository.
- Bank connection status is explicit: not connected, awaiting bank approval, connected, consent expired, error, disconnected.
- Account and transaction data are labelled with source and last-updated time.
- Disconnect/revoke stops future access and follows the documented deletion/retention policy.
- Institution coverage is verified against the chosen provider before being advertised as supported.

## Current implementation

The Finance screen now displays the requested bank rollout priority. Every institution is labelled **PLANNED**. There is no provider selected, backend, consent flow or live bank data yet.
