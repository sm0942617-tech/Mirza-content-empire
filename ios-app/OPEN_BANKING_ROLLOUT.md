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

## Initial provider shortlist (research notes)

Two providers merit a formal technical/commercial evaluation; neither is selected yet.

- **Yapily / Yapily Connect:** its documentation describes UK and European institution coverage, account/transaction data access, and both hosted and direct API integration paths. Yapily Connect states that its FCA-regulated subsidiary can provide AIS/PIS permissions for customers who qualify to use that model. Its public materials name several of MIRZA's target banks, but public marketing coverage is not proof that every requested retail product, account type or endpoint is supported. Confirm each institution and data capability in the provider's live coverage catalogue and contract. [Yapily getting started](https://docs.yapily.com/getting-started/overview) · [Yapily Connect](https://www.yapily.com/product/yapilyconnect)

- **TrueLayer:** its Data API v3 documentation describes UK account connections, account and transaction scopes, and a bank-authorised consent journey. Its supported-provider catalogue is available through its Console and can be filtered by country and product; therefore, exact bank-by-bank coverage must be checked in an account-specific catalogue rather than assumed from a general marketing statement. TrueLayer also documents mobile SDKs / app-to-app authorisation considerations. [Data API v3 connection guide](https://docs.truelayer.com/docs/enable-your-users-to-connect-their-bank-account) · [Supported providers](https://docs.truelayer.com/docs/supported-providers-table)

**Provisional direction:** start technical due diligence with Yapily Connect and TrueLayer in parallel. Score them against the nine named banks, retail-account AIS coverage, transaction history depth, consent renewal/revocation, native iOS redirect/app hand-off, sandbox reliability, pricing, data processing terms and production onboarding. Choose only after a written coverage matrix confirms the first-wave banks (Barclays, Monzo, Revolut) and the remaining requested banks. Do not hard-code provider bank lists in production; consume the provider's current institution catalogue where supported.
