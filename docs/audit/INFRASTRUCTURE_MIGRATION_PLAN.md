# Infrastructure migration plan

Prepared: 2026-12-15. No production cutover has been executed. Items marked **APPROVAL REQUIRED** need one consolidated owner approval before apply.

## Phase 1 — MongoDB ownership (verified)

| Cluster | Evidence | Ownership |
| --- | --- | --- |
| `cluster0.mqh7sqq.mongodb.net` / `ayra_production` | Authenticated user `VENKATESH` with role `atlasAdmin` on `admin` | **DEVELOPER-OWNED** (not client) |
| `cluster0.towmdck.mongodb.net` | Prior production URI failed Atlas auth `8000`; no verified working credential in this workspace | **Intended client cluster — unverified** |

Authoritative live source today: **mqh7sqq / ayra_production** (24 products, 154 variants, 154 inventories, 16 collections). Do not point Vercel at towmdck until an independent connect + count verification succeeds.

### Source inventory (read-only)

| Collection | Documents | Indexes |
| --- | --- | --- |
| products | 24 | 7 |
| productvariants | 154 | 7 |
| inventories | 154 | 2 |
| categories | 21 | 5 |
| collections | 4 | 4 |
| users | 2 | 9 |
| authsessions | 0 | 4 |
| catalogue_write_control | 1 | 1 |
| customercommerces | 1 | 2 |
| commercereceipts | 1 | 3 |
| commerceorders | 0 | 9 |
| checkoutquotes | 0 | 3 |
| paymentevents | 0 | 2 |
| promotions | 0 | 5 |
| stockadjustments | 0 | 3 |
| adminbusinessevents | 0 | 4 |

Commercial state: all 154 variants `saleEnabled=false`; all 154 inventories `availableStock=0`. Preserve that.

### Migration procedure (pending approval + verified towmdck access)

1. Client Atlas: create DB user with least privilege on `ayra_production`; confirm network path from Vercel (temporary `0.0.0.0/0` already used historically — tighten after cutover).
2. Independent connect test from a laptop/CI using the **new** URI only (do not change Vercel yet).
3. Atlas snapshot / export of source `ayra_production`.
4. Restore into towmdck `ayra_production` (or `mongodump`/`mongorestore`).
5. Compare collection counts, index names, and sample product slugs / image URL checksums.
6. Staging backend env with towmdck URI; `/api/v1/ready` + catalogue smoke.
7. **Cutover:** set Vercel `MONGODB_URI` + `MONGODB_DB_NAME=ayra_production`, redeploy, verify ready/writes/products/session.
8. **Rollback:** restore previous Vercel env version pointing at mqh7sqq; redeploy. Keep mqh7sqq online until soak complete.

**Blocker:** working towmdck credentials / Atlas project access for the client org.

## Phase 2 — Custom domain DNS (Squarespace)

Vercel project `jwellery-frontend` domain history:

Measured earlier on 2026-12-15, before the canonical flip:

- `ayrishjewels.com` → **308** redirect to `www.ayrishjewels.com`
- `www.ayrishjewels.com` primary
- Both marked verified in Vercel API; DNS still external (Squarespace NS)

Completed later the same day: apex now serves the site (HTTP 308 to HTTPS, then 200). `www` returns 308 to `https://ayrishjewels.com`. Production `VITE_SITE_ORIGIN`, `CLIENT_ORIGIN`, and `ADMIN_ORIGIN` are the apex. `EXTRA_CORS_ORIGINS` includes `www` and the topaz rollback alias.

### Exact records from Vercel domain config API

| Host | Type | Value (from Vercel `recommended*`) |
| --- | --- | --- |
| Apex `@` / `ayrishjewels.com` | A | **`216.198.79.1`** and **`64.29.17.1`** (rank 1). Fallback rank 2: `76.76.21.21` |
| `www` | CNAME | **`a44a1e0fa633d66b.vercel-dns-017.com.`** (rank 1). Fallback: `cname.vercel-dns.com.` |

