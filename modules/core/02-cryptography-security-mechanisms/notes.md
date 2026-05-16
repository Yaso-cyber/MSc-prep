# Core Module 2: Introduction to Cryptography and Security Mechanisms 🔐

> **Beginner note:** Cryptography is the science of keeping secrets. It's the foundation of almost everything secure on the internet — from your banking app to WhatsApp messages. You don't need to be a mathematician, but you do need to understand *what* the maths achieves and *why* it matters.

---

## Table of Contents
1. [What is Cryptography?](#1-what-is-cryptography)
2. [Symmetric Encryption](#2-symmetric-encryption)
3. [Asymmetric Encryption (Public Key Cryptography)](#3-asymmetric-encryption-public-key-cryptography)
4. [Hash Functions](#4-hash-functions)
5. [Digital Signatures](#5-digital-signatures)
6. [Public Key Infrastructure (PKI)](#6-public-key-infrastructure-pki)
7. [TLS and HTTPS](#7-tls-and-https)
8. [Key Management](#8-key-management)
9. [Common Cryptographic Attacks](#9-common-cryptographic-attacks)
10. [Quantum Computing and Post-Quantum Cryptography](#10-quantum-computing-and-post-quantum-cryptography)

---

## 1. What is Cryptography?

**Cryptography** is the practice of transforming information so that only authorised parties can read it. It provides four core security services:

| Service | What It Means | Example |
|---------|--------------|---------|
| **Confidentiality** | Only authorised parties can read the data | Encrypted messages |
| **Integrity** | Data hasn't been altered in transit | Hash verification |
| **Authentication** | Verifying who you're talking to | Digital certificates |
| **Non-repudiation** | Proof that someone sent a message (they can't deny it) | Digital signatures |

Remember these as **CIA + NR** (or think of them when designing any security system).

### Key Terms
- **Plaintext:** The original, readable data
- **Ciphertext:** The encrypted, unreadable form
- **Encryption:** Converting plaintext to ciphertext
- **Decryption:** Converting ciphertext back to plaintext
- **Key:** The secret value used to encrypt/decrypt
- **Algorithm (cipher):** The mathematical procedure used

### Kerckhoffs's Principle
> *"A system should be secure even if everything about the system, except the key, is public knowledge."*

This means: **the security of a cryptosystem should rest in the key, not in keeping the algorithm secret.** All modern cryptographic algorithms are public and widely scrutinised — their security comes from the mathematical hardness of breaking them without the key.

---

## 2. Symmetric Encryption

In **symmetric encryption**, the same key is used for both encryption and decryption.

```
Alice encrypts with key K → Ciphertext → Bob decrypts with same key K
```

**Advantage:** Very fast — suitable for encrypting large amounts of data.  
**Disadvantage:** Key distribution problem — how do Alice and Bob securely share the key in the first place?

### Stream Ciphers vs. Block Ciphers

**Stream ciphers** encrypt data bit-by-bit (or byte-by-byte) continuously.
- Generates a pseudorandom keystream and XORs it with plaintext
- Fast, good for real-time communication
- Example: RC4 (now broken), ChaCha20

**Block ciphers** encrypt data in fixed-size chunks (blocks), typically 128 bits.
- More common in practice
- Examples: AES, DES, 3DES

### AES (Advanced Encryption Standard)
AES is the current gold standard for symmetric encryption, adopted by NIST in 2001.

| Key Size | Security Level | Use Case |
|----------|---------------|---------|
| AES-128 | Strong | General purpose |
| AES-192 | Stronger | Government (classified) |
| AES-256 | Strongest | Top-secret, long-term data |

AES is used in: HTTPS, Wi-Fi (WPA2/WPA3), disk encryption (BitLocker, FileVault), VPNs.

### Block Cipher Modes of Operation
A block cipher alone just encrypts one block. *Modes* define how multiple blocks are chained together.

| Mode | Name | How It Works | Issue |
|------|------|-------------|-------|
| **ECB** | Electronic Codebook | Each block encrypted independently | Same plaintext → same ciphertext. Reveals patterns. **Never use.** |
| **CBC** | Cipher Block Chaining | Each block XORed with previous ciphertext before encryption | Secure if IV is random. Sequential (can't parallelise). |
| **CTR** | Counter Mode | Turns block cipher into stream cipher | Parallelisable, fast. IV/nonce must never repeat. |
| **GCM** | Galois/Counter Mode | CTR + built-in authentication tag | Best choice for most uses — provides confidentiality AND integrity. |

> **Remember:** ECB is the textbook "bad" example — never use it in real systems.

### DES and 3DES (Historical)
- **DES** (Data Encryption Standard, 1977): 56-bit key — now completely broken (brute-forceable in hours)
- **3DES** (Triple DES): Applies DES three times for 112-bit effective security. Slow and being phased out. Avoid in new systems.

---

## 3. Asymmetric Encryption (Public Key Cryptography)

In **asymmetric encryption**, two mathematically linked keys are used: a **public key** and a **private key**.

- **Public key:** Can be shared with anyone — used to *encrypt* data or *verify* signatures
- **Private key:** Must be kept secret — used to *decrypt* data or *create* signatures

```
Anyone can encrypt with Alice's PUBLIC KEY
Only Alice can decrypt with her PRIVATE KEY
```

This solves the key distribution problem! You can publish your public key openly.

### RSA (Rivest-Shamir-Adleman)
The most widely used asymmetric algorithm.

**Security basis:** The difficulty of **factoring large numbers** into their prime components. Easy to multiply two large primes; computationally infeasible to reverse with large numbers.

- Typical key sizes: **2048-bit** (minimum modern), **4096-bit** (high security)
- Used for: Key exchange, digital signatures, certificate signing
- Much slower than symmetric encryption — typically used to encrypt a *session key*, not bulk data

### Elliptic Curve Cryptography (ECC)
Based on the mathematics of points on an elliptic curve. Provides equivalent security to RSA with much shorter keys.

| Security Level | RSA Key | ECC Key |
|--------------|---------|---------|
| 112 bits | 2048-bit | 224-bit |
| 128 bits | 3072-bit | 256-bit |
| 192 bits | 7680-bit | 384-bit |

Shorter keys = faster operations and less data to transmit. Increasingly preferred over RSA, especially for TLS.

### Diffie-Hellman Key Exchange
A protocol allowing two parties to establish a shared secret over an insecure channel, without ever transmitting the secret itself.

**Analogy:** Paint mixing. Alice and Bob each have a private colour (private key). They publicly share a common base colour. Each mixes their private colour with the base. They exchange the results. Each then mixes their private colour with the other's result. Both end up with the same final mixed colour — without ever revealing their private colour.

**ECDH (Elliptic Curve Diffie-Hellman):** More efficient version using ECC. Widely used in TLS.

**Perfect Forward Secrecy (PFS):** Using ephemeral (temporary, per-session) DH keys so that even if a long-term private key is compromised later, past recorded sessions cannot be decrypted.

### Hybrid Encryption
In practice, asymmetric encryption is used to exchange a symmetric session key, then symmetric encryption is used for bulk data transfer.

```
1. Alice generates random AES key (session key)
2. Alice encrypts AES key with Bob's RSA public key
3. Alice sends encrypted AES key to Bob
4. Bob decrypts with his RSA private key → gets AES key
5. Both use AES key for fast bulk data encryption
```

This is exactly what HTTPS does.

---

## 4. Hash Functions

A **hash function** takes an input of any size and produces a fixed-size output (the **hash** or **digest**). It's a one-way operation — you can't reverse it.

```
"Hello World" → SHA-256 → a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e
```

### Properties of Secure Hash Functions

| Property | Meaning |
|----------|---------|
| **Deterministic** | Same input always produces same output |
| **Fixed output size** | SHA-256 always gives 256 bits regardless of input size |
| **One-way (Pre-image resistance)** | Cannot compute input from output |
| **Collision resistance** | Computationally infeasible to find two inputs with same hash |
| **Avalanche effect** | Tiny input change → completely different hash |

### Common Hash Algorithms

| Algorithm | Output Size | Status |
|-----------|------------|--------|
| **MD5** | 128 bits | Broken — collisions found. Only for non-security uses (checksums) |
| **SHA-1** | 160 bits | Broken — don't use for security |
| **SHA-256** | 256 bits | ✅ Secure — widely used |
| **SHA-384** | 384 bits | ✅ Secure |
| **SHA-512** | 512 bits | ✅ Secure |
| **SHA-3** | Variable | ✅ Secure — newer NIST standard |
| **BLAKE2/BLAKE3** | Variable | ✅ Fast and secure |

### Uses of Hash Functions

1. **Password storage:** Store hash of password, not the password itself. On login, hash the input and compare.
2. **File integrity:** Hash a file before and after transmission. Matching hashes = file wasn't altered.
3. **Digital signatures:** Sign the hash of a document (faster than signing the whole document)
4. **Blockchain:** Each block contains the hash of the previous block — tamper with one block and all subsequent hashes change.
5. **HMAC:** Hash-based Message Authentication Code — uses a secret key + hash function to verify both integrity and authenticity.

### Password Hashing (Important!)
Regular hash functions are *too fast* for password storage — attackers can try billions of passwords per second.

**Slow password hashing algorithms** are designed to be computationally expensive:
- **bcrypt** — most widely deployed, includes a work factor (cost parameter)
- **scrypt** — memory-hard, resists GPU and ASIC attacks
- **Argon2** — winner of the Password Hashing Competition (PHC), current recommendation

**Salting:** A random value (salt) added to each password before hashing. Stored alongside the hash. Prevents:
- Rainbow table attacks (pre-computed hash tables)
- Identical passwords having identical hashes

```
Hash = slow_hash(password + salt)
Store: (salt, hash)
Verify: slow_hash(input + stored_salt) == stored_hash?
```

---

## 5. Digital Signatures

A **digital signature** provides:
- **Authentication** — confirms who signed it
- **Integrity** — confirms the document wasn't altered
- **Non-repudiation** — the signer can't deny having signed it

### How Digital Signatures Work

**Signing (Alice signs a document):**
```
1. Alice hashes the document → digest
2. Alice encrypts the digest with her PRIVATE key → signature
3. Alice sends: document + signature
```

**Verification (Bob verifies):**
```
1. Bob hashes the received document → digest1
2. Bob decrypts the signature with Alice's PUBLIC key → digest2
3. If digest1 == digest2: signature is valid ✅
   If different: document was tampered with or signature is fake ❌
```

> **Key insight:** Alice signs with her *private* key (only she has it — proves it was her). Bob verifies with her *public* key (anyone can verify).

This is the *opposite* of encryption (where Bob encrypts with Alice's public key, and Alice decrypts with her private key).

### Common Digital Signature Algorithms
- **RSA-PKCS#1:** Widely used, based on RSA
- **ECDSA (Elliptic Curve Digital Signature Algorithm):** Smaller signatures, faster — used in TLS and Bitcoin
- **EdDSA (Ed25519):** Modern, fast, highly secure — increasingly preferred

---

## 6. Public Key Infrastructure (PKI)

Asymmetric encryption requires you to trust that a public key genuinely belongs to who you think it does. What if an attacker substitutes their own public key?

**PKI** is the system of policies, procedures, and technology that manages digital certificates to establish trust in public keys.

### Digital Certificates
A **digital certificate** (X.509) binds a public key to an identity, signed by a trusted authority.

**What a certificate contains:**
- Subject's identity (domain name, organisation)
- Subject's public key
- Issuer (Certificate Authority) identity
- Validity period (from/to dates)
- Digital signature of the CA (proving the CA vouches for this binding)

### Certificate Authorities (CAs)
A **Certificate Authority (CA)** is a trusted organisation that issues and signs digital certificates after verifying the applicant's identity.

**Types of CA:**
- **Root CA:** Top of the hierarchy. Self-signed. Pre-installed in your browser/OS. (e.g. DigiCert, Let's Encrypt, GlobalSign)
- **Intermediate CA:** Signed by a Root CA. Issues certificates to end entities. Limits exposure of the Root CA's private key.

### Chain of Trust
```
Root CA (self-signed, trusted by browser)
  └── Intermediate CA (signed by Root CA)
        └── End-Entity Certificate (your bank's website cert)
```

When your browser connects to a website, it verifies the certificate chain up to a trusted Root CA in its store.

### Certificate Revocation
What if a private key is stolen? The certificate must be revoked before it expires.

- **CRL (Certificate Revocation List):** A list published by the CA of revoked certificates. Clients download and check.
- **OCSP (Online Certificate Status Protocol):** Real-time check with the CA's server about a specific certificate's status.
- **OCSP Stapling:** The server includes a recent CA-signed OCSP response with its TLS handshake — faster and more private.

---

## 7. TLS and HTTPS

**TLS (Transport Layer Security)** is the cryptographic protocol that secures HTTPS connections. It's what puts the padlock in your browser.

### What TLS Provides
- **Confidentiality:** Traffic is encrypted
- **Integrity:** MAC/HMAC ensures data hasn't been altered
- **Authentication:** Server's identity verified via certificate

### TLS Handshake (Simplified – TLS 1.3)
```
Client                              Server
  |--- ClientHello (cipher suites, TLS version) --->
  |<-- ServerHello (chosen cipher, certificate) ---
  |     [Client verifies certificate against trusted CAs]
  |--- Key Exchange (ECDH) ----------------------->
  |<-- Key Exchange (ECDH) ----------------------
  |     [Both derive same session keys]
  |--- Finished (encrypted) --------------------->
  |<-- Finished (encrypted) --------------------
  |     [Encrypted data transfer begins]
```

### TLS Versions

| Version | Status | Notes |
|---------|--------|-------|
| SSL 2.0/3.0 | Broken | Never use |
| TLS 1.0 | Deprecated | Vulnerable to POODLE, BEAST |
| TLS 1.1 | Deprecated | Only marginally better |
| TLS 1.2 | Still acceptable | Widely used |
| **TLS 1.3** | **Best** | Faster handshake, removed weak options, mandatory PFS |

**TLS 1.3 improvements:**
- Removed support for weak ciphers (RC4, DES, MD5, SHA-1)
- 1-RTT handshake (faster than 1.2's 2-RTT)
- **Mandatory Perfect Forward Secrecy** (all session keys are ephemeral)

### Certificate Transparency (CT)
All publicly-trusted TLS certificates must be logged in public CT logs. Allows monitoring for mis-issued certificates (e.g. a CA issues a rogue certificate for your domain).

---

## 8. Key Management

Cryptography is only as strong as the protection of its keys. Poor key management is one of the most common real-world cryptographic failures.

### Key Lifecycle
1. **Generation** — use a strong random number generator (CSPRNG)
2. **Distribution** — share securely (e.g. out-of-band, via asymmetric encryption)
3. **Storage** — protect at rest (hardware security modules, key vaults)
4. **Usage** — apply access controls; audit usage
5. **Rotation** — regularly replace keys; rotate more frequently for high-risk uses
6. **Revocation** — invalidate compromised keys immediately
7. **Destruction** — securely delete expired keys (overwrite, physical destruction for hardware)

### Hardware Security Modules (HSMs)
Dedicated physical devices that securely store cryptographic keys and perform cryptographic operations. Keys never leave the HSM in plaintext.

Used by: CAs, banks, payment processors, governments.

Cloud equivalents: AWS CloudHSM, Azure Dedicated HSM.

### Key Derivation Functions (KDFs)
Used to derive multiple keys from a single master secret.
- **HKDF (HMAC-based KDF):** Used in TLS to derive session keys from the shared secret
- **PBKDF2:** Derives encryption keys from passwords (slow, iterated — though Argon2 is now preferred)

---

## 9. Common Cryptographic Attacks

### 9.1 Brute Force
Try every possible key until the correct one is found. Defence: use long enough keys (128-bit symmetric = 2^128 attempts — computationally infeasible today).

### 9.2 Birthday Attack
Exploits the **birthday paradox** to find collisions in hash functions. With n-bit hash output, a collision can be found in approximately 2^(n/2) attempts (not 2^n). This is why MD5 (128-bit) is broken with only ~2^64 work.

### 9.3 Frequency Analysis
Classical attack on substitution ciphers. Some letters (e.g. 'e') appear more frequently in English text — look for corresponding high-frequency ciphertext letters. Modern ciphers (AES) are designed to completely prevent this.

### 9.4 Meet-in-the-Middle Attack
Attacks systems that apply two separate encryptions. Instead of brute-forcing 2^(2k) combinations, precompute a table of half-results and meet from both sides — only 2^k space and time. This is why double DES (2-DES) with 112-bit keys only provides ~57 bits of security.

### 9.5 Padding Oracle Attack
Exploits error messages from block cipher CBC mode decryption to decrypt ciphertext without knowing the key. Applicable to TLS (POODLE attack). Defence: use authenticated encryption (AES-GCM) — integrity check happens before decryption.

### 9.6 Timing Attacks (Side-Channel Attacks)
Measure how long cryptographic operations take to infer secret information. For example, a password comparison that short-circuits when it finds a mismatch leaks information via timing. Defence: constant-time comparison functions.

### 9.7 Downgrade Attacks
Force a connection to use a weaker, vulnerable protocol or cipher suite (e.g. forcing TLS 1.0 or RC4). Defence: disable support for weak versions; use TLS 1.3 only where possible; HSTS.

### 9.8 Key Reuse
Never use the same key for multiple purposes, or the same IV/nonce with a stream cipher. Reusing a stream cipher key can completely break confidentiality.

---

## 10. Quantum Computing and Post-Quantum Cryptography

### The Quantum Threat
Quantum computers exploit quantum mechanical phenomena to solve certain problems exponentially faster than classical computers.

**Shor's Algorithm:** Can factor large integers and solve discrete logarithm problems in polynomial time — this **breaks RSA and ECC** (all current asymmetric cryptography).

**Grover's Algorithm:** Provides a quadratic speedup for searching. Effectively halves the bit security of symmetric encryption and hashes. Fix: double the key/hash size.

| Algorithm | Current Security | With Quantum Computer |
|-----------|-----------------|----------------------|
| RSA-2048 | ~112 bits | 0 bits (broken by Shor's) |
| ECC-256 | ~128 bits | 0 bits (broken by Shor's) |
| AES-128 | 128 bits | ~64 bits (Grover's) — switch to AES-256 |
| AES-256 | 256 bits | ~128 bits — still secure |
| SHA-256 | 256 bits | ~128 bits — still secure |

### Post-Quantum Cryptography (PQC)
New algorithms designed to resist quantum attacks, based on mathematical problems believed to be hard even for quantum computers.

**NIST PQC Standardisation (2024 standards):**
- **CRYSTALS-Kyber (ML-KEM):** Key encapsulation mechanism — for secure key exchange
- **CRYSTALS-Dilithium (ML-DSA):** Digital signatures
- **FALCON:** Digital signatures
- **SPHINCS+ (SLH-DSA):** Hash-based digital signatures

These are being progressively adopted — expect to see them in TLS and other protocols within this decade.

---

## 📌 Key Terms Glossary

| Term | Definition |
|------|-----------|
| **Cipher** | An algorithm for encryption/decryption |
| **Key** | Secret value used in a cryptographic algorithm |
| **CSPRNG** | Cryptographically Secure Pseudo-Random Number Generator |
| **IV (Initialisation Vector)** | Random value used to initialise block cipher modes |
| **Nonce** | A number used only once; prevents replay attacks |
| **Salt** | Random value added to passwords before hashing |
| **MAC** | Message Authentication Code — proves integrity and authenticity |
| **HMAC** | Hash-based MAC — uses a hash function and secret key |
| **Certificate** | A signed document binding a public key to an identity |
| **CA** | Certificate Authority — trusted issuer of certificates |
| **PFS** | Perfect Forward Secrecy — past sessions safe if key later compromised |
| **HSM** | Hardware Security Module — physical device for key storage |

---

## 🔁 Summary

- **Symmetric encryption** (AES): fast, same key both sides. **Key distribution** is the challenge.
- **Asymmetric encryption** (RSA, ECC): two-key system. Solves key distribution. Slow — used to exchange symmetric keys.
- **Hash functions** (SHA-256): one-way, fixed-size output. Used for integrity and password storage.
- **Digital signatures**: authenticate + prove integrity. Sign with private key, verify with public key.
- **PKI & certificates**: create a chain of trust for public keys, verified by Certificate Authorities.
- **TLS 1.3**: the protocol securing HTTPS. Combines DH key exchange, AES, HMAC.
- **Post-quantum cryptography**: preparing for the day quantum computers threaten current algorithms.

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Module 3: Computer Security →](../03-computer-security/notes.md)
