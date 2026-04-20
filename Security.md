# Security

## Standards

All code must comply with the project's [SECURITY_STANDARDS.md](https://github.com/BloclabsHQ/Auth/blob/dev/.claude/SECURITY_STANDARDS.md).

## Key Security Properties

### JWT
- Algorithm pinned on decode: `algorithms=[self.algorithm]` (no algorithm confusion)
- Supports HS256, RS256, ES256
- Base claims (`user_id`, `jti`, `exp`, `iat`, `type`) cannot be overridden by custom claims

### Passwords
- Hashed via Django's `set_password()` (bcrypt recommended)
- Validated by `BlockAuthPasswordValidator` (8-128 chars, upper, lower, digit, symbol)

### OTP
- Generated with `secrets.choice()` (cryptographically secure)
- Configurable length and validity
- Rate-limited per identifier + IP

### KDF
- All comparisons use `hmac.compare_digest()` (timing-safe)
- Private keys cleared from memory after use
- Dual encryption: user key + platform key

### TOTP
- Secrets encrypted at rest
- Rate limiting with account lockout
- Counter tracking for replay prevention
- Backup codes stored as hashes

### Passkeys
- Biometric data never leaves device
- Server stores only public key + credential ID
- Sign count tracking for cloning detection

### Step-Up Receipts
- Short TTL (default 120s)
- Audience + scope binding
- Subject matching (anti-IDOR)

### SIWE Wallet Login (EIP-4361)