Current public DNS:

- Apex A already `216.198.79.1` (good).
- `www` still Squarespace (`ext-sq.squarespace.com` / Squarespace A set) — **must change**.
- MX `1 smtp.google.com.` — **preserve**.
- TXT SPF `v=spf1 include:_spf.google.com ~all` — **preserve**.
- DKIM `google._domainkey` present — **preserve**.
- DMARC `_dmarc` — **not published** (nothing to preserve; optional add later).

### After DNS

1. Confirm Vercel shows valid configuration for the apex and that `www` redirects to it.
2. Production `VITE_SITE_ORIGIN` is `https://ayrishjewels.com`.
3. Production `CLIENT_ORIGIN` and `ADMIN_ORIGIN` are `https://ayrishjewels.com`. `EXTRA_CORS_ORIGINS` includes `https://www.ayrishjewels.com` and `https://jwellery-frontend-topaz.vercel.app`.
4. Firebase authorized domains: add `ayrishjewels.com` (owner console). Add `www.ayrishjewels.com` only if that host serves the app instead of redirecting.
5. Smoke: homepage, `/api/v1/health`, CORS, and cookies on the apex.

## Phase 3 — Media migration

- **43** unique catalogue media URLs; **all** on `jwellery-frontend-azure.vercel.app`.
- Identical files already in `frontend/client/public/media/catalogue/` and already HTTP 200 on **topaz** with matching sizes.
- Hero video remains Cloudinary `l3pmzxtd` — **do not change**.
- Production Cloudinary upload secrets are **not** configured on the client backend; Cloudinary is not required for this catalogue media move.

Safe sequence:

1. Add `https://jwellery-frontend-topaz.vercel.app` to `CATALOGUE_MEDIA_ORIGINS` (keep azure).
2. Dry-run `backend/scripts/rewriteCatalogueMediaOrigin.mjs`, then APPLY after approval.
3. Verify every PDP image.
4. Optionally add `https://www.ayrishjewels.com` after domain cutover and rewrite again.
5. Only then remove azure from `CATALOGUE_MEDIA_ORIGINS`. Keep azure deployment online.

## Phase 4 — TRUST_PROXY / ERR_ERL_FORWARDED_HEADER

Root cause: express-rate-limit validates the standardized `Forwarded` header. When it is present and Express still treats `req.ip` as the socket address, it raises `ERR_ERL_FORWARDED_HEADER`. Numeric `TRUST_PROXY=0` does not equal boolean `false`, so the XFF-specific validator may stay quiet while IP keying remains wrong behind Vercel.

Local fix prepared:

- Disable only the `forwardedHeader` validator (Express does not parse `Forwarded`).
- Keep default IP / trust-proxy validations.
- Document `TRUST_PROXY=1` for Vercel (one hop). Never use boolean `true`.

Unit tests added for trusted XFF keying and Forwarded coexistence.

**APPROVAL REQUIRED:** set backend Production `TRUST_PROXY=1` and redeploy (with the rate-limiter code deploy).

Atlas `0.0.0.0/0`: leave until a verified alternative exists; Vercel Hobby has no stable egress IPs without paid options.

## Phase 5 — Auth / admin

See consolidated owner request in the final response. Automated session/CSRF/401 checks already pass; interactive IdP and admin login need approved test accounts.

## Phase 6 — Remotes / docs

Local remotes still `kammari-venkatesh`. Client GitHub repos exist under `ayrishfashionjewellery-lang`. Safe prep:

```bash
git remote add client https://github.com/ayrishfashionjewellery-lang/jwellery-backend.git
# frontend likewise
```

Do not delete historical remotes/deployments.

Misplaced backend env names `VITE_FIREBASE_*`: unused by the API runtime; remove only after confirming no tooling reads them.

## Commercial restrictions (unchanged)

No live payments, no fabricated stock, no purchase enablement in this migration.
