# KDF System

The Key Derivation Function system enables Web2 users to have blockchain wallets without managing private keys. It deterministically derives Ethereum wallets from email + password.

> **Important:** KDF-derived wallets use a hybrid custody model where both the user and platform can access the private key. This is fundamentally different from "linking" an existing MetaMask wallet (which is self-custodial). See [Wallet Models](Wallet-Models) for the full trust and custody analysis.

## Services

All KDF services are in `blockauth.kdf.services`:

| Class | Algorithm | Use Case |
|-------|-----------|----------|
| `PBKDF2Service` | PBKDF2-HMAC-SHA256 | Default, widely supported |
| `Argon2Service` | Argon2id | Memory-hard, most secure |
| `KeyDerivationService` | Configurable | Full wallet derivation pipeline |
| `PasswordlessKDFService` | Platform-key based | Wallets for passwordless users |
| `KeyEncryptionService` | AES-256-GCM | Encrypt/decrypt private keys |
| `KDFManager` | Dual encryption | User key + platform key |
| `MultipleWalletService` | Multi-wallet | Multiple wallets per user |

## Basic Usage

```python
from blockauth.kdf.services import PBKDF2Service

service = PBKDF2Service(iterations=100000)
private_key = service.derive_key(email="user@example.com", password=user_password, salt=user_salt)
# Returns: "0x..." hex-encoded private key
```

## Full Wallet Derivation

```python
from blockauth.kdf.services import KeyDerivationService

kds = KeyDerivationService()

# Derive private key
private_key = kds.derive_private_key(email, password, salt)

# Get wallet address
address = kds.get_wallet_address(email, password, salt)

# Verify password produces expected address (timing-safe)
is_valid = kds.verify_password(email, password, salt, expected_address)
```

## Dual Encryption (KDFManager)

```python
from blockauth.kdf.services import KDFManager

manager = KDFManager(
    master_encryption_key="0x...",
    platform_master_salt="platform-salt"
)

# Create wallet with dual encryption
result = manager.create_wallet(email, password)
# result contains: wallet_address, encrypted keys (user + platform)

# Platform can recover any wallet
private_key = manager.decrypt_with_platform_key(result['platform_encrypted_key'])
```

## Security

- All comparisons use `hmac.compare_digest()` (timing-safe)
- Private keys are cleared from memory after use
- Salt minimum: 16 bytes
- PBKDF2 iterations: configurable (default 100,000)
- Dual encryption: user cannot be locked out, platform can recover
