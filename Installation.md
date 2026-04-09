# Installation

## Install

### From GitHub Releases (recommended)

```bash
# uv (recommended)
uv add "blockauth @ https://github.com/BloclabsHQ/auth-pack/releases/download/v0.3.0/blockauth-0.3.0-py3-none-any.whl"

# pip
pip install https://github.com/BloclabsHQ/auth-pack/releases/download/v0.3.0/blockauth-0.3.0-py3-none-any.whl
```

### From Git

```bash
uv add "blockauth @ git+https://github.com/BloclabsHQ/auth-pack.git@dev"
```

### Editable (local development)

```bash
git clone https://github.com/BloclabsHQ/auth-pack.git
pip install -e ./auth-pack
```

## Django Configuration

### 1. Add to INSTALLED_APPS

```python
INSTALLED_APPS = [
    'blockauth',
    'rest_framework',
]
```

### 2. Configure BLOCK_AUTH_SETTINGS

```python
from datetime import timedelta

BLOCK_AUTH_SETTINGS = {
    # JWT
    'SECRET_KEY': 'your-jwt-secret',           # Falls back to Django SECRET_KEY
    'ALGORITHM': 'HS256',                       # HS256, RS256, or ES256
    'ACCESS_TOKEN_LIFETIME': timedelta(hours=1),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=1),

    # OTP
    'OTP_VALIDITY': timedelta(minutes=1),
    'OTP_LENGTH': 6,

    # User model
    'BLOCK_AUTH_USER_MODEL': 'myapp.User',

    # Feature flags
    'FEATURES': {
        'SIGNUP': True,
        'BASIC_LOGIN': True,
        'PASSWORDLESS_LOGIN': True,
        'WALLET_LOGIN': True,
        'TOKEN_REFRESH': True,
        'PASSWORD_RESET': True,
        'PASSWORD_CHANGE': True,
        'EMAIL_CHANGE': True,
        'WALLET_EMAIL_ADD': True,
        'SOCIAL_AUTH': True,
        'PASSKEY_AUTH': True,
    },
}
```

### 3. Add URLs

```python
from django.urls import path, include

urlpatterns = [
    path('auth/', include('blockauth.urls')),
]
```

### 4. Asymmetric JWT (RS256/ES256)

```python
BLOCK_AUTH_SETTINGS = {
    'ALGORITHM': 'RS256',
    'JWT_PRIVATE_KEY': open('private.pem').read(),  # PEM-encoded
    'JWT_PUBLIC_KEY': open('public.pem').read(),     # PEM-encoded
}
```

## All Settings

| Key | Default | Description |
|-----|---------|-------------|
| `SECRET_KEY` | Django's SECRET_KEY | JWT signing key (HS256) |
| `ALGORITHM` | `HS256` | JWT algorithm |
| `JWT_PRIVATE_KEY` | None | PEM private key (RS256/ES256) |
| `JWT_PUBLIC_KEY` | None | PEM public key (RS256/ES256) |
| `ACCESS_TOKEN_LIFETIME` | 1 hour | Access token TTL |
| `REFRESH_TOKEN_LIFETIME` | 1 day | Refresh token TTL |
| `OTP_VALIDITY` | 1 minute | OTP expiration |
| `OTP_LENGTH` | 6 | OTP digit count |
| `AUTH_HEADER_NAME` | `HTTP_AUTHORIZATION` | Auth header |
| `USER_ID_FIELD` | `id` | User model PK field |
| `BLOCK_AUTH_USER_MODEL` | required | Path to user model |
| `EMAIL_VERIFICATION_REQUIRED` | False | Require verified email |
| `FEATURES` | all True | Feature flag dict |
| `DEFAULT_NOTIFICATION_CLASS` | DummyNotification | Notification handler |
| `POST_SIGNUP_TRIGGER` | DummyPostSignupTrigger | Post-signup hook |
| `PRE_SIGNUP_TRIGGER` | DummyPreSignupTrigger | Pre-signup hook |
| `POST_LOGIN_TRIGGER` | DummyPostLoginTrigger | Post-login hook |
| `POST_PASSWORD_CHANGE_TRIGGER` | DummyPostPasswordChangeTrigger | Password change hook |
| `POST_PASSWORD_RESET_TRIGGER` | DummyPostPasswordResetTrigger | Password reset hook |
| `BLOCK_AUTH_LOGGER_CLASS` | DummyLogger | Logger implementation |
| `WALLET_MESSAGE_TTL` | 300 | Signed wallet message expiry (seconds) |
| `ROTATE_REFRESH_TOKENS` | True | Blacklist old refresh token on rotation |
| `REQUEST_LIMIT` | (3, 30) | (max requests, window seconds) per identifier+IP |
