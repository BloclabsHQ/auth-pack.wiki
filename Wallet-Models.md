# Wallet Models — Linked vs Derived

BlockAuth supports two fundamentally different wallet models with very different trust assumptions. Understanding this distinction is critical for anyone integrating or using BlockAuth.

## The Two Models at a Glance

| | Linked Wallet (MetaMask Login) | Derived Wallet (KDF) |
|---|---|---|
| **How it works** | User proves ownership by signing a message | Platform derives a wallet from email + password |
| **Who creates the wallet** | User (externally, before BlockAuth) | BlockAuth KDF system |
| **Who holds the private key** | Only the user | User (encrypted) + Platform (encrypted) |
| **Custody model** | Self-custodial | Hybrid / platform-custodial |
| **Platform access to funds** | None | Platform can decrypt with master key |
| **Endpoint** | `POST /auth/login/wallet/` | KDF API (`KDFManager.create_wallet()`) |
| **Requires MetaMask/wallet** | Yes | No |
| **Target user** | Crypto-native users | Web2 users new to blockchain |

---

## Model A: Linked Wallet (Signature Verification)

### What happens when a user "connects" MetaMask

When a user logs in with their wallet, **they never share their private key**. The entire flow is a cryptographic proof of ownership:

```
User's MetaMask                    BlockAuth Server
     |                                |
     |  Frontend requests a challenge |
     |  message to sign:              |
     |  {                             |
     |    "body": "Sign in to MyApp", |
     |    "nonce": "a1b2c3d4-...",    |
     |    "timestamp": 1712345678     |
     |  }                             |
     |                                |
     |  User sees MetaMask popup:     |
     |  "Sign in to MyApp"            |
     |  [Sign] [Reject]               |
     |         |                      |
     |  User clicks Sign              |
     |  MetaMask signs message        |
     |  using private key             |
     |  (key never leaves device)     |
     |         |                      |
     |  Send: address + message +     |
     |  signature (NOT private key)   |
     |  -------------------------------->
     |                                |  1. Parse JSON message
     |                                |  2. Validate timestamp (< 5 min)
     |                                |  3. Check nonce not reused
     |                                |  4. Recover signer from signature
     |                                |  5. Compare recovered == claimed
     |                                |     (timing-safe comparison)
     |                                |  6. Consume nonce
     |                                |  7. Issue JWT tokens
     |  <--- {access, refresh} -------|
```

### What BlockAuth stores

For a linked wallet user, the **only thing stored** is:

```python
# From wallet_serializers.py
user = _User.objects.create(
    wallet_address=wallet_address,  # Public address only
    is_verified=False
)
```

That's it. The public wallet address. This is equivalent to storing someone's home address -- it tells you where they live but doesn't give you a key to the front door.

### Security properties

- **No private key exposure**: The private key never leaves the user's device. BlockAuth receives a signature (proof), not a key.
- **Replay protection**: Each signature requires a fresh nonce + timestamp. Used nonces are cached and rejected. Messages expire after 5 minutes (configurable via `WALLET_MESSAGE_TTL`).
- **Timing-safe comparison**: Address matching uses `hmac.compare_digest()` to prevent timing attacks.
- **No spending ability**: The platform cannot move funds, approve contracts, or take any on-chain action with the user's wallet. It only knows the address.

### Analogy

> Signing a message with MetaMask is like showing your passport at a hotel. The hotel checks your identity and lets you in, but they don't get a copy of your passport or the ability to travel as you.

---

## Model B: Derived Wallet (KDF System)

### What happens when a Web2 user gets a wallet

When a user signs up with email/password and the platform wants to give them a blockchain wallet:

```
                    email + password + salt
                           |
                    KDF (PBKDF2 or Argon2)
                           |
                    deterministic private key
                           |
                    derive ETH address
                           |
              +------------+------------+
              |                         |
         Encrypt with             Encrypt with
         user's password          platform master key
              |                         |
              v                         v
         user_encrypted_key       platform_encrypted_key
              |                         |
              +------------+------------+
                           |
                     Store in database
```

### What BlockAuth stores

For a KDF-derived wallet, the database holds:

```python
{
    "wallet_address": "0xAbC...",          # Public address
    "user_encrypted_key": "encrypted...",   # Private key encrypted with user password
    "platform_encrypted_key": "encrypted...",  # Private key encrypted with platform key
    "user_salt": "unique-per-wallet-salt"   # Salt used in derivation
}
```

### Who can access the private key

| Actor | Can decrypt? | How | When |
|---|---|---|---|
| **User** | Yes | With their email + password | Normal operations |
| **Platform** | Yes | With the platform master key | Recovery, compliance, support |
| **Attacker (DB breach only)** | No | Would need user password OR platform master key | N/A |
| **Attacker (DB + platform key)** | Yes | Platform key decrypts directly | Full compromise scenario |

### Custody model

This is **hybrid custody** (sometimes called "semi-custodial"):

```
 Self-Custodial          Hybrid (BlockAuth KDF)         Full Custodial
 (MetaMask)              (Email-derived wallets)         (Coinbase)
      |                         |                            |
 Only user has           User + Platform                 Only platform
 the key                 both have the key               has the key
      |                         |                            |
 User loses key =        User loses password =           Platform decides
 funds gone forever      platform can recover            everything
```

### Security properties

- **Deterministic**: Same email + password + salt always produces the same wallet. No randomness means the wallet can be re-derived.
- **Dual encryption**: Both the user and platform can independently decrypt the private key.
- **Salt isolation**: Each wallet uses a unique salt, so multiple wallets for the same user produce different keys.
- **Memory safety**: Private keys are cleared from memory after encryption.
- **Recovery**: If a user forgets their password, the platform can still access the wallet via the platform master key.

### Analogy

> The KDF wallet is like a safety deposit box with two keys. The user has one key (their password), and the bank has another (the platform master key). Either key can open the box independently.

---

## When to Use Which Model

### Use Linked Wallet (Model A) when:
- Your users are crypto-native and already have wallets
- You want zero custody responsibility
- You're building a DeFi or NFT platform where users bring their own wallets
- You need the user to sign on-chain transactions directly

### Use Derived Wallet (Model B / KDF) when:
- Your users are new to crypto and don't have wallets
- You need platform-level recovery for compliance
- You're building a platform where users don't need to interact with blockchain directly
- You want to abstract away wallet complexity

### Use Both when:
- You want to serve both audiences
- Crypto-native users link their MetaMask
- New users get a derived wallet automatically
- Both types of users get the same JWT tokens and app experience

---

## How They Converge

Regardless of which model brings the user in, **the output is the same**: a JWT access + refresh token pair. The rest of your application doesn't need to know how the user authenticated.

```
 MetaMask User              Email/Password User
      |                           |
 POST /login/wallet/         POST /signup/ + KDF
      |                           |
      v                           v
 Signature verified          Wallet derived
      |                           |
      +----------+----------------+
                 |
            JWT Issued
          {access, refresh}
                 |
            Same app experience
            Same API access
            Same user model
```

A wallet user can also add an email later (`POST /wallet/email/add/`), and an email user can have a KDF wallet -- so the two models can coexist on a single user account.
