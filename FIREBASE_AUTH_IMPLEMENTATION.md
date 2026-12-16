# AYRA — Phase 24: Firebase Google Authentication Implementation

## Production release update · 13 December 2026

Backend `c46fd92e085c3b47cb0c93a76834f0cc87c72898` and frontend `6e4d4340f5043ec730f5e448b5afae0c77c1591f` contain the fetched production baselines. The migration ran against explicit `ayra_production` and only created the required Google UID index. Both production releases used the exact verified source. Vercel assigned the existing public aliases to the ready backend and frontend deployments. A Vercel-only production Node.js compatibility setting enabled the Firebase Admin Auth dependency to load without an application code change.

## 1. Overview

Phase 24 adds customer-only Google sign-in and registration to AYRA using Firebase Authentication exclusively as the Google identity provider. MongoDB remains the authoritative customer database, and the existing AYRA 24-hour HttpOnly session cookie (`__Host-ayra_session` in production, `ayra_session` in development) and guest bag/wishlist merge pipelines are reused without introducing a second persistent session mechanism, Firestore, Firebase Storage, or Firebase Hosting.

Administrator authentication (`/admin/*`, `X-Ayra-Session: admin`, `__Host-ayra_admin_session`) and existing email/password customer authentication are completely preserved and isolated.

## 2. Branch reconciliation

Both local `feat/phase-24-firebase-google-auth` branches contain the freshly fetched production baselines as ancestors. Each repository has one Google implementation. The older `feature/ayra-phase24-google-*` branches were reviewed for implementation, configuration, dependencies, and coverage. Their Phase 24 package manifests and lockfiles match the canonical checkpoints. The canonical backend retains the expanded Firebase verifier and HTTP coverage. The canonical frontend retains its inline Google mark, account form feedback, return paths and project-root environment support.

| Repository | Current `origin/main` | Audited Phase 24 checkpoint | Stabilized local head |
| --- | --- | --- | --- |
| Backend | `2b41af138a7f067cc30b33f73cfe30df59b354cc` | `d1c1e2dcd5dbcbca430e5ab8afeaa99c4f010ad0` | `c46fd92e085c3b47cb0c93a76834f0cc87c72898` |
| Frontend | `e791152f36b8adbc4510dff1e01b436ae078da0e` | `99c41289d3456fe5a093d32ec66b433f66f40dfe` | `6e4d4340f5043ec730f5e448b5afae0c77c1591f` |

The review preserved the Phase 23B catalogue and media changes, administrator sign-in and passphrase handling, and the hero and opening sequence. The branches are local.

## 3. Dependencies Added

- **Backend (`backend/package.json`)**: `firebase-admin` (`^14.6.0`) — imported lazily via `firebase-admin/app` and `firebase-admin/auth` only (no Firestore/Storage imports).
- **Frontend (`frontend/client/package.json`)**: `@firebase/app` (`^0.16.8`) and `@firebase/auth` (`^1.13.12`) — avoiding Firebase database/storage packages in the dependency tree and dynamically imported only on user interaction.

## 4. Backend Architecture

### Modified & Added Files (`backend/`)
- `src/services/auth/firebaseGoogle.js` — Serverless-safe singleton initialization of named Firebase app `ayra-customer-google`, environment credential validation (`firebaseCredentials`, `isFirebaseConfigured`), support for both actual multiline and escaped LF and CRLF, actual multiline and quoted PEM private keys, `verifyIdToken(idToken, true)` with revocation check, strict claim verification (`aud`, `iss`, `uid === sub`, `exp`, `firebase.sign_in_provider === 'google.com'`, `email_verified === true`, normalized email), and sanitized error mapping.
- `src/models/User.js` — Added optional `googleUid` (`select: false`, `minlength: 1`, `maxlength: 128`, redacted in `toJSON`/`toObject`), and made `passwordHash` required only when `this.role !== 'customer' || !this.googleUid`.
- `src/services/auth/googleIdentityIndex.js` — Defines `unique_google_customer_uid` (`{ googleUid: 1 }`, `unique: true`, `partialFilterExpression: { googleUid: { $type: 'string' } }`) and `requireGoogleIndex()` fail-closed check (returns 503 if index is absent without breaking email/password or admin auth).
- `scripts/prepare-google-identity.mjs` — Supports `--plan`, `--apply`, and `--verify` against an explicitly selected database. It rejects unknown actions and conflicting index definitions and gives unexpected failures a fixed message.
- `src/utils/logger.js` redacts Firebase ID tokens in structured payloads. Request logging omits bodies and headers.
- `src/services/auth/googleIdentity.js` — Implements `signIn(idToken, previousSecret)` (concurrency-safe registration via `E11000` fallback lookup, no silent email linking -> `409 GOOGLE_LINK_REQUIRED`, disabled user check, 24h session issuance) and `link(auth, { idToken, password })` (explicit password-authenticated linking preserving `publicId`).
- `src/services/auth/challenges.js` — Excludes passwordless Google-only accounts (`recovery: { passwordHash: mongoose.trusted({ $type: 'string' }) }`) from password-reset token issuance and reset.
- `src/services/auth/authService.js` — Wires `google: createGoogleIdentity(...)` with injectable `googleVerifier` for deterministic testing.
- `src/validation/auth.js` — Added `googleSignInInput` and `googleLinkInput` strict Zod schemas.
- `src/routes/v1/auth.routes.js` — Added `POST /api/v1/auth/google` and `POST /api/v1/auth/google/link` guarded by `requireTrustedOrigin([config.auth.customerOrigin])`, `customerOnly` (`X-Ayra-Session` rejected with 403), `throttle`, `validateRequest`, and `requireWriteStorage`.
- `src/config/env.js` — Exposes `config.auth.customerOrigin` (`CLIENT_ORIGIN`).
- `.env.example`, `vercel.json` (`installCommand: "npm ci --omit=optional"`).
- Tests: `src/tests/firebaseGoogle.test.js`, `src/tests/googleAuth.test.js`, `src/tests/live/googleAuthentication.live.test.js`.

