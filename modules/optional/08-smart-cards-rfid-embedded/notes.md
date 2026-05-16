# Optional Module 8: Smart Cards, RFIDs and Embedded Systems Security 💳

> **About this module:** Smart cards and embedded security tokens are the physical foundations of identity, payment, and access control systems worldwide. This module covers the technology behind smart cards, SIM cards, RFID, embedded systems, and the security mechanisms — and attacks — that surround them. From your bank card to your passport to a satellite TV subscription, these technologies underpin everyday security.

---

## Table of Contents
1. [Introduction to Smart Cards and Security Tokens](#1-introduction-to-smart-cards-and-security-tokens)
2. [Smart Card Architecture](#2-smart-card-architecture)
3. [Smart Card Standards and Protocols](#3-smart-card-standards-and-protocols)
4. [Smart Cards in Banking and Finance (EMV)](#4-smart-cards-in-banking-and-finance-emv)
5. [SIM Cards in Mobile Communications](#5-sim-cards-in-mobile-communications)
6. [RFID Technology and Security](#6-rfid-technology-and-security)
7. [Passports, Identity Cards, and RFID](#7-passports-identity-cards-and-rfid)
8. [Satellite TV and Conditional Access Systems](#8-satellite-tv-and-conditional-access-systems)
9. [Attacks on Smart Cards and Embedded Systems](#9-attacks-on-smart-cards-and-embedded-systems)
10. [Embedded Systems Security — Broader Principles](#10-embedded-systems-security--broader-principles)

---

## 1. Introduction to Smart Cards and Security Tokens

A **smart card** is a plastic card (credit-card sized) that contains an embedded integrated circuit (IC) — a microprocessor with memory — capable of processing data and performing cryptographic operations.

### Why Smart Cards Matter for Security
- Unlike magnetic stripe cards (which just store data passively), smart cards can **compute** — they can perform challenge-response authentication, encrypt data, and refuse operations that fail security checks
- They provide **tamper resistance** — the chip resists physical and electronic attacks to extract keys
- They implement **secure storage** — secret keys are stored in protected memory regions, inaccessible to the outside world

### Types of Smart Cards

| Type | Interface | Examples |
|------|-----------|---------|
| **Contact** | ISO 7816 gold contacts | Bank chip-and-PIN cards, SIM cards |
| **Contactless** | RF (ISO 14443) | Transport cards (Oyster), contactless payments |
| **Dual-interface** | Both | Modern bank cards with contactless |
| **Hybrid** | Multiple chips | Legacy cards with both old and new chips |

### Smart Card vs. Security Token
- **Smart card:** Passive form factor; requires reader
- **Hardware security token:** Active device (USB, Bluetooth); may have display for OTPs (e.g. YubiKey, RSA SecurID)
- **HSM (Hardware Security Module):** Server-side appliance for cryptographic operations and key storage; not portable like a smart card

---

## 2. Smart Card Architecture

### Physical Components
- **Microprocessor (CPU):** Executes the card's operating system and applications
- **ROM (Read-Only Memory):** Contains the card OS — fixed at manufacture; cannot be altered
- **EEPROM (Electrically Erasable Programmable ROM):** Persistent storage; holds keys, PINs, application data
- **RAM:** Volatile working memory; lost when power removed
- **Crypto co-processor:** Dedicated hardware for accelerating RSA, ECC, DES/AES operations
- **Communication interface:** Either contact (ISO 7816) or contactless (RF coil)

### The Smart Card Operating System
- Manages file system, access control, and cryptographic operations
- Examples: **MULTOS**, **Java Card** (most widely deployed), **GlobalPlatform**
- **Java Card:** Runs a subset of Java; multiple applications (applets) can coexist on one card; applets are isolated from each other by the firewall

### Security Architecture
- **PIN verification:** The card checks the PIN locally without transmitting it
- **Secure messaging:** Commands and responses are encrypted and MAC'd to prevent eavesdropping and tampering on the interface
- **Logical security:** Access conditions on every file — "never", "always", "PIN required", "key required"
- **Life cycle states:** INITIALISED → PERSONALISED → BLOCKED/TERMINATED; prevents misuse of blank cards

---

## 3. Smart Card Standards and Protocols

### ISO 7816 (Contact Interface)
- Defines the physical, electrical, and communication properties of contact smart cards
- **Parts 1–6:** Physical characteristics, contacts, signals, transmission protocols, commands
- Communication is via **APDU (Application Protocol Data Unit)** — the fundamental command-response format

**APDU Structure:**
- **Command APDU:** CLA (class) | INS (instruction) | P1 | P2 | Lc (data length) | data | Le (expected response length)
- **Response APDU:** Response data | SW1 SW2 (status words)

**Common APDU Commands:**
- `SELECT` — select an application or file
- `READ BINARY` / `READ RECORD` — read data
- `VERIFY` — verify a PIN
- `INTERNAL AUTHENTICATE` — challenge-response authentication
- `GET CHALLENGE` — card generates a random challenge for external authentication

### ISO 14443 (Contactless Interface)
- Defines contactless smart card communication at 13.56 MHz
- Two variants: Type A (NXP MIFARE) and Type B (used in passports)
- Typical operating distance: up to 10 cm
- Used for: transit cards, contactless payments (Visa, Mastercard), NFC on smartphones

### GlobalPlatform
- Industry consortium standard for managing multiple applications on a single smart card
- Defines Issuer Security Domain (ISD) for card management; allows post-issuance application loading
- Used in banking (loading payment applets), SIM cards, government IDs

---

## 4. Smart Cards in Banking and Finance (EMV)

### What is EMV?
**EMV** (Europay, Mastercard, Visa) is the global standard for chip-based payment cards. It replaced magnetic stripe cards to reduce counterfeit fraud.

### How EMV Works — Chip and PIN
1. **Card insertion** — chip contacts power up; card selects application (e.g. Visa Debit)
2. **Application selection** — terminal and card negotiate which payment application to use
3. **Initiate application processing** — card generates application data
4. **Card authentication** — terminal verifies card is genuine (SDA, DDA, or CDA)
5. **Cardholder verification** — PIN verified (offline on card, or online at issuer)
6. **Risk management** — card and terminal apply velocity and transaction limits
7. **Cryptogram generation** — card generates an ARQC (Authorisation Request Cryptogram) for online authorisation, or an ARPC for offline approval
8. **Authorisation** — cryptogram sent to issuer via payment network; issuer responds with ARPC
9. **Completion** — card generates TC (Transaction Certificate) to confirm completion

### Card Authentication Methods
| Method | How It Works | Security Level |
|--------|-------------|----------------|
| **SDA (Static Data Authentication)** | Fixed signature on card data — can be cloned | Low (deprecated) |
| **DDA (Dynamic Data Authentication)** | Card generates a unique signed challenge each time | High |
| **CDA (Combined DDA/Application Cryptogram)** | Combines DDA with transaction cryptogram | Highest |

### Cardholder Verification Methods (CVM)
- **Offline PIN:** PIN verified by card (encrypted transmission to card)
- **Online PIN:** PIN encrypted and verified by issuer
- **No CVM:** Contactless transactions under £100 (UK) — no PIN required
- **Signature:** Largely phased out in UK/Europe

### EMV and Fraud
- EMV dramatically reduced counterfeit card fraud (cloning chip is cryptographically infeasible)
- **Liability shift:** Merchants who don't support chip-and-PIN bear liability for fraud (incentivise adoption)
- Residual fraud: **Card-not-present (CNP) fraud** increased after EMV — online transactions don't use the chip, so stolen card numbers remain exploitable

---

## 5. SIM Cards in Mobile Communications

### What is a SIM?
**SIM (Subscriber Identity Module)** is a smart card that stores subscriber identity and authentication credentials for mobile networks.

### What a SIM Stores
- **IMSI (International Mobile Subscriber Identity):** 15-digit unique identifier for the subscriber
- **Ki (Authentication Key):** 128-bit secret key; never leaves the SIM (also stored in operator's AuC)
- **PIN / PUK:** Card access protection
- **Contacts, SMS:** In older SIMs

### SIM Authentication (GSM/3G/4G)
**GSM (2G) Authentication:**
- Network sends a 128-bit RAND challenge to the handset
- SIM computes SRES = A3(Ki, RAND) and returns it
- Network independently computes expected SRES and compares
- Weakness: One-way authentication only — the phone doesn't verify the network (enabling IMSI catchers/fake base stations)

**USIM (4G/LTE) Authentication (AKA Protocol):**
- **Mutual authentication** — both the USIM and network authenticate each other
- USIM verifies the network's Authentication Token (AUTN) before responding
- Resistant to IMSI catcher attacks (handset can detect fake base stations)

### SIM Cloning
- GSM SIMs can theoretically be cloned by extracting Ki using timing/power attacks
- Operators now use stronger algorithms and defences; large-scale cloning is rare

### eSIM
- Embedded SIM built into the device — no physical card
- Profile downloaded over-the-air (OTA); can be switched between operators
- Security challenge: protecting the eUICC (embedded Universal Integrated Circuit Card) against malicious profile downloads

### SIM Swap Attack
- Attacker convinces mobile network operator to transfer victim's number to a new SIM under attacker's control
- Used to intercept SMS-based OTP codes for account takeover (including banking)
- Countermeasure: Use authenticator apps (TOTP) rather than SMS; enable SIM lock; network procedures require stronger identity verification

---

## 6. RFID Technology and Security

### What is RFID?
**Radio Frequency Identification (RFID)** uses electromagnetic fields to automatically identify and track tags attached to objects.

### RFID Frequency Bands
| Frequency | Range | Applications |
|-----------|-------|-------------|
| **LF (125–134 kHz)** | <10 cm | Animal microchips, older access cards |
| **HF (13.56 MHz)** | <1 m | NFC payments, transit, passports, smart cards |
| **UHF (860–960 MHz)** | Up to 10 m | Supply chain/logistics, warehouse tracking |
| **Microwave (2.4 GHz+)** | Up to 100+ m | Vehicle tracking, tolls (ETC) |

### RFID System Components
- **Tag (transponder):** Passive (powered by reader's field) or active (battery-powered); contains memory and antenna
- **Reader:** Generates RF field, sends queries, receives tag responses
- **Backend system:** Database associating tag IDs with records

### RFID Security Threats
| Threat | Description |
|--------|------------|
| **Eavesdropping** | Reading tag communications from a distance using a sensitive reader |
| **Relay attack** | Secretly extending the read range — attacker relays signals between victim and reader |
| **Replay attack** | Recording and re-transmitting tag responses |
| **Cloning** | Duplicating a tag's ID to create a counterfeit |
| **Denial of service** | Jamming the RFID frequency to prevent legitimate reads |
| **Tracking** | Using unique tag IDs to track people's movements |

### RFID Security Countermeasures
- **Cryptographic authentication:** Challenge-response (requires tag to have a crypto engine — adds cost)
- **Kill command:** Permanently deactivate a tag (e.g. after retail purchase)
- **Blocker tags:** Transmit random IDs to jam eavesdroppers
- **Faraday cage wallets/pouches:** Metal-lined wallet physically shields contactless cards from readers
- **Short read range:** Minimises eavesdropping opportunity (tradeoff: user experience)

---

## 7. Passports, Identity Cards, and RFID

### e-Passports (ICAO 9303)
Modern electronic passports (e-passports) contain an RFID chip conforming to **ICAO Document 9303** standard.

**What the Chip Stores:**
- **Data Group 1 (DG1):** Machine Readable Zone (MRZ) data — name, DOB, nationality, passport number
- **Data Group 2 (DG2):** Facial image (biometric)
- **Data Group 3 (DG3):** Fingerprints (most passports; optional)
- **Document Security Object (SOD):** Hashes of all data groups, signed by issuing state's key

### e-Passport Security Mechanisms

**Passive Authentication (PA)**
- Verifies the chip data hasn't been modified — reader verifies SOD signature against issuing country's public key
- Does NOT prevent cloning of the chip — an attacker can create a chip with the same signed data

**Basic Access Control (BAC)**
- Prevents unauthorised reading — requires reader to prove it has optically scanned the MRZ (passort must be physically opened)
- Key derived from MRZ data (passport number, DOB, expiry) → reader proves optical access before RFID communication begins
- Weakness: MRZ data is relatively predictable — brute force attacks possible on older passports with short passport numbers

**Password Authenticated Connection Establishment (PACE)**
- Replacement for BAC in newer passports (mandatory in EU since 2014)
- More secure key agreement protocol; harder to brute-force

**Active Authentication (AA)**
- Card has a private key; proves it's the original chip via challenge-response
- Prevents full chip cloning (clones cannot produce valid AA signatures without the key)

**Extended Access Control (EAC)**
- Protects fingerprint data — requires the reader to present a valid certificate (only authorised border control systems can read fingerprints)
- Two phases: Chip Authentication (prevent cloning) and Terminal Authentication (authorise access)

### UK Identity Documents
- UK ePassports since 2006 include RFID chip
- UK doesn't have a mandatory national identity card (unlike most EU countries)
- **PASS card (Proof of Age Standards Scheme):** Uses 2D barcode, not RFID
- Driving licence includes 2D barcode with digitally signed data

---

## 8. Satellite TV and Conditional Access Systems

### Conditional Access Systems (CAS)
Satellite and cable TV operators use **Conditional Access Systems** to encrypt content and only allow authorised subscribers to decrypt it.

### How CAS Works
1. Content is encrypted with a **Control Word (CW)** — changes every few seconds
2. CWs are transmitted encrypted in **Entitlement Control Messages (ECMs)** — encrypted with the smart card's personalised key
3. The smart card decrypts the ECM → recovers the CW → passes to the set-top box for content decryption
4. **Entitlement Management Messages (EMMs)** personalise the card — update subscription rights, load new keys

### Smart Card's Role
- Stores subscriber's entitlements (which channels they've paid for)
- Holds secret keys (never extractable from card in normal operation)
- Decrypts ECMs in a tamper-resistant environment
- The card says "yes" or "no" to each content request based on current entitlements

### Attacks on CAS

**Card Sharing / Server-based Piracy**
- A legitimate smart card is connected to a server that forwards decrypted CWs to thousands of pirate subscribers
- The legitimate card does the decryption; pirate set-top boxes receive the CW via internet
- Countermeasures: Pair the smart card cryptographically with a specific set-top box (Pairing); anti-sharing protocols that detect anomalous CW request patterns

**Glitching Attacks**
- Physically disrupt the smart card during processing to cause it to output protected data
- Apply power glitches, clock glitches, or laser pulses to defeat security checks
- Countermeasures: sensors and detectors; hardened processors

**Cloning Historical Attacks**
- Early CAS systems (VideoCrypt, Nagravision) were broken by reverse engineering the algorithms
- SECA, Irdeto, Conax systems successively attacked by hackers
- Modern CAS systems use stronger cryptography and frequent key/software updates

---

## 9. Attacks on Smart Cards and Embedded Systems

### Physical Attacks

**Invasive Attacks (Chip Decapping)**
- Remove the chip from its packaging using chemical etching (acid decapping)
- Use microscope/scanning electron microscope to read memory cells optically
- Reverse engineer the circuit layout; recover keys from ROM or EEPROM
- Very expensive (laboratory equipment required); used for high-value targets

**Semi-Invasive Attacks**
- Access the chip without fully decapping
- **Laser fault injection:** Use a focused laser to flip bits in memory or logic
- **Focused ion beam (FIB):** Make circuit modifications to probe internal signals

**Non-Invasive Side-Channel Attacks**
These are the most practically relevant attacks:

| Attack Type | Observable | What It Reveals |
|-------------|-----------|----------------|
| **Simple Power Analysis (SPA)** | Single power trace | Algorithm structure, branch decisions |
| **Differential Power Analysis (DPA)** | Statistical analysis of many traces | Secret key bits through correlation |
| **Electromagnetic Analysis (EMA/DEMA)** | EM field emissions | Similar to power analysis, harder to shield |
| **Timing Attacks** | Execution time | RSA key bits (branches in square-and-multiply differ by time) |
| **Cache Timing Attacks** | Memory access patterns | AES key (table lookups hit/miss patterns) |

**DPA (Differential Power Analysis) — Key Concept**
- Kocher et al. (1999) — seminal attack on smart card cryptography
- Process: 
  1. Collect power traces for many encryptions with known plaintexts
  2. Hypothesise a key byte; predict intermediate value for each plaintext
  3. Split traces into two groups based on the prediction
  4. Compute the difference in mean power between groups
  5. Correct key byte guess produces a spike at the time that byte is processed
- Countermeasures: **Masking** (add random values to intermediate computations); **Hiding** (randomise timing, add dummy operations, shuffle operations)

### Fault Attacks

**Differential Fault Analysis (DFA)**
- Induce faults during computation (via voltage glitching, laser) to cause incorrect outputs
- Compare faulty and correct outputs to derive the key
- Boneh-DeMillo-Lipton (1997) — classic attack on RSA-CRT using a single faulty signature

**Countermeasures:**
- Voltage and frequency detectors (detect glitching attempts → zeroize keys)
- Compute twice and compare before outputting
- Use fault-resistant algorithm implementations

---

## 10. Embedded Systems Security — Broader Principles

### What are Embedded Systems?
Dedicated computing systems within larger devices, typically with constrained resources (limited CPU, RAM, power). Examples: industrial PLCs, automotive ECUs, medical devices, IoT sensors.

### Common Embedded Security Issues
- **Default credentials:** Many devices ship with default admin/admin passwords
- **No patch mechanism:** Many embedded devices can't be updated easily or at all
- **Insecure boot:** No cryptographic verification that firmware is genuine (unsigned firmware allows malicious replacement)
- **Hardcoded keys:** Secret keys baked into firmware — discoverable by reverse engineering
- **Exposed debug interfaces:** JTAG and UART ports left enabled in production — allow firmware extraction and debugging
- **Insufficient isolation:** Compromise of one component leads to full device compromise

### Secure Boot
- Chain of trust starting from an immutable hardware root of trust (e.g. ROM or TPM)
- Each stage verifies the next using a cryptographic signature before executing it
- If verification fails, device halts or enters recovery mode
- Used in: smartphones (ARM TrustZone), modern PCs (UEFI Secure Boot), IoT devices

### Trusted Execution Environments (TEE)
- An isolated, secure area within the main processor
- Stores and processes sensitive data (biometrics, payment credentials) separately from the main OS
- Even if the main OS is compromised, the TEE remains secure
- **ARM TrustZone:** The dominant TEE architecture (used in most smartphones)

---

*Key reading: Rankl, W. & Effing, W. (2010) Smart Card Handbook. ISO 7816 and ISO 14443 standards. EMVCo specifications. ICAO Document 9303. Kocher et al. (1999) "Differential Power Analysis."*
