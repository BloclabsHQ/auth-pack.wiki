# TOTP & Passkeys

## TOTP (Time-Based One-Time Password)

### Architecture

TOTP uses a pluggable storage pattern:

```python
from blockauth import TOTPService, ITOTP2FAStore, TOTP2FAData

# Custom storage (B2B2C)
class MyStore(ITOTP2FAStore):
    def get_by_user_id(self, user_id): ...
    def create(self, user_id, encrypted_secret, ...): ...
    # ... implement all abstract methods

service = TOTPService(store=MyStore(), encryption_service=my_encryption)

# Django storage (B2C)
from blockauth.totp.storage.django_storage import DjangoTOTP2FAStore
service = TOTPService(store=DjangoTOTP2FAStore())
```

### Static Utilities

```python
from blockauth import TOTPService

secret = TOTPService.generate_secret()
code, counter = TOTPService.generate_totp(secret)
is_valid, counter = TOTPService.verify_totp(secret, user_code)
backup_codes = TOTPService.generate_backup_codes()
```

### Security Features

- Encrypted secret storage (AES)
- Rate limiting with lockout
- Replay prevention (counter tracking)
- Backup codes (hashed)
- Verification logging

## Passkeys / WebAuthn

### Architecture

Similar pluggable pattern:

```python
from blockauth import PasskeyService, ICredentialStore

class MyCredentialStore(ICredentialStore):
    def get_by_user_id(self, user_id): ...
    def create(self, user_id, credential_id, ...): ...
    # ... implement all abstract methods

service = PasskeyService(store=MyCredentialStore())
```

### Endpoints

| Path | Description |
|------|-------------|
| `passkey/register/options/` | Get WebAuthn registration challenge |
| `passkey/register/verify/` | Submit attestation response |
| `passkey/auth/options/` | Get WebAuthn auth challenge |
| `passkey/auth/verify/` | Submit assertion response |
| `passkey/credentials/` | List user's passkeys |
| `passkey/credentials/<id>/` | Delete a passkey |

### Supported Authenticators

- Platform: Face ID, Touch ID, Windows Hello
- Roaming: YubiKey, other FIDO2 security keys
- Cross-platform: Passkey sync (iCloud Keychain, Google Password Manager)

### Privacy

Biometric data never leaves the user's device. The server only stores:
- Credential ID (public)
- Public key (public)
- Sign count (replay prevention)

See `docs/WEBAUTHN_PASSKEY_DPIA.md` in the source repository for the full data protection impact assessment.
