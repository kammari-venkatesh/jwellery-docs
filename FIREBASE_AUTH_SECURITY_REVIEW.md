# AYRA Phase 24 Firebase Google Authentication Security Review

## Production release update · 13 December 2026

The owner confirmed that the exposed Firebase service account key was deleted. The Vercel Production key matched the replacement tested through a read-only Firebase Admin Auth API request. The production MongoDB secret stayed on Vercel for the migration.

Production checks confirmed invalid Firebase token rejection, CSRF and untrusted-origin rejection, customer-only Google access, anonymous link rejection and protection of the administrator catalogue. The owner confirmed administrator sign-in and customer email/password sign-in and session restoration. The initial backend deployment failed closed when Vercel refused Firebase Admin's CommonJS-to-ESM dependency. The production-only Node.js compatibility setting corrected that failure without application code changes. The deployed storefront returns the Firebase-specific CSP and `same-origin-allow-popups`; administrator, mixed-case administrator, proxied API and asset responses keep strict CSP and `same-origin` COOP. Neither popup probe selected an account or received a customer token. The client uses Firebase in-memory persistence; a completed Google sign-in is still needed for a post-login production storage check.

| Control | Verification |
| --- | --- |
| Firebase token verification | The Admin SDK verifies the signature and revocation via `verifyIdToken(idToken, true)`. AYRA requires the configured audience and issuer, an unexpired token with matching `uid` and `sub`, the Google provider and a verified email. Tests inject SDK error responses for disabled, revoked, expired and wrong-project identities. A real SDK probe rejected a malformed token with the sanitized application error. |
| Explicit account linking | An existing email collision returns `409 GOOGLE_LINK_REQUIRED`. Linking requires an authenticated active customer, the current AYRA password, and the verified matching email. The MongoDB test covers wrong password, wrong email, idempotent linking and preservation of the original public ID. |
| Credential enrollment | Recovery requires an existing string password hash. A Google-only account receives the neutral reset-request response. The live database test also inserted a matching legacy recovery challenge and confirmed that reset confirmation still fails and leaves the password hash absent. |
| Customer and administrator isolation | An existing administrator email cannot be claimed through Google. The Google endpoints reject the administrator context, a valid administrator session cannot link through the customer route, and Google issues customer cookies only. The administrator runtime files match the fetched production baseline. |
| Session exchange | MongoDB tests cover a 24-hour secure HTTP-only customer cookie, session restoration, revocation when a Google sign-in replaces a session, and logout revocation. An AYRA-side disabled account is rejected. |
| Token handling | Firebase Auth uses in-memory persistence and signs out after the attempt. The client exchanges the token over the same-origin API. The API excludes the token from response data and request logging, redacts `idToken` fields in structured logging, and stores only the digest of the separate AYRA session secret. The local PEM is ignored by Git. |
| Outage and concurrency | Google fails closed when the required unique partial UID index is missing or Firebase verification is unavailable. Existing email/password sign-in still works. Concurrent registration results in one customer, and the real index rejects a duplicate UID even with a different email. |
| Redirect and request boundaries | Google routes use the customer origin check, rate limits and strict body validation. The storefront return-path helper blocks external URLs, auth loops and disallowed internal destinations, including encoded admin and API paths. |

Firebase Admin also authenticated to the real Firebase Authentication service for a read-only nonexistent-user lookup. The real popup reached Google Accounts. Owner selection and consent are still required to verify exchange of a successful Google-issued token. Backend integration and browser behavior tests use mocked Firebase results. [Firebase session and revocation documentation](https://firebase.google.com/docs/auth/admin/manage-sessions)

## CSP and COOP

The root and client Vercel configs compile to the same rules. Storefront documents permit `https://apis.google.com` in `script-src`, the Identity Toolkit and Secure Token endpoints in `connect-src`, and the configured Firebase helper in `frame-src`. Storefront documents use `same-origin-allow-popups` because client-side navigation to sign-in retains the CSP and COOP of the initial document.

Administrator, API and asset prefixes use the original strict CSP and `same-origin` COOP, including mixed-case matches. Tests checked equivalent compiled rules on `/`, `/shop`, account entry and profile, admin root and login, a mixed-case admin URL, an API route, and an asset path. The production build opened real Google popups with these candidate rules applied locally. Public HEAD requests to the actual Vercel deployment returned the baseline strict policy. The approved release must verify the candidate headers at the edge. [Vercel routing configuration](https://vercel.com/docs/project-configuration/vercel-json)

## Dependencies

Both default npm security audits reported zero vulnerabilities. The backend audit counted 386 dependencies and the frontend audit counted 277. The two Phase 24 branch variants have the same authentication dependency changes. The backend lazily imports Firebase Admin's app and auth entry points. The frontend loads the provider in an on-demand chunk.
