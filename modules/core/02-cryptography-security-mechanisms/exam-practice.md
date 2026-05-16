# 📝 Cryptography – Practice Exam

> Allow approximately 2 hours for the full paper. Attempt each question before reading the model answer.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain the concept of hybrid encryption. Why is it used instead of either purely symmetric or purely asymmetric encryption? Illustrate your answer with a step-by-step example.

<details>
<summary>📋 Model Answer</summary>

**Hybrid encryption** combines asymmetric and symmetric encryption to gain the advantages of both. (1 mark)

**Why not purely symmetric?**
Symmetric encryption (e.g. AES) is fast and efficient for large data, but both parties must share the same secret key in advance. Securely distributing this key over an untrusted network is the core key distribution problem. (1.5 marks)

**Why not purely asymmetric?**
Asymmetric encryption (e.g. RSA) solves key distribution but is orders of magnitude slower than symmetric encryption. Encrypting a large file with RSA is impractical. (1.5 marks)

**How hybrid encryption works — step by step:**
1. Alice generates a random, temporary **session key** (e.g. 256-bit AES key)
2. Alice encrypts the session key using **Bob's RSA/ECC public key** (fast operation — small data)
3. Alice sends the encrypted session key to Bob
4. Bob **decrypts the session key** using his RSA/ECC private key
5. Alice encrypts the actual data (e.g. the full message/file) using **AES with the session key**
6. Both parties now have the session key and can communicate using fast AES encryption

This is exactly how TLS/HTTPS works: asymmetric cryptography securely exchanges the symmetric session key, then AES-GCM handles bulk data transfer. (4 marks)

</details>

---

### Q2 (6 marks)
An organisation stores user passwords as MD5 hashes without salting. Describe two specific attacks an attacker could use against this password database, explaining how each attack works, and propose more secure alternatives.

<details>
<summary>📋 Model Answer</summary>

**Attack 1: Rainbow Table Attack** (2 marks)
A rainbow table is a pre-computed lookup table mapping common passwords to their MD5 hashes. An attacker who steals the database simply looks up each hash in the table to find the original password. This is fast and requires no computation beyond the initial table construction. MD5 without salting means identical passwords produce identical hashes, and pre-computed tables are readily available online for millions of common passwords.

**Attack 2: Dictionary/Brute Force Attack** (2 marks)
MD5 is designed to be computationally fast. Modern GPUs can compute billions of MD5 hashes per second, allowing attackers to try millions of password candidates rapidly. A dictionary attack uses a list of common passwords and variations; a brute force attack tries all possible combinations up to a given length. Without salting, cracking one password also cracks every other account with the same password.

