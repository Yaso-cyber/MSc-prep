# Exam Practice: Smart Cards, RFIDs and Embedded Systems Security

---

## Section A — Short Answer Questions

**Q1.** Explain how chip-and-PIN (EMV) prevents counterfeit card fraud, and why Card-Not-Present (CNP) fraud increased after EMV was widely deployed.

> **Model Answer:** EMV prevents counterfeit fraud because the chip performs a cryptographic transaction unique to each payment (via the ARQC application cryptogram, generated using a key that never leaves the chip). Even if all visible card data is stolen, an attacker cannot reproduce a valid chip transaction — unlike magnetic stripe, where all data could be copied and reused. After EMV deployment, fraudsters shifted to Card-Not-Present (CNP) attacks (online transactions) because online payments do not use the chip — only the static card number, expiry, and CVV2, all of which can be stolen through phishing, data breaches, or database leaks. The chip provides no protection for channel where it's not used.

---

**Q2.** Describe how Basic Access Control (BAC) and Passive Authentication work together to protect e-passports. What does each mechanism protect against?

> **Model Answer:** BAC prevents unauthorised remote reading — the RFID chip requires the reader to prove it has optically scanned the Machine Readable Zone (MRZ) before communication begins. Keys derived from MRZ data (passport number, DOB, expiry) are used to establish an encrypted session. This ensures the passport must be physically opened and presented before any chip data can be read. Passive Authentication verifies data integrity — it checks that the data groups on the chip are signed by the issuing country's national key and have not been modified since issuance. Together they prevent drive-by skimming AND data tampering. However, BAC doesn't prevent cloning (if the MRZ is known) and PA doesn't prevent copying the signed data to a new chip — hence the need for Active Authentication/Chip Authentication to additionally bind the signature to the specific physical chip.

---

**Q3.** What is Differential Power Analysis (DPA) and what countermeasures can be implemented at the hardware and algorithm levels to resist it?

> **Model Answer:** DPA is a statistical attack where an attacker collects many power consumption traces during cryptographic operations, then uses statistical correlation between predicted intermediate values (for each key hypothesis) and actual power consumption to recover the secret key. Hardware countermeasures: dual-rail logic (to equalise power consumption regardless of data); random delays and dummy operations (to misalign traces); metal shields over the chip. Algorithm-level countermeasures: masking (XOR intermediate values with random masks so power consumption correlates with the mask, not the key); shuffling (randomise the order of S-box lookups); higher-order masking (use multiple mask values). Modern smart cards combine several of these approaches.

---

## Section B — Essay Questions

**Q4.** Compare the security mechanisms protecting an e-passport to those protecting an EMV payment card. What attacks are they designed to prevent and where do they fall short?

> **Guidance:** E-passport: BAC/PACE (access control — prevent skimming), Passive Authentication (data integrity), Active Authentication/Chip Authentication (anti-cloning), EAC (protect biometric data). EMV: Chip authentication (SDA/DDA/CDA), Cardholder verification (PIN), transaction cryptogram (ARQC). Similarities: both use public key infrastructure, challenge-response, tamper-resistant chips. Key differences: passports are read-only (no PIN required for BAC); EMV involves financial transactions with real-time authorisation. Gaps: e-passports rely on Passive Authentication signature schemes — if issuing country's private key is compromised, all passports can be forged; BAC key space is limited for older passports. EMV gap: CNP fraud; SDA card cloning. Discuss the liability model difference (financial fraud has insurance/compensation; passport fraud has identity theft consequences that are much harder to undo).

---

**Q5.** "The proliferation of RFID-enabled identity documents and contactless payment systems has created new risks for citizen privacy and financial security." Evaluate this statement and assess the effectiveness of technical and procedural countermeasures.

> **Guidance:** Privacy risks: RFID tracking (reading unique chip IDs to track movement without consent); eavesdropping on RFID communications; relay/replay attacks; building surveillance databases. Financial security risks: contactless card relay attacks; NFC spoofing. Countermeasures and effectiveness: BAC/PACE in passports (effective against casual skimming); short range of HF RFID (practical but not absolute protection); Faraday cage wallets (effective but user burden); contactless limits (£100 UK limit; cumulative PIN prompts); cryptographic authentication in bank cards. GDPR implications: RFID tracking without consent likely violates GDPR; ICO guidance on RFID usage. Evaluate: technical countermeasures are largely effective against passive casual attackers; targeted attacks (relay with sophisticated equipment) harder to fully prevent. Procedural: regulation of RFID reader deployment; consent requirements; audit trails.

---

**Q6.** Analyse the security challenges specific to embedded systems compared to general-purpose computing. Why is securing IoT devices so difficult, and what technical measures would you recommend?

> **Guidance:** Constraints: limited CPU/RAM prevents strong crypto; no display/keyboard for user authentication; long deployment lifetimes (20+ years for industrial equipment); inaccessible physical locations. Specific challenges: no patch mechanism (or patching is disruptive/impossible); default credentials that operators never change; exposed JTAG/UART debug interfaces; unsigned firmware; weak/hardcoded keys in firmware. IoT specific: massive scale (billions of devices); diverse supply chains (no uniform security standard); consumer deployments with unsophisticated users. Recommendations: secure boot (verify firmware before execution); hardware root of trust (TPM or equivalent); remove JTAG in production; over-the-air (OTA) signed update mechanism; device certificates for network authentication; network segmentation (IoT on separate VLAN); UK PSTI Act 2022 (no default passwords, disclosure policy, security updates commitment) as regulatory baseline. Critically evaluate: even with technical measures, supply chain issues and legacy devices remain a long-term problem.
