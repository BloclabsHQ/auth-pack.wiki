# Step-Up Authentication

RFC 9470 receipt-based step-up authentication. Django-independent — works in any Python service.

## Concept

A **receipt** is a short-lived HS256 JWT proving a user completed an additional auth factor. The issuing service creates it after factor verification; the consuming service validates it before allowing sensitive operations.

## Usage

### Issuing (auth service)

```python
from blockauth.stepup import ReceiptIssuer

issuer = ReceiptIssuer(
    secret=STEPUP_SECRET,  # min 32 chars, from env/config
    issuer="my-auth-service",
    default_audience="my-wallet-service",
    default_scope="mpc",
    default_ttl_seconds=120,
)

# After TOTP verification succeeds:
receipt = issuer.issue(subject=str(user.id))
```

### Validating (consuming service)

```python
from blockauth.stepup import ReceiptValidator, ReceiptValidationError

validator = ReceiptValidator(
    secret=STEPUP_SECRET,  # min 32 chars, from env/config
    expected_audience="my-wallet-service",
    expected_scope="mpc",
)

try:
    claims = validator.validate(
        token=receipt_from_header,
        expected_subject=authenticated_user_id,  # anti-IDOR
    )
    # claims.subject, claims.scope, claims.jti, claims.expires_at
except ReceiptValidationError as e:
    # e.reason, e.code (e.g., "receipt_expired", "receipt_subject_mismatch")
    return 403
```

## Receipt JWT Claims

```json
{
  "sub": "user-uuid",
  "type": "stepup_receipt",
  "aud": "my-wallet-service",
  "scope": "mpc",
  "iat": 1740000000,
  "exp": 1740000120,
  "jti": "random-hex-16-bytes",
  "iss": "my-auth-service"
}
```

## Error Codes

| Code | Meaning |
|------|---------|
| `receipt_expired` | Receipt past TTL |
| `receipt_audience_mismatch` | Wrong `aud` claim |
| `receipt_signature_invalid` | Signature verification failed |
| `receipt_malformed` | Cannot decode JWT |
| `receipt_wrong_type` | `type` is not `stepup_receipt` |
| `receipt_scope_mismatch` | Wrong `scope` claim |
| `receipt_no_subject` | Missing `sub` claim |
| `receipt_subject_mismatch` | `sub` doesn't match expected user |

## Security Properties

- HS256 signature binds receipt to shared secret
- `type` claim prevents confusion with session/access JWTs
- `aud` claim prevents cross-service replay
- `sub` must match authenticated user (anti-IDOR)
- `exp` enforces short TTL (default 120s)
- `jti` provides unique ID for audit logging
