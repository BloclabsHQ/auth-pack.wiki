# API Endpoints

All endpoints are feature-flag controlled via `BLOCK_AUTH_SETTINGS['FEATURES']`.
Base path depends on your URL configuration (e.g., `path('auth/', include('blockauth.urls'))`).

## Authentication

| Method | Path | Feature Flag | Description |
|--------|------|-------------|-------------|
| POST | `signup/` | SIGNUP | Register with email/phone + password |
| POST | `signup/otp/resend/` | SIGNUP | Resend signup OTP |
| POST | `signup/confirm/` | SIGNUP | Confirm signup with OTP |
| POST | `login/basic/` | BASIC_LOGIN | Email/password login |
| POST | `login/passwordless/` | PASSWORDLESS_LOGIN | Request passwordless OTP |
| POST | `login/passwordless/confirm/` | PASSWORDLESS_LOGIN | Confirm passwordless login |
| POST | `login/wallet/` | WALLET_LOGIN | Web3 wallet signature auth |
| POST | `token/refresh/` | TOKEN_REFRESH | Refresh JWT tokens |

## Password Management

| Method | Path | Feature Flag | Description |
|--------|------|-------------|-------------|
| POST | `password/reset/` | PASSWORD_RESET | Request password reset OTP |
| POST | `password/reset/confirm/` | PASSWORD_RESET | Confirm password reset |
| POST | `password/change/` | PASSWORD_CHANGE | Change password (authenticated) |

## Email & Wallet

| Method | Path | Feature Flag | Description |
|--------|------|-------------|-------------|
| POST | `email/change/` | EMAIL_CHANGE | Request email change OTP |
| POST | `email/change/confirm/` | EMAIL_CHANGE | Confirm email change |
| POST | `wallet/email/add/` | WALLET_EMAIL_ADD | Add email to wallet account |

## OAuth (requires provider configuration)

| Method | Path | Provider |
|--------|------|----------|
| GET | `google/` | Google |
| GET | `google/callback/` | Google |
| GET | `facebook/` | Facebook |
| GET | `facebook/callback/` | Facebook |
| GET | `linkedin/` | LinkedIn |
| GET | `linkedin/callback/` | LinkedIn |

Configure providers in settings:
```python
BLOCK_AUTH_SETTINGS = {
    'AUTH_PROVIDERS': {
        'GOOGLE': {
            'CLIENT_ID': '...',
            'CLIENT_SECRET': '...',
        },
    },
}
```

## Passkey/WebAuthn

| Method | Path | Feature Flag | Description |
|--------|------|-------------|-------------|
| POST | `passkey/register/options/` | PASSKEY_AUTH | Get registration options |
| POST | `passkey/register/verify/` | PASSKEY_AUTH | Verify registration |
| POST | `passkey/auth/options/` | PASSKEY_AUTH | Get auth options |
| POST | `passkey/auth/verify/` | PASSKEY_AUTH | Verify authentication |
| GET | `passkey/credentials/` | PASSKEY_AUTH | List credentials |
| DELETE | `passkey/credentials/<uuid>/` | PASSKEY_AUTH | Delete credential |

## Response Format

### Login Success
```json
{
    "access": "eyJ...",
    "refresh": "eyJ..."
}
```

### Token Refresh
```json
{
    "access": "eyJ...",
    "refresh": "eyJ..."
}
```

### Error
```json
{
    "detail": "Error message"
}
```

## Rate Limiting

All endpoints are rate-limited. Default: 3 requests per 30 seconds per identifier + IP.
OTP endpoints have additional limits: 5 per minute, 20 per day.
