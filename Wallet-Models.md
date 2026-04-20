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

## Model A: Linked Wallet (SIWE / EIP-4361)

### What happens when a user "connects" MetaMask

When a user logs in with their wallet, **they never share their private key**. Auth-pack uses [EIP-4361 (Sign-In with Ethereum)](https://eips.ethereum.org/EIPS/eip-4361) — a two-round-trip flow where the **server owns the entire signed plaintext**:

```
User's MetaMask       Frontend              BlockAuth Server
     |                   |                        |
     |                   |  POST /login/wallet/   |
     |                   |  challenge/            |
     |                   |  {address}             |
     |                   |----------------------->|
     |                   |                        |  Server mints:
     |                   |                        |    nonce (32 hex chars)
     |                   |                        |    SIWE plaintext
     |                   |                        |    (domain, uri, chain_id,
     |                   |                        |     issued_at, expires_at)
     |                   |<-- {message, nonce,    |
     |                   |    domain, ...}--------|
     |                   |                        |
     |  Sign message     |                        |
     |  verbatim (wallet |                        |
     |  shows SIWE      |                        |
     |  prompt)          |                        |
     |<------------------|                        |
     |  signature ------>|                        |
     |                   |  POST /login/wallet/   |
     |                   |  {wallet_address,      |
     |                   |   message, signature}  |
     |                   |----------------------->|
     |                   |                        |  1. Parse SIWE plaintext
     |                   |                        |  2. address matches
     |                   |                        |  3. domain in allow-list
     |                   |                        |  4. URI host == domain (#117)
     |                   |                        |  5. timestamps (notBefore/exp)
     |                   |                        |  6. SELECT ... FOR UPDATE
     |                   |                        |     on nonce row
     |                   |                        |  7. low-s malleability check
     |                   |                        |  8. recover signer ==
     |                   |                        |     claimed address
     |                   |                        |  9. mark nonce consumed
     |                   |                        |  10. find/create user
     |                   |                        |  11. issue JWT tokens
     |                   |<-- {access, refresh,   |
     |                   |    user} --------------|
```

### What BlockAuth stores

For a linked wallet user, the **only thing stored on the user model** is:

```python
user = _User.objects.create(
    wallet_address=wallet_address,  # Public address only (0x-prefixed, lowercased)
    is_verified=False,              # email=None until they add one
)
```

That's it on the user row. A short-lived `WalletLoginNonce` row also exists during the challenge → login window (5 min default); it is consumed on successful login and reaped by the `prune_wallet_nonces` management command after that.

Storing a public wallet address is equivalent to storing someone's home address — it tells you where they live but doesn't give you a key to the front door.

### Security properties

- **No private key exposure**: The private key never leaves the user's device. BlockAuth receives a signature (proof), not a key.
- **Server-controlled plaintext**: The nonce, timestamps, domain, URI, and chain_id are all chosen by the server. The client cannot pick any field that goes into the signed bytes.
- **Single-use nonces**: Consumed atomically under `SELECT ... FOR UPDATE`. Two concurrent requests with the same signature cannot both win.
- **Strict domain binding**: `WALLET_LOGIN_EXPECTED_DOMAINS` is an allow-list with **no wildcards, no subdomain leniency**. The URI host must match the domain (item 11 of the hardening list, issue #117) so phishing domains whose URI points at a different host cannot pass the allow-list.
- **Low-s malleability bound**: Signatures with `s > secp256k1_n / 2` are rejected as `malleable_signature`.
- **No spending ability**: The platform cannot move funds, approve contracts, or take any on-chain action with the user's wallet. It only knows the address.

See [[Security]] for the full list of 11 hardening items shipped with the SIWE port, and [[Authentication Flows]] Flow 4 for the complete flow + error-code table.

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
