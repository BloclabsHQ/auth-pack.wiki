# Authentication Flows

This page documents every authentication flow in BlockAuth with sequence diagrams, what data moves where, and where the trust boundaries sit.

All flows end the same way: **a JWT access + refresh token pair is issued.** The rest of your application authenticates requests using the `JWTAuthentication` backend regardless of how the user originally logged in.

---

## Table of Contents

- [Flow 1: Email/Password Signup](#flow-1-emailpassword-signup)
- [Flow 2: Email/Password Login](#flow-2-emailpassword-login)
- [Flow 3: Passwordless Login (OTP)](#flow-3-passwordless-login-otp)
- [Flow 4: Web3 Wallet Login (MetaMask)](#flow-4-web3-wallet-login-metamask)
- [Flow 5: Passkey / WebAuthn Login](#flow-5-passkey--webauthn-login)
- [Flow 6: Social OAuth Login](#flow-6-social-oauth-login)
- [Flow 7: KDF Wallet Derivation](#flow-7-kdf-wallet-derivation)
- [Flow 8: Step-Up Authentication (RFC 9470)](#flow-8-step-up-authentication-rfc-9470)
- [Flow 9: Token Refresh](#flow-9-token-refresh)
- [Flow 10: Password Reset](#flow-10-password-reset)
- [How Flows Converge](#how-flows-converge)

---

## Flow 1: Email/Password Signup

**Endpoints**: `POST /auth/signup/` → `POST /auth/signup/confirm/`
**Feature flag**: `SIGNUP`

```
User                         BlockAuth                         Database
 |                              |                                 |
 |  POST /auth/signup/          |                                 |
 |  {email, password}           |                                 |
 |----------------------------->|                                 |
 |                              |  1. Validate password strength  |
 |                              |  2. Check email not taken       |
 |                              |  3. Hash password (Django)      |
 |                              |  4. Create user (inactive)  --->|
 |                              |  5. Fire PRE_SIGNUP_TRIGGER     |
 |                              |  6. Generate OTP                |
 |                              |     (secrets.choice, 6 digits)  |
 |                              |  7. Store OTP in DB ----------->|
 |                              |  8. Notify (email/SMS)          |
 |<--- "OTP sent" -------------|                                 |
 |                              |                                 |
 |  (User receives OTP          |                                 |
 |   via email or SMS)          |                                 |
 |                              |                                 |
 |  POST /auth/signup/confirm/  |                                 |
 |  {email, otp}                |                                 |
 |----------------------------->|                                 |
 |                              |  1. Look up OTP in DB           |
 |                              |  2. Verify OTP matches          |
 |                              |  3. Check OTP not expired       |
 |                              |  4. Mark OTP used ------------->|
 |                              |  5. Activate user ------------->|
 |                              |  6. Fire POST_SIGNUP_TRIGGER    |
 |                              |  7. Generate JWT tokens         |
 |<--- {access, refresh} ------|                                 |
```

**What the triggers receive**:
- `PRE_SIGNUP_TRIGGER`: Called before user creation. Use for custom validation, fraud checks.
- `POST_SIGNUP_TRIGGER`: Called after confirmation. Use for welcome emails, profile creation, analytics.

**OTP security**:
- Generated using `secrets.choice()` (cryptographically secure)
- Old OTPs for the same identifier are invalidated before generating a new one
- OTPs have configurable expiry (`OTP_VALIDITY`, default 1 minute)
- Rate limited via `RequestThrottle`

---

## Flow 2: Email/Password Login

**Endpoint**: `POST /auth/login/basic/`
**Feature flag**: `BASIC_LOGIN`

```
User                         BlockAuth                         Database
 |                              |                                 |
 |  POST /auth/login/basic/     |                                 |
 |  {email, password}           |                                 |
 |----------------------------->|                                 |
 |                              |  1. Look up user by email ----->|
 |                              |  2. Verify password (Django)    |
 |                              |  3. Check user is active        |
 |                              |  4. Check user is verified      |
 |                              |  5. Update last_login --------->|
 |                              |  6. Fire POST_LOGIN_TRIGGER     |
 |                              |  7. Generate JWT tokens         |
 |<--- {access, refresh} ------|                                 |
```

**Rate limiting**: `EnhancedThrottle` tracks failures. After `max_failures` (default 5), a cooldown period is enforced (default 15 minutes).

---

## Flow 3: Passwordless Login (OTP)

**Endpoints**: `POST /auth/login/passwordless/` → `POST /auth/login/passwordless/confirm/`
**Feature flag**: `PASSWORDLESS_LOGIN`

```
User                         BlockAuth                         Database
 |                              |                                 |
 |  POST /login/passwordless/   |                                 |
 |  {email}                     |                                 |
 |----------------------------->|                                 |
 |                              |  1. Check user exists           |
 |                              |  2. Invalidate old OTPs ------->|
 |                              |  3. Generate new OTP            |
 |                              |  4. Store OTP --------------->  |
 |                              |  5. Notify (email/SMS)          |
 |<--- "OTP sent" -------------|                                 |
 |                              |                                 |
 |  (User receives OTP)         |                                 |
 |                              |                                 |
 |  POST /login/passwordless/   |                                 |
 |       confirm/               |                                 |
 |  {email, otp}                |                                 |
 |----------------------------->|                                 |
 |                              |  1. Verify OTP                  |
 |                              |  2. Mark OTP used ------------->|
 |                              |  3. Fire POST_LOGIN_TRIGGER     |
 |                              |  4. Generate JWT tokens         |
 |<--- {access, refresh} ------|                                 |
```

**Use case**: Users who don't want to remember a password. They prove identity by accessing their email/phone.

---

## Flow 4: Web3 Wallet Login (SIWE / EIP-4361)

**Endpoints**: `POST /auth/login/wallet/challenge/` → `POST /auth/login/wallet/`
**Feature flag**: `WALLET_LOGIN`

> See [[Wallet Models]] for the full trust model and custody analysis, and [[Security]] for the SIWE hardening items.

Wallet login uses [EIP-4361 (Sign-In with Ethereum)](https://eips.ethereum.org/EIPS/eip-4361) with a **server-issued, single-use nonce**. The flow is two round-trips so the server owns the entire signed plaintext — the client never picks the nonce, the timestamp, or any part of the message wording.

### Round-trip 1: Challenge

```
Frontend                          BlockAuth                          Database
  |                                  |                                 |
  |  POST /login/wallet/challenge/    |                                 |
  |  {address}                        |                                 |
  |--------------------------------->|                                 |
  |                                  |  1. Validate address (0x + hex)  |
  |                                  |  2. Resolve domain against       |
  |                                  |     WALLET_LOGIN_EXPECTED_       |
  |                                  |     DOMAINS allow-list           |
  |                                  |  3. Generate nonce               |
  |                                  |     (secrets.token_hex(16))      |
  |                                  |  4. Build SIWE plaintext         |
  |                                  |     server-side (domain, uri,    |
  |                                  |     chain_id, nonce, issued_at,  |
  |                                  |     expiration_time)             |
  |                                  |  5. Persist nonce row --------->|
  |<-- {message, nonce, domain,      |     (TTL: WALLET_LOGIN_NONCE_    |
  |    chain_id, uri, issued_at,     |      TTL_SECONDS, default 300)   |
  |    expires_at} -----------------|                                 |
```

### Round-trip 2: Sign + verify

```
User's Wallet          Frontend               BlockAuth              Database
     |                    |                       |                      |
     |  Sign `message`    |                       |                      |
     |  verbatim          |                       |                      |
     |<-------------------|                       |                      |
     |  (Wallet shows     |                       |                      |
     |   SIWE prompt)     |                       |                      |
     |  signature ------->|                       |                      |
     |                    |                       |                      |
     |                    |  POST /login/wallet/  |                      |
     |                    |  {wallet_address,     |                      |
     |                    |   message, signature} |                      |
     |                    |--------------------->|                      |
     |                    |                       |  1. Parse SIWE       |
     |                    |                       |     plaintext        |
     |                    |                       |     (CRLF-tolerant,  |
     |                    |                       |      dup-field aware)|
     |                    |                       |  2. address match    |
     |                    |                       |  3. Domain in allow- |
     |                    |                       |     list             |
     |                    |                       |  4. URI host ==      |
     |                    |                       |     domain (#117)    |
     |                    |                       |  5. Timestamp checks |
     |                    |                       |     (notBefore, exp) |
     |                    |                       |  6. SELECT ... FOR   |
     |                    |                       |     UPDATE on nonce  |
     |                    |                       |     row ------------>|
     |                    |                       |  7. Cross-check      |
     |                    |                       |     domain / chain_id|
     |                    |                       |     against nonce row|
     |                    |                       |  8. Low-s malleability
     |                    |                       |     check            |
     |                    |                       |  9. recover_message  |
     |                    |                       |     == claimed addr  |
     |                    |                       |  10. Mark nonce      |
     |                    |                       |      consumed ------>|
     |                    |                       |  11. Find/create user|
     |                    |                       |      (get_or_create, |
     |                    |                       |       post-commit    |
     |                    |                       |       triggers)      |
     |                    |                       |  12. Issue JWTs      |
     |                    |<-- {access, refresh,  |                      |
     |                    |    user} ------------|                      |
```

### Response payload (issue #97)

```json
{
  "access": "<jwt>",
  "refresh": "<jwt>",
  "user": {
    "id": "<uuid>",
    "email": null,
    "is_verified": false,
    "wallet_address": "0xabc...",
    "first_name": null,
    "last_name": null
  }
}
```

Wallet-first Creators have no email; `email` is `null` (never coerced to `""`).

### Error codes

All failures return a consistent envelope: `{"error": {"code": "<code>", "message": "<human-readable>"}}`. The `code` field is the stable contract. See [[Security]] for what each check enforces.

| Code | Status | Meaning |
|---|---|---|
| `malformed_message` | 400 | SIWE plaintext didn't parse |
| `invalid_address` | 400 | Wallet address not 0x-prefixed 42-char hex |
| `address_mismatch` | 400 | `wallet_address` body field ≠ SIWE address line |
| `unsupported_version` | 400 | Non-`1` SIWE version |
| `domain_not_allowed` | 400 | Requested domain not in `WALLET_LOGIN_EXPECTED_DOMAINS` |
| `domain_mismatch` | 401 | Signed SIWE domain not in allow-list |
| `uri_host_mismatch` | 401 | SIWE URI host ≠ SIWE domain (#117) |
| `not_yet_valid` | 401 | `notBefore` in the future |
| `expired` | 401 | SIWE `expirationTime` has passed |
| `nonce_invalid` | 401 | Nonce unknown, already consumed, or expired |
| `nonce_domain_mismatch` | 401 | SIWE domain ≠ domain recorded with the nonce |
| `nonce_chain_mismatch` | 401 | SIWE chain_id ≠ chain_id recorded with the nonce |
| `nonce_expired` | 401 | Nonce row has passed its TTL |
| `invalid_signature` | 400 | Signature not 65 bytes / not hex / bad recovery byte |
| `malleable_signature` | 400 | `s` value above `secp256k1_n / 2` |
| `signature_recovery_failed` | 400 | `recover_message` rejected the signature |
| `signature_mismatch` | 401 | Recovered signer ≠ claimed wallet_address |
| `signature_internal_error` | 500 | Library regression (Sentry alert, not attacker input) |
| `login_failed` | 401 | Auto-create disabled and wallet not registered (generic — anti-oracle) |
| `auto_create_disabled` | 403 | Auto-create disabled, with `WALLET_LOGIN_EXPOSE_REGISTRATION_STATUS=True` |

### Critical security properties

- Private key **never** leaves the user's device.
- Platform stores **only** the public address.
- Nonces are **single-use**, consumed atomically under `SELECT ... FOR UPDATE`.
- **Server owns the plaintext** — no client-chosen fields reach the signed bytes.
- URI host must match domain (`uri_host_mismatch` — #117). Prevents phishing domains whose URI points at a different host from passing the allow-list.
- Low-s malleability bound (`malleable_signature`).
- Strict domain allow-list — no wildcard suffixes, no subdomain leniency.

### Required settings

```python
# settings.py
WALLET_LOGIN_EXPECTED_DOMAINS = ("app.example.com", "staging.example.com")
WALLET_LOGIN_DEFAULT_CHAIN_ID = 1            # Mainnet; override per deployment
WALLET_LOGIN_NONCE_TTL_SECONDS = 300         # 5 min; tighten if needed
WALLET_LOGIN_AUTO_CREATE = False             # Closed membership; recommended default
# WALLET_LOGIN_EXPOSE_REGISTRATION_STATUS = True  # Opt in to 403 for unknown wallets
```

### Periodic cleanup

The `expires_at` column is indexed for the periodic `prune_wallet_nonces` management command. Consumers schedule it themselves. See the [README](https://github.com/BloclabsHQ/auth-pack#scheduling-prune_wallet_nonces) for cron / Celery Beat / Kubernetes CronJob / ECS examples. The command emits a `wallet_nonce.pruned` observability event per batch (see the [Observability section](https://github.com/BloclabsHQ/auth-pack#observability--metrics) for the callback contract).

**What gets stored**: `wallet_address` (public) on the user model, plus one `WalletLoginNonce` row per challenge (short-lived).

---

## Flow 5: Passkey / WebAuthn Login

**Endpoints**: Registration (`/passkey/register/options/` + `/verify/`) and Authentication (`/passkey/auth/options/` + `/verify/`)
**Feature flag**: `PASSKEY_AUTH`

> See [[TOTP and Passkeys]] for detailed API reference.

### Registration (user must already be authenticated)

```
User Device             Frontend               BlockAuth              Database
     |                     |                       |                      |
     |                     |  POST /passkey/       |                      |
     |                     |  register/options/    |                      |
     |                     |  (with JWT Bearer)    |                      |
     |                     |--------------------->|                      |
     |                     |                       |  Generate challenge   |
     |                     |                       |  Store challenge ---->|
     |                     |<-- options + challenge|                      |
     |                     |                       |                      |
     |  Biometric prompt   |                       |                      |
     |  (Face ID/Touch ID  |                       |                      |
     |   /Windows Hello)   |                       |                      |
     |<--------------------|                       |                      |
     |  User verifies      |                       |                      |
     |  Authenticator      |                       |                      |
     |  creates keypair    |                       |                      |
     |  Signs challenge    |                       |                      |
     |-------------------->|                       |                      |
     |                     |  POST /passkey/       |                      |
     |                     |  register/verify/     |                      |
     |                     |--------------------->|                      |
     |                     |                       |  Verify attestation   |
     |                     |                       |  Check challenge      |
     |                     |                       |  Store credential --->|
     |                     |                       |    (public key,       |
     |                     |                       |     credential ID,    |
     |                     |                       |     sign counter)     |
     |                     |<-- credential info ---|                      |
```

### Authentication (public, no JWT needed)

```
User Device             Frontend               BlockAuth              Database
     |                     |                       |                      |
     |                     |  POST /passkey/       |                      |
     |                     |  auth/options/        |                      |
     |                     |  {username?}          |                      |
     |                     |--------------------->|                      |
     |                     |                       |  Generate challenge   |
     |                     |<-- challenge ---------|                      |
     |                     |                       |                      |
     |  Biometric prompt   |                       |                      |
     |<--------------------|                       |                      |
     |  User verifies      |                       |                      |
     |  Signs challenge    |                       |                      |
     |-------------------->|                       |                      |
     |                     |  POST /passkey/       |                      |
     |                     |  auth/verify/         |                      |
     |                     |--------------------->|                      |
     |                     |                       |  Find credential ---->|
     |                     |                       |  Verify signature     |
     |                     |                       |  Check counter        |
     |                     |                       |  (clone detection)    |
     |                     |                       |  Update last_used --->|
     |                     |                       |  Generate JWT         |
     |                     |<-- {access, refresh} -|                      |
```

**Biometric data never reaches the server.** The server only receives and stores cryptographic public keys. See the GDPR analysis in `blockauth/passkey/README.md` in the source repository.

---

## Flow 6: Social OAuth Login

**Endpoints**: `GET /auth/{provider}/` → `GET /auth/{provider}/callback/`
**Feature flag**: `SOCIAL_AUTH` + provider configuration
**Providers**: Google, Facebook, LinkedIn

```
User                  Frontend            BlockAuth           OAuth Provider
 |                       |                    |                     |
 |  Click "Login with    |                    |                     |
 |   Google"             |                    |                     |
 |--------------------->|                    |                     |
 |                       |  GET /auth/google/ |                     |
 |                       |------------------>|                     |
 |                       |                    |  Build OAuth URL    |
 |                       |                    |  (client_id, scope, |
 |                       |                    |   redirect_uri,     |
 |                       |                    |   state param)      |
 |                       |<-- redirect URL --|                     |
 |                       |                    |                     |
 |  Redirect to Google consent page           |                     |
 |----------------------------------------------->                 |
 |                       |                    |                     |
 |  User consents        |                    |                     |
 |  Google redirects back with ?code=xyz      |                     |
 |<------------------------------------------------                |
 |                       |                    |                     |
 |  GET /auth/google/callback/?code=xyz       |                     |
 |-------------------------------------->     |                     |
 |                       |                    |  Exchange code ---->|
 |                       |                    |  for access token   |
 |                       |                    |<-- access token ----|
 |                       |                    |  Fetch user profile>|
 |                       |                    |<-- {email, name} --|
 |                       |                    |                     |
 |                       |                    |  Find/create user   |
 |                       |                    |  Fire triggers      |
 |                       |                    |  Generate JWT       |
 |<--- {access, refresh} -------------------|                     |
```

**What gets stored**: Email and basic profile info from the OAuth provider. The OAuth access token from Google/Facebook/LinkedIn is NOT stored -- it's used once to fetch the profile and discarded.

---

## Flow 7: KDF Wallet Derivation

**This is NOT an HTTP endpoint** -- it's a programmatic API used by your backend code.

> See [[Wallet Models]] for the full custody and trust analysis.
> See [[KDF System]] for the API reference.

```
Your Backend Code              BlockAuth KDF               Database
      |                            |                          |
      |  kdf_manager.create_wallet |                          |
      |  (email, password,         |                          |
      |   wallet_name)             |                          |
      |--------------------------->|                          |
      |                            |                          |
      |                            |  1. Generate salt        |
      |                            |     (email + wallet_name |
      |                            |      + master_salt)      |
      |                            |                          |
      |                            |  2. KDF derive           |
      |                            |     (PBKDF2 or Argon2)   |
      |                            |     email + password      |
      |                            |     + salt                |
      |                            |     = private key         |
      |                            |                          |
      |                            |  3. Derive ETH address   |
      |                            |     from private key     |
      |                            |                          |
      |                            |  4. Encrypt private key  |
      |                            |     with user password   |
      |                            |     = user_encrypted_key |
      |                            |                          |
      |                            |  5. Encrypt private key  |
      |                            |     with platform key    |
      |                            |     = platform_encrypted |
      |                            |       _key               |
      |                            |                          |
      |                            |  6. Clear private key    |
      |                            |     from memory          |
      |                            |                          |
      |<-- {wallet_address,        |                          |
      |     user_encrypted_key,    |                          |
      |     platform_encrypted_key,|                          |
      |     user_salt}             |                          |
      |                            |                          |
      |  Store in your DB ---------------------------------->|
```

**Later -- user decrypts**:
```python
private_key = kdf_manager.decrypt_with_user_password(
    email, password, user_encrypted_key, user_salt
)
```

**Later -- platform recovers**:
```python
private_key = kdf_manager.decrypt_with_platform_key(
    platform_encrypted_key
)
```

---

## Flow 8: Step-Up Authentication (RFC 9470)

**This is a cross-service pattern**, not a single endpoint. The auth service issues a "receipt" after additional factor verification, and another service validates it.

> See [[Step-Up Authentication]] for the full API reference.

```
User                   Auth Service              Wallet/Sensitive Service
 |                        |                           |
 |  "I want to sign a     |                           |
 |   transaction"         |                           |
 |-------------------------------------------------->|
 |                        |                           |
 |                        |                           | Check: does this
 |                        |                           | operation need
 |                        |                           | step-up auth?
 |                        |                           |
 |<--- 401 + "step-up authentication required" ------|
 |                        |                           |
 |  Complete additional   |                           |
 |  factor (TOTP, etc.)   |                           |
 |----------------------->|                           |
 |                        |  Verify factor            |
 |                        |  Issue receipt JWT:       |
 |                        |  {                        |
 |                        |    sub: "user-id",        |
 |                        |    type: "stepup_receipt",|
 |                        |    aud: "wallet-service", |
 |                        |    scope: "mpc",          |
 |                        |    exp: now + 120s,       |
 |                        |    jti: "unique-id"       |
 |                        |  }                        |
 |<-- receipt token ------|                           |
 |                        |                           |
 |  Retry original request with:                      |
 |  X-TOTP-Receipt: <receipt-token>                   |
 |-------------------------------------------------->|
 |                        |                           | Validate receipt:
 |                        |                           | - Verify HS256 sig
 |                        |                           | - Check aud matches
 |                        |                           | - Check scope matches
 |                        |                           | - Check sub matches
 |                        |                           |   authenticated user
 |                        |                           | - Check not expired
 |                        |                           |
 |<--- transaction signed ----------------------------|
```

**Security properties**:
- Receipts are short-lived (default 120 seconds)
- Audience-bound (can't use a receipt meant for service A on service B)
- Scope-bound (can't use a receipt meant for "mpc" on "admin" operations)
- Subject-bound (prevents IDOR -- receipt for user A can't be used by user B)
- Unique JTI for audit logging

---

## Flow 9: Token Refresh

**Endpoint**: `POST /auth/token/refresh/`
**Feature flag**: `TOKEN_REFRESH`

```
Client                       BlockAuth                         Database
 |                              |                                 |
 |  POST /auth/token/refresh/   |                                 |
 |  {refresh: "eyJ..."}        |                                 |
 |----------------------------->|                                 |
 |                              |  1. Decode refresh token        |
 |                              |  2. Verify signature            |
 |                              |  3. Check type == "refresh"     |
 |                              |  4. Check not expired           |
 |                              |  5. Check not blacklisted       |
 |                              |  6. Blacklist old refresh ----->|
 |                              |     (if ROTATE_REFRESH_TOKENS)  |
 |                              |  7. Issue new token pair        |
 |<--- {access, refresh} ------|                                 |
```

**Rotation**: When `ROTATE_REFRESH_TOKENS` is enabled (default), the old refresh token is blacklisted after use. This means each refresh token can only be used once.

---

## Flow 10: Password Reset

**Endpoints**: `POST /auth/password/reset/` → `POST /auth/password/reset/confirm/`
**Feature flag**: `PASSWORD_RESET`

```
User                         BlockAuth                         Database
 |                              |                                 |
 |  POST /password/reset/       |                                 |
 |  {email}                     |                                 |
 |----------------------------->|                                 |
 |                              |  1. Look up user (silent fail   |
 |                              |     if not found -- no user     |
 |                              |     enumeration)                |
 |                              |  2. Invalidate old OTPs ------->|
 |                              |  3. Generate new OTP            |
 |                              |  4. Store OTP --------------->  |
 |                              |  5. Notify (email/SMS)          |
 |<--- "If account exists,     |                                 |
 |      OTP sent" -------------|                                 |
 |                              |                                 |
 |  POST /password/reset/       |                                 |
 |       confirm/               |                                 |
 |  {email, otp, new_password}  |                                 |
 |----------------------------->|                                 |
 |                              |  1. Verify OTP                  |
 |                              |  2. Validate new password       |
 |                              |  3. Hash new password           |
 |                              |  4. Update user --------------->|
 |                              |  5. Mark OTP used ------------->|
 |                              |  6. Fire POST_PASSWORD_RESET    |
 |                              |     _TRIGGER                    |
 |<--- "Password reset" -------|                                 |
```

---

## How Flows Converge

Every authentication method produces the same output:

```
                     +-----------------+
                     | Email/Password  |---+
                     +-----------------+   |
                     | Passwordless    |---+
                     +-----------------+   |
                     | Wallet (MetaMask)|--+
                     +-----------------+   |     +------------------+
                     | Passkey (FaceID)|---+---->| JWT Token Pair   |
                     +-----------------+   |     | {access, refresh}|
                     | Google OAuth    |---+     +--------+---------+
                     +-----------------+   |              |
                     | Facebook OAuth  |---+              v
                     +-----------------+   |     +------------------+
                     | LinkedIn OAuth  |---+     | JWTAuthentication|
                     +-----------------+         | DRF Backend      |
                                                 +--------+---------+
                                                          |
                                                          v
                                                 Your API endpoints
                                                 see the same user
                                                 regardless of how
                                                 they authenticated
```

The JWT payload always contains at minimum:
- `user_id`: The user's database ID
- `type`: "access" or "refresh"
- `exp`: Expiration timestamp
- `iat`: Issued-at timestamp
- Plus any custom claims from registered `CustomClaimsProvider` implementations

This convergence is the core design principle of BlockAuth: **many ways in, one way through.**
