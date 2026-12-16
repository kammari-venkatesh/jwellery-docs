# Production deployment audit

Audit date: 2026-12-15. Migration pass updates ownership evidence, DNS targets, media plan, and TRUST_PROXY fix (local, not deployed). Firebase was not transferred. No production data mutations. See also `INFRASTRUCTURE_MIGRATION_PLAN.md`.

## Executive readiness verdicts

| Area | Verdict | Summary |
| --- | --- | --- |
| 1. Infrastructure readiness | **CONDITIONAL PASS** | Client Vercel/GitHub live; DB up on mqh7sqq. **mqh7sqq proven developer-owned** (`VENKATESH`/`atlasAdmin`). towmdck unverified. |
| 2. Storefront readiness | **PASS (browse)** | Catalogue + media browse OK; purchase blocked. |
| 3. Admin readiness | **PARTIAL** | Fail-closed verified; interactive admin auth pending owner credentials. |
| 4. Authentication readiness | **PARTIAL** | Session/CSRF/`__Host-` verified; interactive IdP pending. |
| 5. Security readiness | **CONDITIONAL PASS** | Rate-limiter Forwarded-header fix prepared; needs `TRUST_PROXY=1` deploy. Atlas `0.0.0.0/0` remains until alternative exists. |
| 6. Commercial launch readiness | **NOT READY** | saleEnabled false / stock 0 / payments off. |
| 7. Client handover readiness | **NOT COMPLETE** | Atlas migration, www DNS, media URL apply, Firebase co-owner, auth sign-off outstanding. |

## Confirmed production endpoints

| Layer | URL |
| --- | --- |
| Frontend | `https://jwellery-frontend-topaz.vercel.app` |
| Backend | `https://jwellery-backend-theta.vercel.app` |
| Client GitHub | `ayrishfashionjewellery-lang` (`jwellery-frontend`, `jwellery-backend`) |
| Database | `ayra_production` on `cluster0.mqh7sqq.mongodb.net` |
| Runtime | `NODE_ENV=production` (set on client Vercel after recovery) |
| Firebase | Project `ayra-jwellery` (personal account, intentionally retained) |

Historical hosts left online (not deleted):

- `https://jwellery-frontend-azure.vercel.app` (still serves catalogue media WebP assets)
- `https://jwellery-backend-murex.vercel.app` (health/ready returned 403 from this audit network; project not disabled)

## Connectivity restored (reference)

Production `MONGODB_URI` previously pointed at failing `cluster0.towmdck.mongodb.net` (Atlas auth code `8000`). Corrected to the working `mqh7sqq` / `ayra_production` URI with `MONGODB_DB_NAME=ayra_production` and `NODE_ENV=production`, redeploy `dpl_BWmccqWoivcgwfX2UQcTYrAX7QT6`. Code commit `c09f0e3` (Atlas SRV `authSource=admin` when absent) remains on client `main`.

Post-fix live results (re-verified this audit):

| Check | Result |
| --- | --- |
| `/api/v1/health` | 200 healthy |
| `/api/v1/ready` | 200 database up |
| `/api/v1/ready/writes` | 200 authentication, catalogue, commerceStorage up |
| Products / categories / collections / search | 200 via frontend proxy |
| `/api/v1/auth/session` | 200 `{ customer: null }` |
| Logout `POST` with trusted `Origin` | 200; clears `__Host-ayra_session` (`HttpOnly; Secure; SameSite=Lax`) |
| Logout without Origin | 403 `CSRF_REJECTED` |
| Admin APIs without session | 401 `UNAUTHENTICATED` |
| CORS | Topaz origin allowed with credentials; evil origin rejected |

## Phase 1 — Infrastructure ownership

| Asset | Ownership status | Evidence / note |
| --- | --- | --- |
| GitHub frontend | **CLIENT** | `ayrishfashionjewellery-lang/jwellery-frontend` (public). Local `origin` still names `kammari-venkatesh` (redirects). |
| GitHub backend | **CLIENT** | `ayrishfashionjewellery-lang/jwellery-backend`. Same local remote pattern. |
| Vercel frontend | **CLIENT** | Team `ayrishfashionjewellery-lang`, project `jwellery-frontend` → topaz. |
| Vercel backend | **CLIENT** | Team `ayrishfashionjewellery-lang`, project `jwellery-backend` → theta. |
| MongoDB Atlas working cluster `mqh7sqq` | **LIKELY DEVELOPER** (High) | Working production data and URI came from developer credential path. Intended client cluster `towmdck` failed auth. Org/project owner not console-confirmed as client. |
| Database `ayra_production` | Live on working cluster | 24 active products returned by API. |
| Cloudinary `l3pmzxtd` | **UNVERIFIED** | Hero video hosted there. No secret in frontend bundle. Account owner not opened. |
| Custom domain `ayrishjewels.com` | **CLIENT-CREATED, DNS INCOMPLETE** | Attached under client Vercel team; NS still Squarespace (`nsa*.squarespacedns.com`); A records point at Squarespace IPs, not Vercel. |
| Firebase `ayra-jwellery` | **DEVELOPER** (intentional) | Do not transfer/recreate. |
| Catalogue media files | **Historical azure host** | Product image URLs use `jwellery-frontend-azure.vercel.app/media/catalogue/*.webp` (HTTP 200). |

