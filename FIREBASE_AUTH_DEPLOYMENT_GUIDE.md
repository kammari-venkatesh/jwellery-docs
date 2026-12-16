# AYRA Phase 24 Firebase Google Authentication Deployment Guide

## Production release update · 13 December 2026

The owner replaced the Firebase Admin key in Vercel Production, the private local backend env matched the replacement JSON, and an authenticated Firebase Admin read-only probe verified the credential. The owner confirmed deletion of the exposed key.

For a future local update, restrict the downloaded JSON and ignored backend `.env` to owner access. Read the JSON directly from disk. Map `project_id`, `client_email` and `private_key` to `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` and `FIREBASE_PRIVATE_KEY`. Leave other local assignments intact. Keep the PEM in a quoted multiline dotenv assignment or encode line breaks as literal `\n`. Confirm `git check-ignore .env` and verify using a read-only Firebase Admin request. Keep the JSON outside the repositories.

Vercel does not export the Production MongoDB secret. The verified migration ran inside isolated Vercel Production builds that ended before serving traffic. It independently confirmed `ayra_production`, added only `unique_google_customer_uid`, and verified a second apply left every user index unchanged.

Backend Production uses the exact verified Git commit and a Production-only environment setting `NODE_OPTIONS=--experimental-require-module`. Vercel otherwise disables the module-loading compatibility required by Firebase Admin Auth's locked dependencies. The live alias passed all smoke checks after redeploy. [Vercel Node.js runtime configuration](https://vercel.com/docs/functions/runtimes/node-js/advanced-node-configuration)

Backend rollback is commit `2b41af138a7f067cc30b33f73cfe30df59b354cc`, deployment `dpl_GRzCV6hunQ3F4aVgL8gpEwGGopLW`. Frontend rollback is commit `e791152f36b8adbc4510dff1e01b436ae078da0e`, deployment `dpl_FEUwZtWbiBXG4jQizmYNbzvKMfyc`. The ready production deployments are [backend](https://vercel.com/venkateshs-projects-89f30aab/jwellery-backend/EU7UKx676W3BDyUCTqonWgs3pLj9) and [frontend](https://vercel.com/venkateshs-projects-89f30aab/jwellery-frontend/HAX4o2f6JNbCAWTiXgGy5No4YakC). The owner acceptance URL is [AYRA customer sign-in](https://jwellery-frontend-azure.vercel.app/account/sign-in). Open the Google popup, choose the owner-approved test account, and verify that AYRA opens the account and restores the session after refresh.

## Configuration

On the backend Vercel project, set `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` and `FIREBASE_PRIVATE_KEY` through the project environment. In local `backend/.env`, enclose an actual multiline PEM in double quotes so Node reads the whole assignment. A single line with escaped `\n` also works. Keep the Firebase service account configuration on the backend.

On the frontend Vercel project, set `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID` and `VITE_FIREBASE_APP_ID`. The candidate CSP permits the configured helper at `ayra-jwellery.firebaseapp.com`. Set the backend `CLIENT_ORIGIN` and `ADMIN_ORIGIN` to the existing approved deployment origins.

Check the Google provider and support email in Firebase Authentication, and confirm the consent screen's publishing status or test-user access. The read-only Firebase project configuration check confirmed `localhost` and `jwellery-frontend-azure.vercel.app` are authorized. Any separately approved preview hostname needs its own Firebase authorization. [Firebase authorized domains](https://firebase.google.com/docs/auth/faq-and-troubleshooting)

## Production index migration

Run these commands from the reviewed backend checkout after the owner approves the production migration. The shell must have the approved production `MONGODB_URI`, `CLIENT_ORIGIN`, and `ADMIN_ORIGIN` exported through the existing secret and configuration workflow. Run each command in order and stop if it exits nonzero.

```bash
NODE_ENV=production MONGODB_DB_NAME=ayra_production node scripts/prepare-google-identity.mjs --plan ayra_production
NODE_ENV=production MONGODB_DB_NAME=ayra_production node scripts/prepare-google-identity.mjs --apply ayra_production
NODE_ENV=production MONGODB_DB_NAME=ayra_production node scripts/prepare-google-identity.mjs --verify ayra_production
```

Plan reports `pending users.googleUid` or `present users.googleUid`. Apply and verify report `present users.googleUid`. The only index created is `unique_google_customer_uid` on `users.googleUid`, unique for documents with string UIDs. A conflicting index or duplicate UIDs requires review. The script ran against an isolated MongoDB 8.2.6 database and left customer documents and pre-existing indexes identical.

## Owner acceptance on localhost

1. Open [local sign-in](http://localhost:5925/account/sign-in) or [local registration](http://localhost:5925/account/register). Both use the real Firebase configuration and a disposable loopback MongoDB replica set.
2. Click **Continue with Google**. Choose a dedicated test Google account already provisioned in the configured Firebase project and complete sign-in or consent. Its first AYRA sign-in creates the customer in the isolated MongoDB database.
3. Confirm that AYRA opens the customer account. Refresh to verify the session persists, then sign out and confirm a protected account page returns to sign-in.
4. Click **Continue with Google** again and choose the same test account. Confirm AYRA restores the same profile. If you seeded a separate matching verified email/password fixture for linking, confirm Google sign-in first asks you to sign in with email. Sign in with the fixture password and use **Link Google** on [Profile](http://localhost:5925/account/profile). Confirm that Google then opens the same existing profile.
5. Keep test evidence to visible status and route outcomes. Browser network payloads and session cookie values contain credentials.

The real Google Accounts popup opened on both local routes. Account selection, consent and the signed Firebase ID token exchange are owner-interactive. If the local test session has stopped, restart it with a fresh loopback replica set, the backend Google and existing authentication indexes, `CLIENT_ORIGIN=http://localhost:5925`, and the frontend `API_PROXY_TARGET` pointing to the local backend. Use the same Firebase settings and a dedicated test identity.

## Deployment order after approval

1. Review the two local Phase 24 commits and complete the local owner OAuth acceptance.
2. Confirm the Vercel configuration and run the approved production migration. Verify the index before enabling the storefront Google flow.
3. Release the backend. Smoke test `GET /api/v1/ready`, existing email/password customer sign-in and administrator sign-in.
4. Release the frontend with the approved Firebase client settings. On the actual hosted responses, check `/`, `/account/sign-in`, `/account/register` and `/account/profile` for the Firebase CSP and `same-origin-allow-popups`. Check `/admin`, `/admin/login`, mixed-case admin paths and a representative API and asset response for the strict policy. Confirm each response has the expected CSP and COOP. [Vercel routing configuration](https://vercel.com/docs/project-configuration/vercel-json)
5. Repeat the owner Google sign-in on the authorized hosted URL. Verify customer session restore and logout, the bag and wishlist merge where applicable, and that the customer session never opens the administrator console.

Phase 24 stabilization used live public HEAD requests to establish the hosted baseline. The candidate headers were verified with Vercel's route compiler and the locally served production build. Hosted candidate verification belongs to the approved release.
