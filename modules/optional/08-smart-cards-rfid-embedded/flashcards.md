# Flashcards: Smart Cards, RFIDs and Embedded Systems Security

---

**Q1: What is the key difference between a magnetic stripe card and a smart card from a security perspective?**
A: A magnetic stripe card passively stores data that can be read and copied by anyone with a reader. A smart card contains a microprocessor that can perform cryptographic computations, verify PINs locally, and refuse to output secret keys — making it far more tamper-resistant and resistant to cloning.

---

**Q2: What does APDU stand for and what is it used for?**
A: Application Protocol Data Unit — the command-response message format used to communicate with smart cards over the ISO 7816 interface. Every interaction between a reader and a card is a pair of command APDU and response APDU.

---

**Q3: What does EMV stand for and what was it designed to solve?**
A: Europay, Mastercard, Visa — the global standard for chip-and-PIN payment cards. It was designed to eliminate counterfeit (cloned) card fraud, which was rampant with magnetic stripe-only cards.

---

**Q4: What is DDA in EMV, and why is it more secure than SDA?**
A: Dynamic Data Authentication — the card generates a unique signed challenge for each transaction using its private key. SDA (Static Data Authentication) uses a fixed signature that can be pre-computed and cloned. DDA proves the physical chip is present; SDA cannot.

---

**Q5: What is a SIM swap attack?**
A: The attacker socially engineers a mobile operator into transferring the victim's phone number to a new SIM controlled by the attacker. This allows the attacker to receive SMS one-time passwords, enabling account takeover.

---

**Q6: What is the GSM authentication weakness that UMTS/4G fixed?**
A: GSM only provides one-way authentication — the network authenticates the handset, but the handset doesn't authenticate the network. This allows fake base stations (IMSI catchers) to impersonate legitimate towers. 4G AKA protocol adds mutual authentication.

---

**Q7: What is Basic Access Control (BAC) in e-passports and what does it prevent?**
A: BAC requires the passport to be physically opened and the Machine Readable Zone (MRZ) optically scanned before the RFID chip will communicate. This prevents drive-by remote RFID skimming of passports without the holder's knowledge.

---

**Q8: Why does Passive Authentication not fully protect an e-passport against cloning?**
A: Passive Authentication verifies the chip data is signed by the issuing state's key and hasn't been modified — but it doesn't prevent an attacker copying all the data (including the signed structure) to a new chip. Active Authentication or Chip Authentication adds a private key to the chip to prevent this.

---

**Q9: What is Differential Power Analysis (DPA)?**
A: A statistical attack on smart card cryptographic implementations. By collecting power consumption traces from many encryptions and correlating them with hypothetical intermediate values for guessed key bytes, an attacker can recover secret keys without physically opening the device. Introduced by Kocher et al. (1999).

---

**Q10: What is a relay attack against contactless cards?**
A: Two colluding devices secretly extend the operating range of a contactless card — one device (near the victim) reads the card's RF signals; a second device (near a payment terminal) transmits them. The terminal thinks the card is present when it's physically elsewhere. Mitigated by distance bounding protocols.

---

**Q11: What is the difference between an ECM and an EMM in a satellite TV conditional access system?**
A: ECM (Entitlement Control Message) — carries the encrypted Control Word (content decryption key); processed by the smart card to deliver the CW to the set-top box. EMM (Entitlement Management Message) — personalises the smart card, updating its subscription rights and keys.

---

**Q12: What is secure boot and why is it important for embedded systems?**
A: Secure boot creates a chain of trust from a hardware root of trust, cryptographically verifying each component before execution. It ensures only genuine, unmodified firmware runs on the device — preventing attackers from replacing firmware with malicious code.

---

**Q13: What is the IMSI and where is it stored?**
A: International Mobile Subscriber Identity — a unique 15-digit number identifying a subscriber on a mobile network. It is stored on the SIM card and in the operator's Home Location Register (HLR)/Home Subscriber Server (HSS). It is not transmitted in plaintext in 4G/5G to prevent tracking.

---

**Q14: What is masking as a countermeasure against power analysis attacks?**
A: A technique where random values are XOR'd with intermediate cryptographic computations during processing. This means power consumption no longer directly correlates with the actual data being processed, making DPA/SPA attacks fail since the correlation is broken.

---

**Q15: What is JTAG and why is it a security concern in embedded systems?**
A: JTAG (Joint Test Action Group) is a standard hardware debug interface built into most chips for testing during manufacture. If left enabled in production devices, it allows attackers with physical access to read memory, extract firmware, and debug the running system — potentially recovering secret keys.
