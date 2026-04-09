# Architecture

How BlockAuth's components connect, what each layer does, and where the boundaries sit.

## System Overview

BlockAuth is a Django REST Framework package. You install it into your Django project, configure it via `BLOCK_AUTH_SETTINGS`, and include its URLs. It provides REST API endpoints -- no UI, no frontend code.

```
┌──────────────────────────────────────────────────────────────────┐
│                       YOUR DJANGO PROJECT                         │
│                                                                   │
│  settings.py                                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  BLOCK_AUTH_SETTINGS = {                                  │    │
│  │    FEATURES: { SIGNUP, BASIC_LOGIN, WALLET_LOGIN, ... },  │    │
│  │    ALGORITHM: "HS256",                                    │    │
│  │    DEFAULT_NOTIFICATION_CLASS: "myapp.MyNotification",    │    │
│  │    POST_SIGNUP_TRIGGER: "myapp.MyPostSignup",             │    │
│  │  }                                                        │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                   │
│  urls.py                                                          │
│  path("auth/", include("blockauth.urls"))                        │
│                              |                                    │
│                              v                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                    BLOCKAUTH PACKAGE                       │   │
│  │                                                           │   │
│  │  Feature Flag Router ─────────────────────────────────    │   │
│  │  Only registers URLs for enabled features                 │   │
│  │                                                           │   │
│  │  ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌────────────┐    │   │
│  │  │ Views   │ │Serializers│ │ Models  │ │   Utils    │    │   │
│  │  │ (DRF)   │→│(validate) │→│(User,OTP│ │(rate limit,│    │   │
│  │  │         │ │          │ │ Passkey) │ │ web3, etc) │    │   │
│  │  └────┬────┘ └──────────┘ └─────────┘ └────────────┘    │   │
│  │       │                                                   │   │
│  │       v                                                   │   │
│  │  ┌──────────────────────────────────────────────────┐    │   │
│  │  │              JWT Token Manager                    │    │   │
│  │  │  HS256 / RS256 / ES256                           │    │   │
│  │  │  + Custom Claims Providers                        │    │   │
│  │  │  → issues {access, refresh} for every auth method │    │   │
│  │  └──────────────────────────────────────────────────┘    │   │
│  │                                                           │   │
│  │  ┌──────────────────────────────────────────────────┐    │   │
│  │  │              Extension Points                     │    │   │
│  │  │  Triggers → your lifecycle hooks                  │    │   │
│  │  │  Notifications → your delivery logic              │    │   │
│  │  │  Storage interfaces → your backend choice         │    │   │
│  │  └──────────────────────────────────────────────────┘    │   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

## Feature Flag Router

BlockAuth's URL configuration (`blockauth/urls.py`) is **dynamic**. At Django startup, it reads `BLOCK_AUTH_SETTINGS["FEATURES"]` and only registers endpoints for enabled features.

```python
# If WALLET_LOGIN is False, POST /auth/login/wallet/ simply doesn't exist (404)
# If PASSKEY_AUTH is False, all /auth/passkey/* endpoints are gone
```

Available feature flags:

| Flag | Controls | Default |
|------|----------|---------|
| `SIGNUP` | `/signup/`, `/signup/confirm/`, `/signup/otp/resend/` | `True` |
| `BASIC_LOGIN` | `/login/basic/` | `True` |
| `PASSWORDLESS_LOGIN` | `/login/passwordless/`, `/login/passwordless/confirm/` | `True` |
| `WALLET_LOGIN` | `/login/wallet/` | `True` |
| `TOKEN_REFRESH` | `/token/refresh/` | `True` |
| `PASSWORD_RESET` | `/password/reset/`, `/password/reset/confirm/` | `True` |
| `PASSWORD_CHANGE` | `/password/change/` | `True` |
| `EMAIL_CHANGE` | `/email/change/`, `/email/change/confirm/` | `True` |
| `WALLET_EMAIL_ADD` | `/wallet/email/add/` | `True` |
| `SOCIAL_AUTH` | `/google/`, `/facebook/`, `/linkedin/` + callbacks | `True` |
| `PASSKEY_AUTH` | All `/passkey/*` endpoints | `True` |

Social auth endpoints additionally require the provider to be configured in `AUTH_PROVIDERS`.

## The JWT Pipeline

Every authentication method converges into the same JWT token pipeline:

```
 Email/Password ──┐
 Passwordless ────┤
 Wallet ──────────┤
 Passkey ─────────┼──> JWT Token Manager ──> {access, refresh}
 Google OAuth ────┤         |
 Facebook OAuth ──┤    Custom Claims
 LinkedIn OAuth ──┘    Providers
                       (pluggable)
```

### Token structure

Access and refresh tokens are standard JWTs with these base claims:

```json
{
  "user_id": "uuid",
  "type": "access",
  "exp": 1712345678,
  "iat": 1712342078,
  "jti": "cryptographically-random-id"
}
```

Base claims (`user_id`, `type`, `exp`, `iat`, `jti`) cannot be overridden by custom claims providers. This prevents accidental or malicious claim collision.

### Custom claims

Register a `CustomClaimsProvider` to add data to every token:

```python
# In your Django app's ready() method
from blockauth.jwt.token_manager import jwt_manager
from blockauth.jwt.interfaces import CustomClaimsProvider

class MyClaimsProvider(CustomClaimsProvider):
    def get_custom_claims(self, user) -> dict:
        return {"role": user.role, "org_id": str(user.org_id)}

    def validate_custom_claims(self, claims: dict) -> bool:
        return "role" in claims

jwt_manager.register_claims_provider(MyClaimsProvider())
```

### Token refresh and rotation

When `ROTATE_REFRESH_TOKENS` is enabled (default `True`), the refresh endpoint:

1. Validates the incoming refresh token
2. Blacklists it (via `blockauth.utils.token_blacklist`)
3. Issues a fresh access + refresh pair

This means each refresh token is single-use. A compromised refresh token becomes useless after the legitimate user refreshes.

### Authentication backend

`JWTAuthentication` is a DRF authentication class. Add it to your DRF settings:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "blockauth.authentication.JWTAuthentication",
    ],
}
```

It extracts the `Bearer` token from the `Authorization` header, decodes it, validates the signature and expiry, looks up the user, and attaches `request.user`.

## Rate Limiting

BlockAuth has two throttle classes:

| Class | Used for | Behavior |
|-------|----------|----------|
| `RequestThrottle` | General endpoint protection | Sliding window per (identifier, subject, IP). **Fails closed** -- missing identifier or IP = denied. |
| `EnhancedThrottle` | Login endpoints (basic + wallet) | Tracks failures. After `max_failures` consecutive failures, enforces a `cooldown_minutes` lockout period. Resets on success. |
| `OTPThrottle` | OTP generation endpoints | Extends `RequestThrottle` with OTP-specific limits. |

`EnhancedThrottle` is wired into `BasicAuthLoginView` and `WalletAuthLoginView`. Failed login attempts call `record_failure()`, successful ones call `record_success()`.

## Wallet Authentication

BlockAuth supports two fundamentally different wallet models. See [Wallet Models](Wallet-Models) for the full trust analysis.

**Linked wallets** (MetaMask login via `POST /login/wallet/`):
- User signs a structured JSON message (nonce + timestamp + body)
- BlockAuth recovers the signer address and compares (timing-safe)
- Nonce is consumed (single-use, cached) to prevent replay
- Platform stores only the public address -- zero access to wallet funds

**Derived wallets** (KDF system):
- Platform derives a private key from email + password via PBKDF2/Argon2
- Private key is dual-encrypted (user password + platform master key)
- Platform has recovery capability -- this is hybrid custody, not self-custody

## Extension Point Architecture

### Triggers

Lifecycle hooks that fire at auth events. Your implementations receive a context dict with relevant data (never plaintext passwords).

```
PRE_SIGNUP_TRIGGER ──> before user creation
POST_SIGNUP_TRIGGER ──> after signup confirmed
POST_LOGIN_TRIGGER ──> after any successful login
POST_PASSWORD_CHANGE_TRIGGER ──> after password changed
POST_PASSWORD_RESET_TRIGGER ──> after password reset
```

Configure via `BLOCK_AUTH_SETTINGS` with dotted import paths. Default implementations (`Dummy*Trigger`) just log.

### Notifications

BlockAuth generates OTPs and events but does **not** deliver them. You implement `BaseNotification.notify(method, event, context)` to handle delivery via your preferred channel (SendGrid, Twilio, SNS, etc.).

The default `DummyNotification` logs to console. Replace it in production.

Events emitted:

| Event | Trigger |
|-------|---------|
| `otp.request` | OTP generated (signup, login, reset, email change) |
| `success.password_reset` | Password reset completed |
| `success.password_change` | Password change completed |
| `success.email_change` | Email change completed |
| `passkey.registered` | New passkey registered |
| `passkey.authenticated` | Passkey login succeeded |
| `passkey.revoked` | Passkey deleted |
| `passkey.counter_regression` | Possible cloned authenticator detected |

### Storage Interfaces

TOTP and Passkey modules use pluggable storage backends:

| Interface | Default implementation | Purpose |
|-----------|----------------------|---------|
| `ITOTP2FAStore` | `DjangoTOTP2FAStore` | Where TOTP secrets and verification logs live |
| `ICredentialStore` | `DjangoCredentialStore` | Where WebAuthn credentials live |

Both have in-memory implementations (`MemoryTOTPStore`, `MemoryCredentialStore`) for testing.

## Step-Up Authentication

The `blockauth.stepup` module is **Django-independent** -- it depends only on PyJWT and stdlib. It implements RFC 9470 step-up authentication using short-lived HS256 JWT "receipts".

Use case: After a user completes an additional auth factor (e.g., TOTP), the auth service issues a receipt. Another service (e.g., a wallet service) validates the receipt before allowing a sensitive operation.

See [Step-Up Authentication](Step-Up-Authentication) for the API reference and [Authentication Flows](Authentication-Flows) for the sequence diagram.

## Package Structure

```
blockauth/
├── authentication.py          # JWTAuthentication (DRF backend)
├── conf.py                    # BLOCK_AUTH_SETTINGS defaults + reload
├── urls.py                    # Feature-flag-driven URL generation
├── notification.py            # BaseNotification, NotificationEvent, send_otp
├── triggers.py                # BaseTrigger + Dummy* implementations
├── enums.py                   # AuthenticationType enum
├── constants/
│   ├── core.py               # Features, URLNames, SocialProviders, ConfigKeys
│   └── sensitive_fields.py   # Fields excluded from log output
├── models/
│   ├── user.py               # BlockUser (abstract base)
│   └── otp.py                # OTP model + OTPSubject enum
├── views/
│   ├── basic_auth_views.py   # Signup, login, password, email, refresh
│   ├── wallet_auth_views.py  # Wallet login + email add
│   ├── google_auth_views.py  # Google OAuth
│   ├── facebook_auth_views.py # Facebook OAuth
│   └── linkedin_auth_views.py # LinkedIn OAuth
├── serializers/
│   ├── otp_serializers.py
│   ├── user_account_serializers.py
│   └── wallet_serializers.py
├── jwt/
│   ├── interfaces.py         # CustomClaimsProvider ABC
│   └── token_manager.py      # JWTTokenManager + jwt_manager singleton
├── utils/
│   ├── token.py              # Token class, generate_auth_token
│   ├── token_blacklist.py    # Refresh token rotation blacklist
│   ├── config.py             # get_config, get_block_auth_user_model
│   ├── validators.py         # BlockAuthPasswordValidator
│   ├── rate_limiter.py       # RequestThrottle, EnhancedThrottle, OTPThrottle
│   ├── feature_flags.py      # is_feature_enabled
│   ├── logger.py             # blockauth_logger
│   ├── generics.py           # model_to_json, sanitize_log_context
│   └── web3/
│       └── wallet.py         # WalletAuthenticator (signature + replay protection)
├── kdf/
│   ├── services.py           # PBKDF2Service, Argon2Service, KDFManager
│   └── constants.py          # SecurityConstants, ErrorMessages
├── totp/
│   ├── services/
│   │   ├── totp_service.py   # TOTPService
│   │   └── encryption.py     # Secret encryption
│   └── storage/
│       ├── base.py           # ITOTP2FAStore ABC, TOTP2FAData
│       ├── django_storage.py # DjangoTOTP2FAStore
│       └── memory_storage.py # Testing backend
├── passkey/
│   ├── services/
│   │   ├── passkey_service.py # PasskeyService
│   │   ├── challenge_service.py
│   │   └── cleanup_service.py
│   └── storage/
│       ├── base.py           # ICredentialStore ABC, CredentialData
│       ├── django_storage.py # DjangoCredentialStore
│       └── memory_storage.py # Testing backend
└── stepup/
    └── receipt.py            # ReceiptIssuer, ReceiptValidator (Django-independent)
```