### Remaining personal / historical dependencies

1. Working Atlas cluster `cluster0.mqh7sqq.mongodb.net` (and its DB users) until client-owned cluster credentials are proven.
2. Firebase project + Admin SDK service account on personal Google account.
3. Cloudinary cloud `l3pmzxtd` ownership unverified (may be personal).
4. `CATALOGUE_MEDIA_ORIGINS` / product media URLs still depend on `jwellery-frontend-azure.vercel.app`.
5. Local git remotes still `kammari-venkatesh` (operational hygiene, not runtime).
6. Operator docs still cite azure/murex URLs (not what live proxy uses).
7. Backend Vercel still contains misplaced `VITE_FIREBASE_*` names (frontend build vars on API project) — Low clutter, not a browser secret leak by itself.

## Phase 2 — Storefront audit (live)

| Workflow | Status | Notes |
| --- | --- | --- |
| Homepage shell / brand / nav | PASS | Title and chrome load |
| Hero video | PASS | Cloudinary `l3pmzxtd` Blue Book clip in bundle; prior audit observed readyState |
| Mega menus / footer | PASS | Collections, categories, client care, house links present |
| `/shop/rings` listing | PASS | 6 pieces, filters, sort, “Unavailable” badges |
| Product detail `/products/demo-ring-01` | PASS | Gallery, options disabled, CTA “Currently unavailable”, illustrative copy |
| Search / collections shells | PASS | HTTP 200 SPA |
| Bag empty state | PASS | Empty bag UI |
| Wishlist route | PASS | Shell 200 |
| Sign-in UI | PASS | Email/password + Continue with Google (not phone OTP) |
| Account routes | PARTIAL | Shells exist; authenticated account flows need owner sign-in |
| Loading / empty / error | PASS | Loading pieces → catalogue; 404 page for bad routes; unavailable CTA |
| Animations / design system | PASS | Preserved; no redesign performed |
| Responsive | PARTIAL | Live browser checks at default viewport; Playwright lists 390/768/1440 projects but full e2e not run against production |

## Phase 3 — Firebase authentication

See `FIREBASE_AUTHENTICATION_AUDIT.md`. Summary: session store up; cookie security verified on logout; interactive IdP flows and authorized-domain console check require participation.

## Phase 4 — Admin panel

| Check | Status |
| --- | --- |
| `/admin/login` | PASS — username/password UI |
| Deep link `/admin/products` without session | PASS — verifies then redirects to `/admin/login` |
| Unauthenticated admin APIs | PASS — 401 |
| Authenticated dashboard / CRUD / media / inventory / customers / orders / settings / roles | BLOCKED — no approved admin credential; mutations forbidden on production data |

## Phase 5 — Historical media / origins

- Live product images: `https://jwellery-frontend-azure.vercel.app/media/catalogue/...` (fetch 200 `image/webp`).
- Backend env name `CATALOGUE_MEDIA_ORIGINS` is set on client Vercel (value not printed). Local `.env` historically listed the azure origin.
- Frontend proxy already targets theta (commit `569452f` on frontend tree).
- CORS / `CLIENT_ORIGIN` / `ADMIN_ORIGIN` target topaz only (verified).
- Safe migration plan (do not apply until approved):
  1. Copy all referenced `/media/catalogue/*` assets to client-owned storage (Cloudinary or topaz static `/media`).
  2. Update product image URLs in a staging DB or via admin media workflow on fixtures only.
  3. Add the new origin to `CATALOGUE_MEDIA_ORIGINS` **before** removing azure.
  4. Verify every PDP/list image 200 on the new host.
  5. Only then remove azure from `CATALOGUE_MEDIA_ORIGINS` (keep azure deployment online until that verification).

## Phase 6 — Why products show Unavailable

Not a connectivity bug. Commercial preview mode:

- API returns `availability: "out-of-stock"` for listing and detail variants.
- Product copy explicitly: “Illustrative preview piece — shown for browse preview only; not available for purchase.”
- Footer: “Preview storefront — illustrative catalogue.”
- Catalogue rules force `saleEnabled=false` for demonstration products; inventory previously observed at `availableStock=0` across demo variants.
- UI maps that state to “Unavailable” / disabled Add to Bag — intended commercial restriction preserved.