**Secure Alternatives** (2 marks)
- Use a **slow, purposefully expensive password hashing algorithm** such as **Argon2id** (current recommendation), **bcrypt**, or **scrypt**. These are computationally intensive by design, making each guess take milliseconds regardless of hardware.
- **Salt every password** with a unique random value — making pre-computed tables useless and ensuring identical passwords hash differently. The salt is stored alongside the hash (it's not secret, just unique).
- Example: `argon2id(password + unique_random_salt, memory=64MB, iterations=3)` — produces a hash that would take years to brute-force.

</details>

---

### Q3 (7 marks)
Explain the role of Certificate Authorities (CAs) and the chain of trust in TLS connections. What happens when a CA is compromised? Give a real or hypothetical example.

<details>
<summary>📋 Model Answer</summary>

**Role of CAs** (2 marks)
A Certificate Authority (CA) is a trusted third party that issues digital certificates after verifying the identity of the applicant (e.g. checking that an organisation owns a domain). The CA digitally signs the certificate with its private key, attesting "I have verified that this public key belongs to this entity."

**Chain of Trust** (2 marks)
Browsers and operating systems contain a pre-installed list of trusted **Root CAs**. Root CAs sign **Intermediate CA** certificates, which then sign **end-entity certificates** for websites. To trust a website's certificate, the browser traces the chain: end-entity cert → signed by Intermediate CA → signed by Root CA → in browser's trust store. The chain must be complete and each signature valid.

**Consequences of CA Compromise** (2 marks)
If a CA's private key is stolen or the CA is coerced, an attacker can issue fraudulent certificates for any domain — including major banks or government sites. Browsers would trust these certificates as legitimate, enabling undetectable MitM attacks where the attacker can decrypt TLS traffic.

**Example** (1 mark)
A real example: **DigiNotar (2011)** — a Dutch CA was compromised and attackers issued fraudulent certificates for Google, Facebook, and hundreds of others. These were used to intercept Iranian users' encrypted communications. DigiNotar was removed from all browser trust stores, effectively destroying the company. Lesson: Certificate Transparency (CT) logs were subsequently made mandatory, so any mis-issued certificate can be publicly detected.

</details>

---

### Q4 (5 marks)
What is Perfect Forward Secrecy (PFS)? Explain why it is important and how it is achieved in modern TLS connections.

<details>
<summary>📋 Model Answer</summary>

**Definition** (1 mark)
Perfect Forward Secrecy ensures that compromise of a long-term private key does not allow an attacker to decrypt previously recorded encrypted sessions. Each session uses a unique, ephemeral encryption key that is not derived from the long-term private key and is never stored.

**Importance** (2 marks)
Without PFS, an attacker can record encrypted traffic today and wait until they obtain the server's private key (through theft, legal compulsion, or future compromise). They could then decrypt all previously recorded sessions retrospectively. This is particularly concerning for sensitive data and long-term surveillance. With PFS, even if the private key is later obtained, past sessions cannot be decrypted because the session keys were ephemeral and never stored.

**How TLS achieves PFS** (2 marks)
TLS 1.3 mandates PFS through **Ephemeral Diffie-Hellman (DHE)** or **Elliptic Curve Diffie-Hellman Ephemeral (ECDHE)** key exchange. In each TLS session, both client and server generate fresh, temporary DH key pairs. These are used to derive the session key, then discarded. The server's long-term certificate private key is only used for authentication (signing), not for deriving session keys. TLS 1.3 removed non-PFS key exchange options, making forward secrecy mandatory in all TLS 1.3 connections.

</details>

---

## Section B – Essay Questions

### Q5 (20 marks)
*"The security of modern cryptographic systems depends not on the secrecy of the algorithm, but on the proper management of keys."*

Discuss this statement. In your answer: explain the principle it references; describe the key lifecycle and the risks at each stage; analyse two real-world cryptographic failures caused by poor key management; and evaluate the role of hardware security in protecting keys.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Kerckhoffs's Principle and Algorithm vs Key Security (4 marks)**
The statement paraphrases Kerckhoffs's Principle (1883): a cryptosystem should be secure even if the algorithm is publicly known. Modern algorithms (AES, RSA, ECDH) are all public and extensively scrutinised — their security comes from mathematical hardness combined with key secrecy. "Security through obscurity" (keeping the algorithm secret) is an illusion: algorithms are reverse-engineered, leaked, or independently rediscovered. A system where the algorithm is public but the key is secret has provable security properties; one that relies on algorithm secrecy does not.

**Key Lifecycle and Risks (6 marks)**
- **Generation:** Must use a Cryptographically Secure Pseudo-Random Number Generator (CSPRNG). Weak RNG (e.g. Debian OpenSSL bug 2008, Sony PlayStation 3 ECDSA nonce reuse) allows private key recovery.
- **Distribution:** Keys must be exchanged securely. Man-in-the-middle attacks during key exchange can intercept keys.
- **Storage:** Keys at rest must be encrypted or stored in secure hardware. Keys stored in source code, configuration files, or databases in plaintext are frequently exposed in breaches.
- **Usage:** Access should be controlled and audited. Keys should not be shared across different purposes.
- **Rotation:** Regular rotation limits the impact of undetected compromise. Many organisations fail to rotate keys after personnel changes.
- **Revocation:** Compromised keys must be invalidated immediately — certificate revocation failures have real consequences.
- **Destruction:** Keys must be securely deleted (cryptographic erasure) when no longer needed.

**Real-World Key Management Failures (6 marks)**
1. **Sony PlayStation 3 (2010):** The ECDSA signing algorithm requires a unique, unpredictable random nonce per signature. Sony reused the same nonce for all firmware signatures. This allowed hackers to compute Sony's private key using simple algebra from two signatures, enabling signing of unauthorised code (jailbreak). Perfect example of nonce/random value reuse devastating key security.
2. **Heartbleed (2014):** A buffer over-read vulnerability in OpenSSL allowed attackers to read server memory, potentially extracting TLS private keys. While not strictly "poor key management," it demonstrates that cryptographic security depends on the entire system protecting keys — not just the algorithm. Many affected servers had not implemented certificate revocation properly, compounding the damage.

**Hardware Security Modules (HSMs) (4 marks)**
HSMs are physical, tamper-resistant devices dedicated to storing and using cryptographic keys. Keys are generated inside the HSM and never leave it in plaintext — cryptographic operations occur within the secure boundary. HSMs provide: tamper detection (keys self-destruct if physical access is detected), access controls (multi-person authorisation for sensitive operations), audit logging, and FIPS 140-2/3 certification.
Used by certificate authorities, payment processors, and governments for the most sensitive key material. Cloud equivalents (AWS CloudHSM, Azure Dedicated HSM) bring these properties to cloud deployments. The risk without HSMs: keys in software are vulnerable to extraction by memory reads, swap file analysis, cold-boot attacks.

</details>

---

### Q6 (15 marks)
A healthcare organisation is migrating its patient data systems to support encrypted communications and storage. Advise them on:
(a) Which encryption algorithm(s) to use for data in transit and data at rest
(b) How to manage and distribute encryption keys securely
(c) The risks posed by future quantum computers and how to prepare now

<details>
<summary>📋 Model Answer (Key Points)</summary>

**(a) Algorithm Recommendations (5 marks)**

*Data in Transit:*
- Use **TLS 1.3** for all network communications, enforcing **ECDHE key exchange** (for PFS) and **AES-256-GCM** for data encryption
- All web interfaces must use HTTPS with HSTS enabled (prevents downgrade)
- Internal system-to-system communication should also use TLS — not exempt just because it's "internal"
- Disable TLS 1.0, 1.1, and weak cipher suites

*Data at Rest:*
- **AES-256** for encrypting stored patient records — accepted by healthcare regulators globally
- Use **authenticated encryption** (AES-GCM or AES-CCM) so any tampering is detected
- Whole-disk encryption for all servers and endpoints; additionally encrypt the database (field-level encryption for the most sensitive fields such as identifiers)

*Password/Authentication Storage:*
- **Argon2id** for hashing staff passwords with unique salts per account

**(b) Key Management (5 marks)**
- Use a **Key Management System (KMS)** — either a cloud provider's (AWS KMS, Azure Key Vault) or an on-premises HSM solution. This centralises key storage and enforces access policies.
- Implement a formal **key lifecycle policy**: generation (CSPRNG), limited distribution, rotation schedule (e.g. annual, or after any suspected compromise), revocation procedure, and secure destruction.
- **Separation of duties**: no single person should have sole access to master encryption keys. Use dual-control / split knowledge.
- **Encryption key escrow** for patient data: regulatory requirements may need decryption to be possible if staff are unavailable (disaster recovery). This must be carefully controlled.
- Audit all key access with logs stored separately from the application.

**(c) Quantum Risk and Preparation (5 marks)**
*Risk:* Current RSA and ECC used in TLS and certificates will be broken by Shor's Algorithm on a sufficiently powerful quantum computer. AES-256 remains safe against Grover's Algorithm. The timeline is uncertain but could be 10–20 years; "harvest now, decrypt later" attacks (storing encrypted data today for future decryption) are already a concern for healthcare data that must be confidential for decades.

*Actions now:*
1. **Inventory** all cryptographic assets: where RSA/ECC is used for key exchange or signatures
2. **Migrate to TLS 1.3 with PFS** immediately — at minimum this limits exposure of past traffic
3. **Monitor NIST PQC standards** — begin planning migration to ML-KEM (key encapsulation) and ML-DSA (signatures) in new system procurements
4. **Favour hybrid schemes** during the transition — use both current and PQC algorithms in parallel so that security depends on neither being broken
5. **Prioritise** the most long-lived sensitive data (patient records with 30-year retention) for early PQC migration — this data is at greatest "harvest now, decrypt later" risk

</details>

---

## Section C – Multiple Choice

**1.** Which mode of AES provides both confidentiality and integrity?
- A) AES-ECB  
- B) AES-CBC  
- **C) AES-GCM** ✓  
- D) AES-CTR

