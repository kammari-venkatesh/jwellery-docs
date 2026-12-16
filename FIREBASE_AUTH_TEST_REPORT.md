# AYRA Phase 24 Firebase Google Authentication Test Report

## Production release update · 13 December 2026

Current release verification includes 201 backend unit tests, 461 frontend unit tests, nine mocked browser regressions across desktop, tablet and mobile, and six disposable MongoDB tests. Lint, formatting, Vercel dependency tracing and the unified build with actual Vercel Production Firebase variables passed. The trace introduced zero new warnings.

Production migration plan, apply, verify and repeat apply passed for `ayra_production`. The production backend returned HTTP 200 for liveness, readiness, write readiness and the public catalogue. The corrected runtime returned `401 GOOGLE_TOKEN_INVALID` and passed the CSRF, CORS and role isolation probes. The owner confirmed existing administrator sign-in and customer sign-in with refresh restoration. The live storefront and registration buttons each opened `accounts.google.com`. Both entry layouts fit at the mobile viewport and neither opener reported console errors during the popup checks. All ten hosted header checks passed across storefront, administrator, API and asset responses. Owner Google OAuth, post-login storage inspection and hosted account-linking acceptance remain pending.

## Automated results on the stabilized branches

| Check | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| Backend unit and HTTP regression | 201 | 0 | 0 |
| Backend MongoDB integration, 10 files | 95 | 0 | 0 |
| Frontend shared unit | 15 | 0 | 0 |
| Frontend storefront unit | 400 | 0 | 0 |
| Frontend administrator unit | 46 | 0 | 0 |
| Playwright with zero retries | 151 | 0 | 14 |
| Phase 24 Playwright cases included in the row above | 9 | 0 | 0 |

Playwright ran `phase24Google`, `phase19a`, `hero`, `opening`, `admin` and `a11y`. Mobile and tablet each passed 49 cases and skipped six. Desktop passed 53 and skipped two. The 14 skips were viewport-specific. Zero tests were retried or classified as flaky.

Backend and frontend Prettier and ESLint passed. Backend ESLint reported two pre-existing console warnings in `scripts/update-product-media.mjs`. The storefront and standalone administrator production builds passed, with the existing storefront chunk-size advisory. The Firebase package runs in an on-demand chunk (92.21 kB raw and 27.79 kB gzip). The backend Vercel handler passed syntax checking, and the Vercel dependency trace contained both lazy Firebase Admin imports. The repository has no separate backend build script. Both npm audits reported zero vulnerabilities.

## Isolated database and migration

Reused the cached MongoDB 8.2.6 binary and Phase 23B single-node replica-set approach. The run used a fresh loopback port and disposable databases. All 89 baseline tests and six Google database tests passed with no skips. Google tests used an injected Firebase verifier and real MongoDB persistence, unique constraints, password verification and session handling.

The CLI reported `pending` for plan and rejected verify on the missing index. Apply and verify reported `present`. Repeat apply and repeat plan also reported `present`. A mismatched database argument was refused. The record snapshot and all unrelated index definitions matched. Exactly one unique partial UID index was added.

## Live Firebase and browser verification

The local backend initialized with the repaired dotenv value. Firebase Admin authenticated to the project with a read-only nonexistent-user lookup and rejected a malformed token through the real verifier. The real Firebase client opened a popup and reached Google Accounts from both the local sign-in and registration routes. It also did so from the production build served locally with Vercel-compiled headers.

No Google account was selected, consented, or exchanged for an AYRA session in these live checks. The nine Phase 24 Playwright cases use a mocked provider and API. The owner can complete the remaining browser acceptance at [local sign-in](http://localhost:5925/account/sign-in). Instructions and the production migration commands are in the deployment guide.

Public Vercel responses were checked for the current production baseline. The candidate headers passed local route compilation and browser checks. Actual hosted candidate responses require the approved release.

## Hero and opening integrity

SHA-256 matched on 37 tracked paths against the freshly fetched frontend baseline, including the video cuts, posters, all hero slides, the opening image sequence and their runtime components and configuration.

| Asset | SHA-256 |
| --- | --- |
| Desktop video | `a6ae6b3eb6820c14fc75fb393b65fe0f7c35d21836e37b76b7cb3b597ddf1997` |
| Mobile video | `3b50860efa26d744e9e5039867010f68b95bfe916bbcf2ee48747b4fe75f1184` |
| Desktop poster | `5eaef6af586bae407fec44b78ff5c624b3ebfc9a4636392b47a31712ba9b43b4` |
| Mobile poster | `6d046c55ffcababf2a84e2f10ae3e9204a50b9534ab1b180a2afb793a1d6e0d8` |
| Hero configuration | `0432c05827c0e04084a56bea8382bde292af9ca898b8da524fa0baf12527f4db` |
| Opening configuration | `1a8a9db08c2fe7826dd06e1e7a6547723a23d6c1bd63315986a244357de67167` |

Captured UI screenshots in the Phase 24 evidence folder use the mocked flow. The live popup checks captured outcomes without account data.
