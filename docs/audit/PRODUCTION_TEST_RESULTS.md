# Production test results

Audit date: 2026-12-15 (infrastructure migration pass). No production writes, payments, inventory changes, or deployments in this pass unless separately approved.

## Automated unit counts

| Suite | Passed | Failed | Skipped |
| --- | --- | --- | --- |
| Backend unit (includes TRUST_PROXY / EXTRA_CORS_ORIGINS / Forwarded-header cases) | **222** | **0** | **0** |
| Frontend shared | **15** | **0** | **0** (prior audit; not re-run this pass) |
| Frontend client | **402** | **0** | **0** (prior audit) |
| Frontend admin | **81** | **0** | **0** (prior audit) |

Backend delta this pass: +3 tests (trusted XFF rate-limit keying, Forwarded coexistence, EXTRA_CORS_ORIGINS merge).

## Playwright (local isolated servers — not production)

Command: `npx playwright test --project=desktop-1440` against Playwright-started local Vite + backend (`playwright.config.js` webServer). Mutation suites under `client/e2e-live` were **not** pointed at production.

| Result | Count | Notes |
| --- | --- | --- |
| Project | Passed | Failed | Skipped |
| --- | --- | --- | --- |
| desktop-1440 (initial) | 184 | 1 | 45 |
| desktop-1440 (fixed `phase12` account test alone) | 1 | 0 | 0 |
| tablet-768 + mobile-390 | **270** | **0** | **190** |

Initial desktop failure: `phase12.spec.js` expected obsolete heading `Your Account.`; UI now shows customer name via `AccountWelcome`. Spec updated; re-run **passed**.

**Combined local Playwright (after fix):** treat desktop as 185 effective passes for that project; tablet+mobile **270 passed / 0 failed / 190 skipped**.

**Skipped reasons (categories):**

- `*.capture.spec.js` / recording specs: intentionally skipped unless screenshot capture mode is enabled.
- Viewport-specific tests skipped when not matching the active project.
- Live Mongo / `e2e-live` not executed against production (would mutate or need disposable DB).

## Production smoke (live hosts, read-only)

| Probe | Result |
| --- | --- |
| `/api/v1/health` via topaz | 200 |
| `/api/v1/ready` | 200 database up |
| `/api/v1/products?pageSize=1` | 200 |
| `/api/v1/auth/session` | 200 `customer: null` |
| Admin dashboard unauthenticated | 401 |
| Topaz `/media/catalogue/product-aurelia-ring.webp` | 200 (media already present on client frontend) |

## Distinguishing coverage

| Layer | Proves | Does not prove |
| --- | --- | --- |
| Unit 222 backend | Rate-limit / CORS cutover config logic | Deployed Vercel env values |
| Playwright local | Storefront UI contracts on local servers | Production Firebase IdP or admin passphrase |
| Production smoke | Live connectivity + media host readiness | Successful interactive authentication |

## Media rewrite dry-run

`rewriteCatalogueMediaOrigin.mjs` dry-run against `ayra_production`: **24** products matched azure origin; APPLY not executed.
