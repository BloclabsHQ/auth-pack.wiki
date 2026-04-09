> **[Full Documentation](https://bloclabshq.github.io/auth-pack/)**

# BlockAuth

A Python authentication package for Django REST Framework that bridges Web2 and Web3.

## The Problem

Most Web3 projects need authentication that works for two very different users:

1. **Crypto-native users** who already have MetaMask and want to sign in with their wallet
2. **Mainstream users** who expect email/password or Google login and have never heard of a private key

Building this yourself means stitching together JWT libraries, OAuth providers, Web3 signature verification, OTP delivery, rate limiting, and MFA -- each with its own security pitfalls. BlockAuth unifies all of these behind a single Django settings dict, a single set of endpoints, and a single JWT token format.

## What BlockAuth Does

BlockAuth is a **headless authentication API** -- it provides REST endpoints for every auth flow but zero UI. Your frontend (React, mobile, anything) calls the API and gets JWT tokens back.

```
 ┌──────────────────────────────────────────────────────────┐
 │                    YOUR APPLICATION                       │
 │                                                          │
 │  ┌─────────────┐    ┌───────────────┐    ┌────────────┐ │
 │  │  Frontend    │    │  BlockAuth    │    │  Your      │ │
 │  │  (React,     │───>│  (auth API)   │───>│  Business  │ │
 │  │   mobile)    │<───│              │    │  Logic     │ │
 │  │             │ JWT│              │ JWT│            │ │
 │  └─────────────┘    └───────────────┘    └────────────┘ │
 └──────────────────────────────────────────────────────────┘
```

### Six Ways to Authenticate, One Token Format

No matter how a user logs in, they get the same JWT access + refresh token pair:

| Method | How it works | Target user |
|--------|-------------|-------------|
| **Email/Password** | Classic signup with OTP verification | Everyone |
| **Passwordless OTP** | Email/SMS code, no password needed | Mobile-first users |
| **Wallet Signature** | MetaMask signs a message, BlockAuth verifies | Crypto-native users |
| **Passkeys/WebAuthn** | Face ID, Touch ID, YubiKey | Security-conscious users |
| **Social OAuth** | Google, Facebook, LinkedIn | Users who prefer social login |
| **KDF Wallet Derivation** | Derive an ETH wallet from email+password | Web2 users entering Web3 |

### The Web2-to-Web3 Bridge (KDF)

The key differentiator: BlockAuth can **derive a real Ethereum wallet** from a user's email and password using key derivation functions (PBKDF2 or Argon2). Users who sign up with email get a blockchain wallet automatically -- no MetaMask, no seed phrase, no crypto knowledge required.

This wallet is **dual-encrypted**: the user can decrypt with their password, and the platform can decrypt with a master key for recovery. See [Wallet Models](Wallet-Models) for the full trust and custody analysis.

### Extension Points

BlockAuth is designed to be pluggable. You inject your own logic at defined hooks:

| Extension | What you implement | Example |
|-----------|-------------------|---------|
| **Triggers** | `BaseTrigger.trigger(context)` | Create profile after signup, log analytics after login |
| **Notifications** | `BaseNotification.notify(method, event, context)` | Send OTP via SendGrid, Twilio, or push notification |
| **Custom JWT Claims** | `CustomClaimsProvider.get_custom_claims(user)` | Add `role`, `org_id`, `permissions` to every token |
| **TOTP Storage** | `ITOTP2FAStore` | Store TOTP secrets in Redis, DynamoDB, etc. |
| **Passkey Storage** | `ICredentialStore` | Store WebAuthn credentials in your preferred backend |

## What BlockAuth Does NOT Do

| BlockAuth handles | Your application handles |
|---|---|
| User registration and verification | Business logic and authorization |
| Password hashing, validation, reset | Email/SMS delivery (you implement `BaseNotification`) |
| JWT issuance, refresh, validation | User profiles, roles, permissions |
| Web3 signature verification | Smart contract interactions |
| Wallet derivation (KDF) | Transaction signing and broadcasting |
| Passkey registration and login | UI (forms, buttons, screens) |
| Social OAuth flows | OAuth provider setup (you provide client IDs) |
| OTP generation and validation | OTP delivery mechanism |
| Rate limiting and throttling | Application-level authorization |

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Setup, configuration, all settings |
| [Architecture](Architecture) | How the pieces connect -- feature flags, JWT pipeline, extension points |
| [API Endpoints](API-Endpoints) | Complete endpoint reference |
| [Authentication Flows](Authentication-Flows) | Visual sequence diagrams for every auth flow |
| [Wallet Models](Wallet-Models) | Linked wallet (MetaMask) vs Derived wallet (KDF) -- trust and custody |
| [Custom JWT Claims](Custom-JWT-Claims) | Extending JWT tokens with custom data |
| [KDF System](KDF-System) | Key derivation for blockchain wallets |
| [TOTP & Passkeys](TOTP-and-Passkeys) | Multi-factor authentication |
| [Step-Up Authentication](Step-Up-Authentication) | RFC 9470 receipt-based step-up for sensitive operations |
| [Triggers & Notifications](Triggers-and-Notifications) | Event hooks and notification delivery |
| [Security](Security) | Security standards and practices |
| [Releasing](Releasing) | Versioning and publishing |

## Requirements

- Python >= 3.12
- Django >= 5.0, < 6.0
- Django REST Framework >= 3.14

## Quick Start

```bash
uv add "blockauth @ https://github.com/BloclabsHQ/auth-pack/releases/download/v0.4.0/blockauth-0.4.0-py3-none-any.whl"
```

```python
# settings.py
INSTALLED_APPS = ["blockauth", "rest_framework"]

BLOCK_AUTH_SETTINGS = {
    "ALGORITHM": "HS256",
    "BLOCK_AUTH_USER_MODEL": "myapp.User",
    "FEATURES": {
        "SIGNUP": True,
        "BASIC_LOGIN": True,
        "WALLET_LOGIN": True,
        # ... enable what you need, disable the rest
    },
}
```

```python
# urls.py
urlpatterns = [
    path("auth/", include("blockauth.urls")),
]
```

See [Installation](Installation) for the full configuration reference.