**2.** What property of a hash function ensures that the same input always produces the same output?
- A) Avalanche effect  
- **B) Determinism** ✓  
- C) Pre-image resistance  
- D) Collision resistance

**3.** Which key is used to create a digital signature?
- A) The signer's public key  
- B) The recipient's public key  
- **C) The signer's private key** ✓  
- D) A shared symmetric key

**4.** What is the current NIST-recommended algorithm for slow password hashing?
- A) MD5  
- B) SHA-256  
- C) PBKDF2  
- **D) Argon2** ✓

**5.** Which quantum algorithm threatens RSA and ECC specifically?
- A) Grover's Algorithm  
- **B) Shor's Algorithm** ✓  
- C) Diffie-Hellman  
- D) Berlekamp's Algorithm

**6.** What is the purpose of a salt in password hashing?
- A) To speed up the hashing process  
- B) To make the hash reversible  
- **C) To ensure identical passwords produce different hashes and prevent pre-computed attacks** ✓  
- D) To increase the key size

**7.** TLS 1.3 mandates which key exchange method?
- A) RSA key transport  
- B) Static DH  
- **C) Ephemeral DH (DHE/ECDHE)** ✓  
- D) Pre-shared key only

**8.** What mathematical problem underlies ECC's security?
- A) Integer factorisation  
- **B) Elliptic curve discrete logarithm problem** ✓  
- C) Shortest vector problem  
- D) Subset sum problem

---

*Score: 8/8 = Excellent | 6–7 = Good | Below 6 = Review the notes*

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next Module: Computer Security →](../03-computer-security/notes.md)**
