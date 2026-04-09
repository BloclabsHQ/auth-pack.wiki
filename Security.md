# Security

## Standards

All code must comply with the project's [SECURITY_STANDARDS.md](https://github.com/BloclabsHQ/auth-pack/blob/dev/.claude/SECURITY_STANDARDS.md).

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

## What NOT to Do

- Never log passwords, tokens, or private keys
- Never use `traceback.print_exc()` in production code
- Never store plaintext private keys
- Never use `==` for cryptographic comparisons (use `hmac.compare_digest()`)
- Never put `logging.basicConfig()` in library code
- Never create mock users with fabricated data when DB lookup fails

## Rate Limiting

| Endpoint Type | Default Limit |
|--------------|---------------|
| General auth (`RequestThrottle`) | 3 requests / 30 seconds (configurable via `REQUEST_LIMIT`) |
| OTP requests (`OTPThrottle`) | 3 / 30 seconds + 10 / day per identifier |
| Login endpoints (`EnhancedThrottle`) | 10 / 60 seconds, lockout after 5 consecutive failures (15 min cooldown) |