Wallet login was rewritten in v0.11.x to use [EIP-4361 (Sign-In with Ethereum)](https://eips.ethereum.org/EIPS/eip-4361) with a **server-issued, single-use nonce**. The old flow — a hand-rolled JSON message with a client-supplied timestamp + cached nonce — was retired.

The new flow (see [[Authentication Flows]] Flow 4) is two round-trips:

1. `POST /auth/login/wallet/challenge/` — server mints a nonce, builds the SIWE plaintext, and returns it. The client signs the returned bytes verbatim.
2. `POST /auth/login/wallet/` — server parses the signed SIWE message, consumes the nonce atomically, and verifies the signature.

**The server owns the entire plaintext.** The client never supplies any portion of the message that will be signed — that removes a whole class of parser-differential attacks that existed in the old client-built JSON format.

#### Hardening items shipped with SIWE

Every item below has an explicit test pinning the behaviour. Numbers match the internal tracking in issue #90 / PR #91.

1. **Auto-create race — `get_or_create` inside `transaction.atomic()`.** Two concurrent first-logins with the same wallet address return the same row rather than raising `IntegrityError`.
2. **Trigger fan-out is post-commit and exception-safe.** A `POST_SIGNUP_TRIGGER` that raises does not roll back user creation or prevent `POST_LOGIN_TRIGGER` from firing.
3. **Startup validation for `WALLET_LOGIN_EXPECTED_DOMAINS`.** Non-DEBUG boots that don't set the allow-list raise `ImproperlyConfigured` instead of silently accepting any domain. Offline commands (`migrate`, `collectstatic`, ...) are whitelisted so build-time `django.setup()` doesn't block deploys.
4. **No registration oracle by default.** When `WALLET_LOGIN_AUTO_CREATE=False` (recommended for closed-membership deployments), unknown wallets get a generic 401 with code `login_failed` rather than a distinct 403. Deployments that prefer the 403 can opt back in with `WALLET_LOGIN_EXPOSE_REGISTRATION_STATUS=True`.
5. **Narrowed exception handling in signature verification.** Genuine library regressions surface as `signature_internal_error` (with `logger.exception`) rather than being bucketed as attacker input 400s.
6. **Low-s signature malleability bound.** Signatures with `s > secp256k1_n / 2` are rejected with `malleable_signature` before `eth_account.recover_message` ever sees the bytes.
7. **CRLF-tolerant SIWE parser.** Clients that emit `\r\n` line endings are accepted rather than failing with an obscure missing-field error.
8. **Duplicate-field detection in SIWE parser.** Repeated `Nonce:` / `Chain ID:` / `URI:` lines are rejected rather than silently picking last-one-wins. The signature covers the whole plaintext, so accepting duplicates creates a parser-differential surface phishing relays love.
9. **Hard cap on SIWE message length at parse time.** 4096 bytes. Bigger inputs are almost certainly an attack (or a client bug).
10. **Throttle scoping per (IP, wallet_address, scope).** Challenge and login buckets are independent so one endpoint's rate limit can't starve the other.
11. **URI-domain consistency check** (added in v0.11.2 / PR #119). The SIWE `uri` host must match the SIWE `domain`. Rejected with `uri_host_mismatch`. Prevents phishing domains whose URI points at an attacker-controlled host from passing the domain allow-list — wallets display the URI, not the domain, so users see the phisher origin and sign anyway.

#### Nonce lifecycle

- **Single-use.** Nonce consumption happens atomically with `SELECT ... FOR UPDATE` inside a transaction. Two concurrent login attempts with the same signature cannot both win.
- **Expired nonces rejected on the read side.** TTL default is 5 minutes (`WALLET_LOGIN_NONCE_TTL_SECONDS`).
- **Periodic reaping via `prune_wallet_nonces` management command.** Consumers schedule this themselves (cron / Celery Beat / Kubernetes CronJob / ECS scheduled task). See the [README](https://github.com/BloclabsHQ/auth-pack#scheduling-prune_wallet_nonces) for cadence + examples.

#### Domain binding policy

- `WALLET_LOGIN_EXPECTED_DOMAINS` is a strict allow-list. **No wildcard suffixes, no subdomain leniency.** A deployment that wants `app.example.com` and `staging.example.com` to both authenticate must list both explicitly.
- The URI-host check (item 11) enforces the same policy: a SIWE message claiming `domain: example.com` but `uri: https://sub.example.com/` is rejected.
- Port-only differences pass — `urlparse(uri).hostname` ignores ports, and ports are not part of the security boundary here.

#### Decision log: why SIWE over the legacy JSON flow

The pre-v0.11 flow had the client build a JSON message `{body, nonce, timestamp}`, signed it, and posted to `/login/wallet/`. It worked, but:

- The **client chose the nonce and timestamp**, so replay protection depended on the server caching every nonce and validating the timestamp window. A buggy client could skew either.
- **No ecosystem alignment.** Wallets, libraries, and security auditors all expect EIP-4361 for wallet login. The JSON format was bespoke to BlockAuth.
- **The client chose the plaintext.** Any parser-differential bug between server and wallet was an attack surface.

SIWE flips all three: server mints the nonce, server mints the plaintext, wallets already understand the format. The move was also prerequisite for several hardening items (duplicate-field detection, domain binding, URI-host check) that weren't meaningful in the old format.

EIP-1271 (contract-wallet signatures) is **out of scope** — the current flow is EOA-only. Adding 1271 requires on-chain `isValidSignature` calls via an RPC provider that auth-pack does not own; tracked as a separate RFC.

## What NOT to Do

- Never log passwords, tokens, or private keys
- Never use `traceback.print_exc()` in production code
- Never store plaintext private keys
- Never use `==` for cryptographic comparisons (use `hmac.compare_digest()`)
- Never put `logging.basicConfig()` in library code
- Never create mock users with fabricated data when DB lookup fails
- Never skip the SIWE domain allow-list in non-DEBUG builds (`WALLET_LOGIN_SKIP_STARTUP_VALIDATION` is a dev-only escape hatch)

## Rate Limiting

| Endpoint Type | Default Limit |
|--------------|---------------|
| General auth (`RequestThrottle`) | 3 requests / 30 seconds (configurable via `REQUEST_LIMIT`) |
| OTP requests (`OTPThrottle`) | 3 / 30 seconds + 10 / day per identifier |
| Login endpoints (`EnhancedThrottle`) | 10 / 60 seconds, lockout after 5 consecutive failures (15 min cooldown) |
| Wallet challenge (`WalletChallengeThrottle`) | Independent bucket from wallet login so one endpoint can't starve the other |
| Wallet login (`WalletLoginThrottle`) | Independent bucket, scoped per (IP, wallet_address) |
