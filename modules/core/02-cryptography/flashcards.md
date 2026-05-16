# 🃏 Cryptography Flashcards

> Cover the answer, try to recall, then reveal. Repeat any you got wrong until all feel natural.

---

## Section A: Core Concepts

**Q1:** What four security services does cryptography provide?
> **A:** **C**onfidentiality (only authorised parties can read), **I**ntegrity (data hasn't been changed), **A**uthentication (verifying identity), **N**on-repudiation (sender cannot deny sending). Think: CIA + N.

---

**Q2:** What is Kerckhoffs's Principle?
> **A:** A cryptosystem should remain secure even if everything about it — except the key — is publicly known. Modern algorithms like AES are fully public; their security depends entirely on the secrecy of the key, not the algorithm.

---

**Q3:** What is the difference between plaintext, ciphertext, and a key?
> **A:** **Plaintext** is the original readable data. **Ciphertext** is the encrypted, unreadable version. A **key** is the secret value that controls the encryption/decryption process. Without the correct key, ciphertext is unintelligible.

---

## Section B: Symmetric Encryption

**Q4:** What is symmetric encryption and what is its main limitation?
> **A:** Symmetric encryption uses the **same key** for both encryption and decryption. It's fast and suitable for large data. Its main limitation is the **key distribution problem** — how do two parties securely share the key before communicating?

---

**Q5:** What is AES and why is it important?
> **A:** **AES (Advanced Encryption Standard)** is the gold-standard symmetric encryption algorithm, standardised by NIST in 2001. Available in 128, 192, and 256-bit key sizes. Considered secure, widely adopted in HTTPS, WPA2/WPA3, VPNs, disk encryption. AES-256 is used for top-secret data.

---

**Q6:** Why should ECB (Electronic Codebook) mode never be used?
> **A:** In ECB mode, identical plaintext blocks always produce identical ciphertext blocks. This means patterns in the data are visible in the ciphertext — for example, an encrypted image still shows its outline. It provides no semantic security. Always use modes like AES-GCM instead.

---

**Q7:** What does AES-GCM provide that plain AES-CBC does not?
> **A:** **AES-GCM (Galois/Counter Mode)** provides both **confidentiality** AND **integrity/authentication** in a single operation. It produces an authentication tag that verifies the ciphertext hasn't been tampered with. AES-CBC alone only provides confidentiality — an attacker could modify ciphertext without detection.

---

**Q8:** What is the difference between a stream cipher and a block cipher?
> **A:** A **stream cipher** encrypts data one bit/byte at a time continuously, generating a pseudorandom keystream. A **block cipher** encrypts fixed-size chunks (e.g. 128-bit blocks). Stream ciphers are faster for real-time use; block ciphers are more common in general applications. AES is a block cipher.

---

## Section C: Asymmetric Encryption

**Q9:** What is the fundamental principle of asymmetric (public key) encryption?
> **A:** Two mathematically linked keys are used: a **public key** (shared openly, used to encrypt or verify) and a **private key** (kept secret, used to decrypt or sign). Data encrypted with the public key can only be decrypted by the corresponding private key, and vice versa for signatures.

---

**Q10:** What is RSA's security based on?
> **A:** RSA's security relies on the **computational difficulty of factoring large integers** into their prime factors. It's easy to multiply two large primes, but computationally infeasible (with current computers) to factor the product when the primes are large enough (2048+ bits).

---

**Q11:** What is Perfect Forward Secrecy (PFS) and why does it matter?
> **A:** PFS means that compromise of a long-term private key does not compromise past session keys. It's achieved by using **ephemeral (temporary) Diffie-Hellman key exchange** per session — session keys are never stored. Even if an attacker records encrypted traffic now and obtains the private key later, they still can't decrypt the past sessions.

---

**Q12:** What is hybrid encryption?
> **A:** Combining asymmetric and symmetric encryption. Asymmetric encryption (RSA/ECC) is used to securely exchange a random **session key**; then fast symmetric encryption (AES) encrypts the actual data. This gives the security benefits of asymmetric (no pre-shared key needed) with the speed of symmetric. Used in TLS/HTTPS.

---

**Q13:** What advantage does ECC have over RSA at the same security level?
> **A:** ECC (Elliptic Curve Cryptography) provides equivalent security to RSA with **much shorter key sizes** (e.g. 256-bit ECC ≈ 3072-bit RSA). Shorter keys mean faster operations, less data to transmit, and lower computational load — crucial for mobile devices and TLS performance.

---

## Section D: Hash Functions

**Q14:** What is a cryptographic hash function and name three properties it must have?
> **A:** A hash function takes arbitrary-length input and produces a fixed-size output (digest). Three key properties: (1) **Pre-image resistance** — can't reverse hash to find input. (2) **Collision resistance** — can't find two different inputs with the same hash. (3) **Avalanche effect** — tiny input change produces completely different hash.

---

**Q15:** Why are MD5 and SHA-1 considered insecure for cryptographic use?
> **A:** Both have had **collisions found** — meaning researchers have demonstrated two different inputs that produce the same hash output. This breaks collision resistance. MD5 collisions can be found in seconds; SHA-1 was broken in 2017 (SHAttered attack). Never use them for digital signatures, certificates, or integrity verification.

---

**Q16:** Why shouldn't you store passwords using regular hash functions like SHA-256?
> **A:** Regular hash functions are designed to be **fast** — attackers can try billions of password guesses per second against a stolen hash database (dictionary/brute force attacks). Password storage needs **purposefully slow** functions like bcrypt, scrypt, or Argon2, which make each guess take milliseconds of CPU time, making large-scale cracking impractical.

---

**Q17:** What is a salt in password hashing and what does it prevent?
> **A:** A **salt** is a random value generated for each password and combined with the password before hashing. It's stored alongside the hash. Salting prevents: (1) **Rainbow table attacks** — pre-computed hash-to-password lookup tables become useless since every hash has a unique salt. (2) **Identical passwords hashing the same** — two users with the same password get different hashes.

---

## Section E: Digital Signatures and PKI

**Q18:** How does a digital signature work? Which key signs and which verifies?
> **A:** The **signer uses their PRIVATE key** to sign (encrypt) a hash of the document, creating the signature. The **verifier uses the signer's PUBLIC key** to decrypt the signature and compare the hash. If hashes match, the document is authentic and unmodified. Note: this is the *opposite* of encryption (encrypt with public, decrypt with private).

---

**Q19:** What three things does a digital signature prove?
> **A:** (1) **Authentication** — the message came from the claimed sender (only they have the private key). (2) **Integrity** — the message wasn't altered (any change invalidates the hash). (3) **Non-repudiation** — the sender cannot deny signing (only their private key could have produced that signature).

---

**Q20:** What is a digital certificate and what problem does it solve?
> **A:** A digital certificate (X.509) is a document that **binds a public key to an identity**, signed by a trusted Certificate Authority (CA). It solves the problem of trusting a public key — without certificates, an attacker could substitute their own public key (MitM). The CA's signature verifies "this public key genuinely belongs to this entity."

---

**Q21:** What is a Certificate Authority (CA) and what is the chain of trust?
> **A:** A **CA** is a trusted organisation that issues and digitally signs certificates after verifying applicants' identities. The **chain of trust** is a hierarchy: Root CAs (self-signed, pre-installed in browsers) sign Intermediate CAs, which sign end-entity certificates. To trust a website's certificate, your browser traces the chain up to a trusted Root CA.

---

**Q22:** What is certificate revocation and what are the two main mechanisms?
> **A:** Certificate revocation marks a certificate as no longer valid before its expiry (e.g. if the private key was stolen). (1) **CRL (Certificate Revocation List)** — CA publishes a list of revoked certificates; clients download periodically. (2) **OCSP (Online Certificate Status Protocol)** — real-time query to the CA about a specific certificate's status. OCSP Stapling has the server provide a fresh CA-signed OCSP response, improving privacy and speed.

---

## Section F: TLS and Attacks

**Q23:** What does TLS provide and which version should be used?
> **A:** **TLS (Transport Layer Security)** provides confidentiality (encryption), integrity (MAC/HMAC), and server authentication (certificates) for internet connections. **TLS 1.3** is the current best version — it's faster, removed all weak ciphers/algorithms, and mandates Perfect Forward Secrecy. TLS 1.0 and 1.1 are deprecated; SSL should never be used.

---

**Q24:** What is a padding oracle attack?
> **A:** An attack against CBC mode encryption that exploits error messages to decrypt ciphertext without knowing the key. By sending modified ciphertext and observing whether the server returns a padding error, an attacker can determine plaintext byte by byte. Prevention: use **authenticated encryption (AES-GCM)** which checks integrity before decryption, so no information leaks via error messages.

---

**Q25:** What is a birthday attack in the context of cryptography?
> **A:** A birthday attack exploits the **birthday paradox** to find hash collisions more efficiently. With an n-bit hash, you only need ~2^(n/2) attempts to find a collision (not 2^n). This is why a 128-bit hash (MD5) only provides ~64 bits of collision resistance — easily broken. SHA-256 provides ~128 bits of collision resistance, which is secure.

---

## Section G: Post-Quantum Cryptography

**Q26:** Why does quantum computing threaten current cryptographic systems?
> **A:** **Shor's Algorithm** (on a sufficiently powerful quantum computer) can efficiently solve the factoring and discrete logarithm problems — breaking RSA and ECC. **Grover's Algorithm** provides a quadratic speedup for brute-force search, halving the effective security of symmetric ciphers and hashes (fix: use larger keys/hashes).

---

**Q27:** What is post-quantum cryptography (PQC)?
> **A:** New cryptographic algorithms designed to be secure against quantum computers. They are based on mathematical problems believed to be hard even for quantum computers (e.g. lattice problems, hash-based problems). NIST published PQC standards in 2024, including **ML-KEM (CRYSTALS-Kyber)** for key encapsulation and **ML-DSA (CRYSTALS-Dilithium)** for signatures. Migration to PQC is an active priority.

---

*Total: 27 flashcards | 🎯 Aim to get all correct without hesitation*

👉 **Next:** [Exam Practice](exam-practice.md) | [Back to Notes](notes.md)
