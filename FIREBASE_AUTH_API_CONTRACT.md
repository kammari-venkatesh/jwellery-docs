# AYRA — Phase 24: Firebase Google Authentication API Contract

## Production release update · 13 December 2026

Production backend `c46fd92e085c3b47cb0c93a76834f0cc87c72898` serves the Phase 24 Google endpoints. The live backend returned `401 GOOGLE_TOKEN_INVALID` for the malformed token, rejected absent and untrusted origins, rejected the administrator session context, and rejected anonymous linking. The owner confirmed existing customer and administrator sign-in. The hosted storefront sign-in and registration routes opened Google Accounts. Production account selection and the signed ID token exchange still require owner acceptance.

All endpoints are served under `/api/v1` (proxied same-origin via `/api/*` on the storefront) with `Cache-Control: no-store`.

## 1. Customer Google Sign-In / Registration

`POST /api/v1/auth/google`

### Security Preconditions
- **Origin check**: `Origin` header must strictly equal `CLIENT_ORIGIN` (`403 CSRF_REJECTED` otherwise).
- **Customer isolation**: Requests carrying a nonempty `X-Ayra-Session` header are rejected with `403 FORBIDDEN`.
- **Rate limit**: Subject to the baseline API rate limiter and `auth` mutation rate limiter (`429 RATE_LIMITED`).
- **Body limit**: Subject to `JSON_BODY_LIMIT` (`100kb` default).

### Request Body
Strict JSON object (unexpected fields rejected with `400 VALIDATION_ERROR`):

```json
{
  "idToken": "<Firebase ID JWT, 1..8192 chars>"
}
```

### Verification & Account Resolution
1. Backend verifies `idToken` via Firebase Admin SDK (`verifyIdToken(idToken, true)` with revocation check).
2. Validates `aud === FIREBASE_PROJECT_ID`, `iss === "https://securetoken.google.com/" + FIREBASE_PROJECT_ID`, non-empty `uid === sub` (max 128 chars), unexpired `exp`, `firebase.sign_in_provider === "google.com"`, `email_verified === true`, and valid normalized email.
3. Confirms `unique_google_customer_uid` index exists on `users`.
4. Resolves customer by `{ googleUid: uid, role: "customer" }`. If absent, creates a `customer`-role user without `passwordHash` (`emailVerifiedAt` set). Concurrent registrations handle `E11000` by re-reading `{ googleUid: uid, role: "customer" }`.
5. An existing record with the same email and no matching customer UID causes `409 GOOGLE_LINK_REQUIRED`. The sign-in endpoint does not modify that record.
6. Revokes any replaceable prior customer cookie session and issues a new 24-hour `AuthSession` (`Max-Age=86400`, `HttpOnly`, `Secure` in production, `SameSite=Lax`, `Path=/`, `__Host-ayra_session` in production / `ayra_session` in dev).

### Responses

- **200 OK**
```json
{
  "success": true,
  "data": {
    "customer": {
      "id": "<publicId>",
      "fullName": "Customer Name",
      "email": "customer@example.com",
      "mobile": null,
      "emailVerified": true,
      "createdAt": "2026-12-12T18:00:00.000Z"
    }
  },
  "requestId": "<uuid>"
}
```

- **Error Responses**
| HTTP Status | `error.code` | Condition |
| --- | --- | --- |
| `400` | `VALIDATION_ERROR` | Missing/empty/oversized `idToken` or extra fields (`role`, `email`, etc.) |
| `403` | `CSRF_REJECTED` | Missing or untrusted `Origin` |
| `403` | `FORBIDDEN` | Nonempty `X-Ayra-Session` header present |
| `401` | `GOOGLE_TOKEN_INVALID` | Invalid signature, expired, revoked, wrong project, non-Google provider, or unverified email |
| `403` | `GOOGLE_ACCOUNT_DISABLED` | Firebase user disabled or MongoDB user `status !== "active"` |
| `409` | `GOOGLE_LINK_REQUIRED` | Existing email/password customer must sign in and link explicitly |
| `409` | `GOOGLE_LINK_CONFLICT` | Email mismatch on an existing Google-linked record |
| `429` | `RATE_LIMITED` | Authentication rate limit exceeded |
| `503` | `GOOGLE_UNAVAILABLE` | Missing or invalid Firebase config, missing or incompatible Google UID index, or Firebase verification outage |
| `503` | `SERVICE_UNAVAILABLE` | Authentication storage unavailable |

---

## 2. Explicit Google Account Linking

`POST /api/v1/auth/google/link`

### Security Preconditions
- Trusted `CLIENT_ORIGIN`, no nonempty `X-Ayra-Session` header, rate-limited, requires active authenticated customer session cookie (`401 UNAUTHENTICATED` otherwise).

### Request Body
Strict JSON object:

```json
{
  "idToken": "<Firebase ID JWT, 1..8192 chars>",
  "password": "<Current AYRA account password>"
}
```

### Behavior
1. Verifies the signed-in customer has an active `passwordHash` and matches `password` (`401 INVALID_CREDENTIALS` otherwise).
2. Verifies `idToken` via Firebase Admin SDK and checks `unique_google_customer_uid` index.
3. Requires `user.emailVerifiedAt` and exact `user.email === identity.email` (`409 GOOGLE_LINK_CONFLICT` otherwise).
4. Idempotent if `user.googleUid === identity.uid`; rejects `409 GOOGLE_LINK_CONFLICT` if a different `googleUid` is already linked or this Google UID belongs to another account.
5. Atomically sets `googleUid` without modifying `publicId`, addresses, wishlist, bag, or order history.

### Responses
- **200 OK**: `{ "success": true, "data": { "linked": true }, "requestId": "<uuid>" }`
- **Errors**: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `401 INVALID_CREDENTIALS`, `401 GOOGLE_TOKEN_INVALID`, `403 CSRF_REJECTED`, `403 FORBIDDEN`, `403 GOOGLE_ACCOUNT_DISABLED`, `409 GOOGLE_LINK_CONFLICT`, `429 RATE_LIMITED`, `503 GOOGLE_UNAVAILABLE`.

---

## 3. Session Restoration, Logout & Password Recovery Impact

- `GET /api/v1/auth/session`, `GET /api/v1/me`, `PATCH /api/v1/me`, `POST /api/v1/auth/logout`: Unchanged contracts; Google-authenticated customers share the exact `AuthSession` lifecycle (`24h` TTL, `HttpOnly`, `SameSite=Lax`).
- `POST /api/v1/auth/password-reset` & `POST /api/v1/auth/password-reset/confirm`: Accounts without `passwordHash` (Google-only accounts) are excluded from recovery token generation and password reset, while still returning neutral `202 { accepted: true }` on request. Confirmation returns `400 TOKEN_INVALID` even if a legacy challenge matches a record without a password hash.

The Firebase ID token is used for the exchange in memory. AYRA stores a digest of its own independent session secret. The HTTP response and logs omit the Firebase token.