Technical readiness ≠ commercial launch readiness.

## Phase 7 — Security and performance

| Topic | Finding | Severity |
| --- | --- | --- |
| Production env validation | `NODE_ENV=production` set; ready/writes up | — |
| Secure session cookies | `__Host-ayra_session` cleared with Secure/HttpOnly/SameSite=Lax | — |
| CORS | Restrictive allowlist | — |
| CSRF | State-changing logout requires trusted Origin | — |
| Admin authz | Unauthenticated → 401 | — |
| Rate limit / forwarded headers | `TRUST_PROXY` **not** set on Vercel (defaults `0`). `express-rate-limit` can raise `ERR_ERL_FORWARDED_HEADER` when `X-Forwarded-For` is present behind Vercel. APIs currently answer; risk remains under load / validation strictness. Fix requires approved env change `TRUST_PROXY=1` (or documented hop count). | Medium |
| Secret exposure | No private keys / Mongo URI in public JS bundle | — |
| Mongo network | Historical allowance `0.0.0.0/0` is broad; tighten after stable egress pattern known | High |
| Atlas ownership | Working cluster may remain developer-owned | High |
| npm audit | 0 vulnerabilities (frontend + backend production deps) | — |
| API latency | Proxied products ~1.1–3.8 s (coldish/warm samples, `bom1`); ready ~0.7 s | Low |
| Media | Azure WebP ~88–101 KiB, 200 | — |
| Cold starts | Serverless variability expected on Hobby | Low |

## Phase 8 — Tests

See `PRODUCTION_TEST_RESULTS.md` for exact counts.

## Environment variable names (no values)

**Backend production (client Vercel):**  
`NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `PORT`, `CLIENT_ORIGIN`, `ADMIN_ORIGIN`, `LOG_LEVEL`, `CATALOGUE_MEDIA_ORIGINS`, `AUTH_ADMIN_TOTP_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, plus misplaced `VITE_FIREBASE_*` copies.

**Not observed on backend production env list:** `TRUST_PROXY`, `RATE_LIMIT_*`, Cloudinary server secrets (uploads may remain disabled).

**Frontend production:**  
`VITE_API_BASE_URL`, `VITE_SITE_ORIGIN`, `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`.

## Findings register

| ID | Severity | Finding |
| --- | --- | --- |
| F-01 | High | Working MongoDB Atlas cluster ownership not proven as client; `towmdck` intended cluster still unusable |
| F-02 | High | Atlas network access historically opened to `0.0.0.0/0` |
| F-03 | High | Custom domain `ayrishjewels.com` attached but DNS still on Squarespace |
| F-04 | Medium | Catalogue media depends on historical azure frontend deployment |
| F-05 | Medium | `TRUST_PROXY` unset on Vercel → `ERR_ERL_FORWARDED_HEADER` risk |
| F-06 | Medium | Firebase remains on personal Google account (accepted; operational SPOF) |
| F-07 | Medium | Interactive customer/admin auth E2E not completed |
| F-08 | Medium | Admin authenticated workflows not live-verified |
| F-09 | Low | Local git remotes still `kammari-venkatesh` |
| F-10 | Low | Operator docs still reference azure/murex |
| F-11 | Low | Cloudinary account ownership unverified |
| F-12 | Low | Backend project carries unused `VITE_FIREBASE_*` env names |
| F-13 | Info | All catalogue SKUs Unavailable by commercial design — not a defect |

## Backup and rollback

- Do not delete azure/murex projects until media migration verified.
- Backend rollback: redeploy previous Vercel deployment; keep prior `MONGODB_URI` secrets in Vercel history.
- Frontend rollback: previous Vercel deployment on topaz.
- Database: use Atlas continuous backup / snapshots on the owning org (confirm on client org after ownership transfer).
- DNS: leave Squarespace until Vercel DNS cutover rehearsed.

## Monthly service costs (verified where possible)

| Service | Observed | Cost note |
| --- | --- | --- |
| Vercel Hobby (client team) | Active | Hobby plan limits; exact invoice not opened |
| MongoDB Atlas | `mqh7sqq` live | Tier/invoice not opened this pass |
| Firebase | `ayra-jwellery` | Auth usage on personal billing; no OTP SMS product |
| Cloudinary | Public delivery `l3pmzxtd` | Plan/invoice not opened |
| Domain | `ayrishjewels.com` third-party registrar | Renewal cost not verified |

## Approval gates (not performed)

- Ownership transfers (Atlas, Cloudinary, Firebase co-owner).
- Env changes (`TRUST_PROXY`, media origins swap, Atlas IP tighten).
- Production data mutations / stock enablement / payments.
- DNS cutover for `ayrishjewels.com`.
- Deletion of historical deployments.