## 5. Frontend Architecture

### Modified & Added Files (`frontend/`)
- `client/src/services/account/googleConfig.js` — Reads `VITE_FIREBASE_*` exclusively from `import.meta.env` and validates completeness (`googleEnabled`).
- `client/src/services/account/googleFirebase.js` — Dynamically loaded on click only; initializes Firebase Auth once with `inMemoryPersistence`, uses `GoogleAuthProvider` (`prompt: 'select_account'`) with `signInWithPopup(..., browserPopupRedirectResolver)`, exchanges ID token with backend, and clears Firebase in-memory state via `signOut` (with `deleteApp` fallback) in `finally`.
- `client/src/services/account/authService.js` — Added `signInGoogle` and `linkGoogle`.
- `client/src/services/account/returnPath.js` — Blocks `/admin`, `/api`, and decoded path bypasses (e.g., `/%61dmin`) in `safeReturnPath`.
- `client/src/state/AuthContext.jsx` — Adds `changingSession` lock (`AUTH_BUSY`), shared `completeSignIn` helper enforcing `customer` role and stale-version guard, exposes `signInGoogle`, and increments `signInSerial` to trigger `BagContext` / `WishlistContext` retry-safe guest merges.
- `client/src/components/account/GoogleAuthentication.jsx` & `googleAuthentication.module.css` — Renders `GoogleSignIn` (official 4-color Google SVG mark, `Continue with Google`, Champagne & Ivory surface/border styling, `3.5rem` height, loading/disabled states, `or` divider, sanitized `FormMessage` errors) and `GoogleLink` on profile.
- `client/src/pages/account/AuthPages.jsx` & `AccountSections.jsx` — Integrates `GoogleSignIn` on `/account/sign-in` and `/account/register` (preserving `returnTo`), and `GoogleLink` on `/account/profile`.
- `client/vite.config.js` — Falls back to `../.env` when `client/.env` does not exist in non-test modes so workspace-root `.env` works seamlessly.
- `vercel.json` & `client/vercel.json` — Scoped CSP & COOP (`same-origin-allow-popups` + minimal Firebase/Google origins on storefront routes; strict `same-origin` and self-only script and connect policies for admin, API and asset paths, including mixed-case prefixes).
- `client/.env.example`, `client/src/tests/finalDeploymentConfig.test.js`, `client/src/tests/phase24Google.test.jsx`, `tests/e2e/phase24Google.spec.js`.

## 6. Bundle Size Impact

The checkpoint comparison below used `337b961` and `99c4128`. The stabilization build confirmed the on-demand Firebase chunk remains 92.21 kB raw and 27.79 kB gzip.

| Chunk | `main` (Raw / Gzip) | Phase 24 (Raw / Gzip) | Delta (Raw / Gzip) |
| --- | --- | --- | --- |
| Initial `index-*.js` | `539.57 kB` / `167.43 kB` | `540.81 kB` / `167.86 kB` | `+1.24 kB` / `+0.43 kB` |
| Initial `index-*.css` | `147.41 kB` / `23.30 kB` | `147.41 kB` / `23.30 kB` | `0.00 kB` / `0.00 kB` |
| Lazy `account-*.js` | `31.91 kB` / `9.55 kB` | `37.94 kB` / `11.70 kB` | `+6.03 kB` / `+2.15 kB` |
| Lazy `account-*.css` | `6.43 kB` / `1.60 kB` | `7.63 kB` / `1.83 kB` | `+1.20 kB` / `+0.23 kB` |
| On-demand `googleFirebase-*.js` | — | `92.21 kB` / `27.79 kB` | Loaded only on button click |

`dist/index.html` references only `assets/index-WblsCyJf.js` and `assets/index-CfVvuwGv.css`.
