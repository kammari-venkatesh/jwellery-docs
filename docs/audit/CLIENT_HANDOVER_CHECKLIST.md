# Client handover checklist

## Current public identity

Brand migration 2026-12-15. The ownership notes below stay as the infrastructure audit.

| Item | Value |
| --- | --- |
| Brand | Ayrish Jewels |
| Wordmark | AYRISH JEWELS |
| Admin title | Ayrish Jewels Admin |
| Canonical website | https://ayrishjewels.com |
| Live Vercel alias (rollback) | https://jwellery-frontend-topaz.vercel.app |
| API | https://jwellery-backend-theta.vercel.app |

Do not rename `ayra_production`, Firebase project `ayra-jwellery`, session cookie names, `X-Ayra-Session`, environment variable names, API routes, repository names, Vercel project names, or Cloudinary identifiers.

Updated: 2026-12-15 (infrastructure migration pass). Firebase remains on the personal Google account by design.

## Handover verdict

**Client handover readiness: NOT COMPLETE** — pending Atlas migration to a verified client cluster, media URL rewrite apply, TRUST_PROXY deploy, and interactive auth sign-off. The custom domain is connected.

## Production URLs

| Role | URL |
| --- | --- |
| Storefront | https://ayrishjewels.com |
| Admin | https://ayrishjewels.com/admin |
| API | https://jwellery-backend-theta.vercel.app |
| Custom domain | Apex serves HTTPS. `www` returns 308 to `https://ayrishjewels.com`. HTTP upgrades to HTTPS. Rollback alias remains `https://jwellery-frontend-topaz.vercel.app` |
| GitHub FE | https://github.com/ayrishfashionjewellery-lang/jwellery-frontend |
| GitHub BE | https://github.com/ayrishfashionjewellery-lang/jwellery-backend |

## Ownership matrix

| Service | Status | Notes |
| --- | --- | --- |
| GitHub | CLIENT | Local remotes: `origin` = historical `kammari-venkatesh`; **`client`** remote added → `ayrishfashionjewellery-lang` |
| Vercel FE/BE | CLIENT `ayrishfashionjewellery-lang` | topaz / theta |
| MongoDB `mqh7sqq` / `ayra_production` | **DEVELOPER** | User `VENKATESH`, role `atlasAdmin` — authoritative live data today |
| MongoDB `towmdck` | Intended client; **unverified** | Do not cut over until independent connect + counts pass |
| Firebase `ayra-jwellery` | DEVELOPER (retained) | Add client as co-owner later; do not recreate |
| Cloudinary `l3pmzxtd` | UNVERIFIED (hero only) | Catalogue media does not require Cloudinary for migration |
| Domain `ayrishjewels.com` | Client on Vercel | Apex serves the site. `www` 308s to the apex. Google Workspace mail records were left in place |
| Catalogue media files | Dual-hosted | Identical assets on azure **and** topaz; DB URLs still azure |

## Environment variable inventory (names only)

### Backend production

`NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `PORT`, `CLIENT_ORIGIN`, `ADMIN_ORIGIN`, `LOG_LEVEL`, `CATALOGUE_MEDIA_ORIGINS`, `AUTH_ADMIN_TOTP_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, misplaced `VITE_FIREBASE_*`

**Production (2026-12-15):** `CLIENT_ORIGIN` and `ADMIN_ORIGIN` are `https://ayrishjewels.com`. `EXTRA_CORS_ORIGINS` is `https://www.ayrishjewels.com,https://jwellery-frontend-topaz.vercel.app`.

**Prepared but not deployed:** `TRUST_PROXY`

### Frontend production

`VITE_API_BASE_URL`, `VITE_SITE_ORIGIN`, `VITE_ALLOW_INDEXING`, `VITE_FIREBASE_*` (six standard web config keys)

Production `VITE_SITE_ORIGIN` is `https://ayrishjewels.com` and `VITE_ALLOW_INDEXING` is `true`. These apply on the next production deployment.

## DNS cutover (Squarespace) — exact Vercel values

| Record | Name | Value |
| --- | --- | --- |
| A | `@` | `216.198.79.1` and `64.29.17.1` |
| CNAME | `www` | `a44a1e0fa633d66b.vercel-dns-017.com.` |
| MX | `@` | **Keep** `1 smtp.google.com.` |
| TXT SPF | `@` | **Keep** `v=spf1 include:_spf.google.com ~all` |
| TXT DKIM | `google._domainkey` | **Keep** existing key |
| DMARC | `_dmarc` | Not present today |

Canonical host is the apex. Production origins point at `https://ayrishjewels.com`. `www` and the topaz alias stay in `EXTRA_CORS_ORIGINS`. Firebase authorized domains for `ayrishjewels.com` still have to be added in the Firebase console. Google Workspace MX, SPF, and DKIM records were not changed.

## Database backup / recovery

1. Atlas snapshot of source `ayra_production` on mqh7sqq before any restore.  
2. `mongodump`/`mongorestore` or Atlas restore into verified towmdck.  
3. Compare collection counts (see `INFRASTRUCTURE_MIGRATION_PLAN.md`).  
4. Cutover Vercel URI only after staging ready checks.  
5. Rollback = previous Vercel env version → mqh7sqq.

## Media

- 43 assets; already on topaz `/media/catalogue/*`.  
- Dry-run rewrite script ready; APPLY needs approval.  
- Hero video unchanged (Cloudinary).

## Firebase dependency

Personal project `ayra-jwellery` powers Google + email auth. Operational SPOF until client is co-owner. Phone OTP N/A.

## Deployment / rollback

- Push to `client` remote / GitHub `ayrishfashionjewellery-lang` → Vercel Git integration.  
- Rollback: prior Vercel deployment + prior env versions.  
- Keep azure / murex / mqh7sqq until soak ends.

## Operational responsibilities

| Party | Owns |
| --- | --- |
| Client | Vercel, GitHub, domain DNS, commercial stock/payments, support |
| Developer (until exit) | Atlas mqh7sqq access, Firebase continuity, azure media host, migration pairing |

## Recurring costs (not invoiced this pass)

Vercel team plan, Atlas tier for owning org, Firebase Auth on personal billing, Cloudinary for hero cloud, domain registrar.

## Remaining commercial restrictions

All variants sale-disabled; zero available stock; payments fail-closed. **Not** commercial-launch ready.

## Checklist

- [x] Ownership of mqh7sqq proven developer (`atlasAdmin` / `VENKATESH`)  
- [x] Media present on topaz; rewrite dry-run  
- [x] Exact Vercel DNS targets documented  
- [x] TRUST_PROXY / Forwarded-header code fix + unit tests  
- [x] `client` git remotes added  
- [ ] Verified towmdck credentials + migration apply  
- [ ] Squarespace www CNAME cutover  
- [ ] Deploy TRUST_PROXY=1 + EXTRA_CORS_ORIGINS + rate-limiter patch  
- [ ] APPLY media URL rewrite + origins update  
- [ ] Firebase domains + interactive auth/admin sign-off  
- [ ] Atlas IP tighten after stable alternative known  
