# BlockAuth

Comprehensive Python authentication package bridging Web2 and Web3.

## What is BlockAuth?

BlockAuth provides a complete authentication toolkit for Django REST Framework applications:

- **JWT Authentication** — HS256, RS256, ES256 with custom claims
- **OAuth Integration** — Google, Facebook, LinkedIn
- **Web3 Wallet Auth** — Ethereum signature verification
- **Passwordless Login** — OTP-based authentication
- **TOTP/2FA** — Time-based one-time passwords with pluggable storage
- **WebAuthn/Passkeys** — FIDO2 (Face ID, Touch ID, Windows Hello)
- **KDF System** — Derive blockchain wallets from email/password
- **Step-Up Auth** — RFC 9470 receipt-based step-up authentication

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | Setup and configuration |
| [API Endpoints](API-Endpoints) | All available endpoints |
| [Authentication Flows](Authentication-Flows) | Visual sequence diagrams for every auth flow |
| [Wallet Models](Wallet-Models) | Linked (MetaMask) vs Derived (KDF) — trust and custody models |
| [Custom JWT Claims](Custom-JWT-Claims) | Extending JWT tokens |
| [KDF System](KDF-System) | Key derivation for wallets |
| [TOTP & Passkeys](TOTP-and-Passkeys) | Multi-factor authentication |
| [Step-Up Authentication](Step-Up-Authentication) | RFC 9470 receipts |
| [Triggers & Notifications](Triggers-and-Notifications) | Event hooks |
| [Security](Security) | Security standards and practices |
| [Releasing](Releasing) | Versioning and publishing |

## Architecture

```
blockauth/
├── jwt/          # JWT token management + custom claims
├── kdf/          # Key derivation (PBKDF2, Argon2)
├── totp/         # TOTP 2FA with pluggable storage
├── passkey/      # WebAuthn/FIDO2
├── stepup/       # Step-up auth receipts (Django-independent)
├── views/        # DRF API views
├── serializers/  # Request/response serializers
├── models/       # Django models (User, OTP)
└── utils/        # Config, validators, rate limiting, Web3
```

## Requirements

- Python >= 3.12
- Django >= 5.0, < 6.0
- Django REST Framework >= 3.14
