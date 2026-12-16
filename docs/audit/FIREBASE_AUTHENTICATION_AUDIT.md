# Firebase authentication audit

Updated: 2026-12-15 (migration pass). Firebase project **`ayra-jwellery` remains on the personal Google account** — not transferred, not recreated.

## Verdict

**Authentication readiness: PARTIAL.**

Session store, CSRF logout, and `__Host-` cookie clearing remain verified on production. Interactive Google/email sign-in and Firebase Console authorized-domain confirmation for topaz / future www still require owner participation (see consolidated request).

## Verified (no secrets / no paid OTP)

| Check | Status |
| --- | --- |
| Public bundle project id `ayra-jwellery` | PASS |
| No private key in bundle | PASS |
| Sign-in UI (email + Google) | PASS |
| Phone OTP | N/A |
| `GET /api/v1/auth/session` | PASS `customer: null` |
| Logout + trusted Origin | PASS clears `__Host-ayra_session` Secure |
| Logout without Origin | PASS 403 CSRF |
| Admin API without session | PASS 401 |
| Admin deep link | PASS → `/admin/login` |

## Owner participation still required

1. Firebase Console → Authentication → Authorized domains: confirm `jwellery-frontend-topaz.vercel.app`; after DNS add `www.ayrishjewels.com` and `ayrishjewels.com`.  
2. Interactive Google sign-in with approved test account → session → refresh → logout.  
3. Interactive email/password with existing test user (prefer no new production customers).  
4. Admin username/password (+ TOTP if enforced) on fixtures only — no catalogue/customer mutations.  
5. Optional: add client Google account as Firebase co-owner (keep same project).

## Domain cutover note

`__Host-` cookies are host-bound. Sessions on topaz do not transfer to www; users re-authenticate after cutover. CORS needs `EXTRA_CORS_ORIGINS` (or dual CLIENT/ADMIN) during the soak window — code support added locally, not deployed yet.
