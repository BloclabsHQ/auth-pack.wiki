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

## Flow 4: Web3 Wallet Login (MetaMask)

**Endpoint**: `POST /auth/login/wallet/`
**Feature flag**: `WALLET_LOGIN`

> See [[Wallet Models]] for the full trust model and custody analysis.

```
User's Wallet          Frontend               BlockAuth              Database/Cache
     |                    |                       |                       |
     |                    |  1. Frontend creates  |                       |
     |                    |  structured message:   |                       |
     |                    |  {                     |                       |
     |                    |    body: "Sign in",    |                       |
     |                    |    nonce: "uuid-v4",   |                       |
     |                    |    timestamp: now()    |                       |
     |                    |  }                     |                       |
     |                    |                       |                       |
     |  Sign message      |                       |                       |
     |<-------------------|                       |                       |
     |  (MetaMask popup:  |                       |                       |
     |   "Sign in to...")  |                       |                       |
     |  User clicks Sign  |                       |                       |
     |  signature ------->|                       |                       |
     |                    |                       |                       |
     |                    |  POST /login/wallet/  |                       |
     |                    |  {address, message,   |                       |
     |                    |   signature}           |                       |
     |                    |--------------------->|                       |
     |                    |                       |  1. Parse JSON msg     |
     |                    |                       |  2. Validate timestamp |
     |                    |                       |     (< WALLET_MESSAGE  |
     |                    |                       |      _TTL seconds)     |
     |                    |                       |  3. Check nonce not    |
     |                    |                       |     in cache --------->|
     |                    |                       |  4. Recover signer     |
     |                    |                       |     from signature     |
     |                    |                       |  5. hmac.compare_digest|
     |                    |                       |     (recovered, addr)  |
     |                    |                       |  6. Consume nonce ---->|
     |                    |                       |  7. Find/create user ->|
     |                    |                       |  8. Fire triggers      |
     |                    |                       |  9. Generate JWT       |
     |                    |<-- {access, refresh} -|                       |
```

**Critical security properties**:
- Private key **never** leaves the user's device
- Platform stores **only** the public address
- Nonces are single-use (cached, rejected on replay)
- Timestamps prevent old signatures from being reused
- All address comparisons are timing-safe

**What gets stored**: `wallet_address` (public) on the user model. Nothing else.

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
