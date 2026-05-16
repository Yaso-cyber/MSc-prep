# Optional Module 7: Cyber Crime 🔍

> **About this module:** This module examines computer crime, its history, and the legal frameworks designed to combat it. You will study case studies of hacking and computer misuse investigations, explore malware types, denial of service attacks, and consider emerging issues around social engineering, internet expansion, and unsuitable online content. This module sits at the intersection of law, technology, and criminal investigation.

---

## Table of Contents
1. [What is Cyber Crime?](#1-what-is-cyber-crime)
2. [History of Computer Crime](#2-history-of-computer-crime)
3. [Legal Framework — Computer Misuse Act 1990](#3-legal-framework--computer-misuse-act-1990)
4. [Data Protection and Privacy Law](#4-data-protection-and-privacy-law)
5. [Other Relevant Laws](#5-other-relevant-laws)
6. [Investigative Powers](#6-investigative-powers)
7. [Malware and Attack Types](#7-malware-and-attack-types)
8. [Case Studies — Hacking and Computer Misuse Investigations](#8-case-studies--hacking-and-computer-misuse-investigations)
9. [Digital Forensics in Cyber Crime Investigations](#9-digital-forensics-in-cyber-crime-investigations)
10. [Emerging Issues in Cyber Crime](#10-emerging-issues-in-cyber-crime)

---

## 1. What is Cyber Crime?

**Cyber crime** (also written cybercrime) is criminal activity carried out using computers, networks, or the internet as either the tool or the target.

### Categories of Cyber Crime

| Category | Description | Examples |
|----------|------------|---------|
| **Cyber-dependent crime** | Can only be committed using ICT | Hacking, DDoS, creating/distributing malware |
| **Cyber-enabled crime** | Traditional crime enhanced by technology | Online fraud, cyberstalking, CSAM distribution |
| **Cyber-facilitated crime** | ICT used as communication tool | Drug markets on dark web, money laundering |

### Scale of the Problem
- Cyber crime is the fastest growing crime category globally
- Estimated annual cost exceeds $8 trillion (Cybersecurity Ventures, 2023)
- Under-reporting is significant — many victims (especially businesses) do not report incidents
- UK: Action Fraud receives hundreds of thousands of reports annually; NCSC handles national-level incidents

### Who Commits Cyber Crime?
- **Nation-state actors** — government-sponsored, highly sophisticated (APTs)
- **Organised criminal groups** — financially motivated, often run like businesses
- **Hacktivists** — ideologically motivated; disrupt rather than profit
- **Insiders** — employees abusing legitimate access
- **Script kiddies** — low-skill individuals using others' tools for notoriety

---

## 2. History of Computer Crime

### Early History (1970s–1980s)
- **Phone phreaking:** Exploiting telephone networks for free calls; figures like John Draper ("Captain Crunch") discovered that a toy whistle matched AT&T's 2600 Hz tone
- **The Morris Worm (1988):** First major worm; Robert Morris released a worm that inadvertently crashed 6,000+ machines; first person convicted under the US CFAA
- **Kevin Mitnick:** One of the most famous hackers of the 1980s–90s; social engineering combined with technical exploits; arrested 1995

### Key Milestones
| Year | Event | Significance |
|------|-------|-------------|
| 1981 | Ian Murphy ("Captain Zap") | First person convicted of computer crime (US) |
| 1988 | Morris Worm | First self-replicating internet worm; raised awareness of network vulnerability |
| 1990 | Computer Misuse Act | UK's first computer crime legislation |
| 1994 | Vladimir Levin Citibank hack | $10M stolen via remote access — early online bank robbery |
| 2000 | ILOVEYOU worm | 50 million infections in 10 days; $10B in damages |
| 2007 | Estonia DDoS attacks | First nation-state-linked cyber attacks against national infrastructure |
| 2010 | Stuxnet | First known cyberweapon; destroyed Iranian uranium centrifuges |
| 2016 | Mirai botnet | Compromised IoT devices to launch massive DDoS (Dyn DNS) |
| 2017 | WannaCry ransomware | NHS crippled; £92M in costs; attributed to North Korea |
| 2021 | Colonial Pipeline | Ransomware forced shutdown of major US fuel pipeline |

---

## 3. Legal Framework — Computer Misuse Act 1990

The **Computer Misuse Act 1990 (CMA 1990)** is the primary UK legislation addressing computer crime.

### The Three Original Offences

**Section 1 — Unauthorised Access**
- Accessing any computer without authorisation
- Examples: logging into someone else's email, accessing a database without permission
- Summary conviction: up to 12 months imprisonment and/or a fine

**Section 2 — Unauthorised Access with Intent to Commit Further Offences**
- Section 1 access with intent to commit a further offence (e.g. fraud, blackmail)
- Examples: accessing bank systems to commit fraud; accessing email to steal data for extortion
- Indictment: up to 5 years imprisonment

**Section 3 — Unauthorised Modification**
- Modifying computer material without authorisation
- Examples: deleting files, inserting malware, encrypting data (ransomware)
- Indictment: up to 10 years imprisonment

### Amendments (Police and Justice Act 2006; Serious Crime Act 2015)
- **Section 3A:** Making, supplying, or obtaining articles for use in computer crime (e.g. hacking tools, phishing kits) — up to 2 years
- **Section 3ZA (2015):** Unauthorised acts causing serious damage to human welfare, economy, environment, or national security — up to life imprisonment

### Key CMA Concepts

**Authorisation**
This is the central concept. Authorisation can be:
- Express: explicit written permission (e.g. penetration testing contract)
- Implied: reasonable to infer consent (e.g. accessing your own employer's systems in the course of legitimate work)
- Exceeding authorisation still constitutes an offence (R v Gold & Schifreen — accessing BT Prestel systems)

**R v Aaron [2010] — "Dishonesty" not required**
The Supreme Court confirmed that Section 1 requires only that access was "unauthorised" — the defendant need not have acted dishonestly. This makes the CMA broader than some expected.

**Jurisdictional Issues**
The CMA applies if:
- The accused is a UK national or resident, OR
- The computer involved is in the UK

---

## 4. Data Protection and Privacy Law

### GDPR and UK GDPR
The **General Data Protection Regulation (GDPR)** (EU, 2018) and the UK version (UK GDPR, retained post-Brexit) govern how personal data is processed.

**Key Principles (Article 5):**
1. Lawfulness, fairness, and transparency
2. Purpose limitation — collected for specified, explicit purposes
3. Data minimisation — only what's necessary
4. Accuracy — kept up to date
5. Storage limitation — not kept longer than necessary
6. Integrity and confidentiality — appropriate security measures

**Lawful Bases for Processing (Article 6):**
- Consent
- Contract performance
- Legal obligation
- Vital interests
- Public task
- Legitimate interests

**Individual Rights:**
- Right to access (Subject Access Request)
- Right to rectification
- Right to erasure ("right to be forgotten")
- Right to restrict processing
- Right to data portability
- Right to object

**Penalties:**
- Up to €20 million or 4% of global annual turnover (whichever is higher)
- UK ICO can issue fines up to £17.5 million or 4% of turnover

### Data Protection Act 2018
The UK legislation that implements GDPR domestically, supplementing UK GDPR with specific national provisions.

**Role of the ICO (Information Commissioner's Office):**
The UK's data protection regulator — investigates complaints, issues fines, provides guidance.

---

## 5. Other Relevant Laws

### Fraud Act 2006
- **Fraud by false representation** — most common charge in cyber fraud cases
- **Obtaining services dishonestly** — covers cases like accessing paid content without paying
- Applies to online fraud, phishing, identity theft

### Proceeds of Crime Act 2002 (POCA)
- Money laundering offences
- Asset recovery — criminals' proceeds can be seized
- Relevant to ransomware payments, cryptocurrency proceeds of crime

### Investigatory Powers Act 2016 (IPA)
- Regulates government surveillance and interception powers
- Bulk data collection, targeted interception, equipment interference (hacking by authorities)
- Controversially broad — nicknamed the "Snoopers' Charter"
- Creates the Investigatory Powers Commissioner to oversee use of powers

### Malicious Communications Act 1988 / Communications Act 2003
- Sending offensive, threatening, or false communications
- Relevant to online harassment, cyberbullying, threatening messages
- Section 127 Communications Act — sending grossly offensive messages via public communication network

### Copyright, Designs and Patents Act 1988 (CDPA)
- Software piracy is a copyright infringement
- Criminal penalties for commercial-scale piracy
- Also covers DRM circumvention

---

## 6. Investigative Powers

### Powers of Investigation Available to Police
- **Search warrants** — to seize computers and storage media
- **Production orders** — compel disclosure of data from ISPs and service providers
- **Interception warrants** — lawful interception of communications (IPA 2016)
- **Encryption keys** — Part III of the Regulation of Investigatory Powers Act 2000 (RIPA) allows courts to compel disclosure of encryption keys

### Role of RIPA (Part III)
- Makes it an offence to refuse to supply an encryption key when ordered to do so by a court
- "Tipping off" offence — telling suspects they are under investigation
- Controversial for its implications for privacy and the right against self-incrimination

### National Crime Agency (NCA)
- UK's lead agency on serious and organised crime, including cybercrime
- NCCU (National Cyber Crime Unit) — specialist cyber capability
- Works with Europol, Interpol, and CISA/FBI on international cyber crime cases

### Action Fraud
- UK's national reporting centre for fraud and cybercrime (operated by City of London Police)
- Receives public reports; passes intelligence to NCA and regional police forces
- Criticised for slow response times but provides valuable aggregated intelligence

---

## 7. Malware and Attack Types

### Computer Viruses
Self-replicating programs that attach to legitimate files and spread when those files are executed.
- **File infectors:** Attach to executable files (.exe, .com)
- **Boot sector viruses:** Infect the master boot record
- **Macro viruses:** Embedded in Office documents (Melissa, ILOVEYOU)

### Worms
Self-replicating programs that spread across networks without needing user interaction or a host file.
- Exploit network vulnerabilities to propagate
- Can spread extremely rapidly (WannaCry, Conficker)
- Often carry payloads (ransomware, DDoS bots)

### Trojans
Programs that appear legitimate but contain hidden malicious functionality. Named after the Trojan Horse.
- Do not self-replicate
- Common delivery via phishing, malicious downloads, fake software updates
- Remote Access Trojans (RATs) give attackers persistent access to a victim's machine

### Ransomware
Encrypts victim's data and demands payment for the decryption key.
- **Ransomware-as-a-Service (RaaS):** Criminal operators provide ransomware to affiliates who split the ransom payments
- Double extortion: encrypt AND exfiltrate data, threatening publication
- Triple extortion: adds DDoS against the victim or their customers
- Notable: WannaCry, NotPetya, REvil, LockBit, Conti

### Denial of Service (DoS) and Distributed DoS (DDoS)
- **DoS:** Single source flooding a target to make it unavailable
- **DDoS:** Multiple compromised machines (botnet) simultaneously attack the target
- **Amplification attacks:** Use protocols like DNS, NTP to amplify traffic (small request → large response sent to victim)
- **Mirai botnet:** Compromised IoT devices (cameras, routers) launched 620 Gbps attack on Krebs on Security (2016)

### Spyware and Keyloggers
- **Spyware:** Secretly monitors user activity
- **Keyloggers:** Record keystrokes to capture passwords and sensitive data
- Can be hardware (physical device plugged into keyboard) or software-based

### Rootkits
- Hide the presence of other malware by intercepting OS calls
- User-mode rootkits: modify application code
- Kernel-mode rootkits: operate at the OS kernel level, very hard to detect
- Bootkits: persist in the boot process, survive OS reinstall

### Botnets
- Networks of compromised machines (bots/zombies) controlled by a Command and Control (C2) server
- Used for DDoS, spam, cryptomining, credential stuffing, ransomware distribution

---

## 8. Case Studies — Hacking and Computer Misuse Investigations

### Lauri Love (UK)
- British hacktivist accused of hacking US government agencies (NASA, Federal Reserve, Army, FBI) in 2012–2013
- Arrested in UK 2013; US sought extradition
- Landmark case: UK High Court (2018) rejected extradition on human rights grounds (Asperger's syndrome; risk of suicide)
- Committed for trial in UK courts instead

**Significance:** Demonstrated UK courts' willingness to consider defendant vulnerability in extradition decisions; highlighted tension between US and UK approaches to cyber crime sentencing.

### Gary McKinnon
- British hacker who accessed 97 US military and NASA computers in 2001–2002 searching for UFO evidence
- Caused ~$700,000 in damage (disputed)
- Extradition battle lasted 10 years; Theresa May (then Home Secretary) blocked extradition in 2012 on human rights grounds (Asperger's, suicide risk)
- Never prosecuted in UK either

**Significance:** Triggered reforms to the UK extradition framework; raised questions about mental health considerations in cyber crime cases.

### LulzSec (2011)
- Hacking group that targeted Sony, CIA, FBI, News International over six weeks
- Members identified through informant Sabu (Hector Monsegur, who cooperated with FBI)
- UK members Ryan Cleary and Jake Davis convicted; received suspended sentences reflecting young age and mental health issues

**Significance:** Showed how undercover informants can dismantle online criminal groups; raised sentencing debates for young cybercriminals.

### WannaCry Attack on NHS (2017)
- Ransomware exploiting EternalBlue (NSA-developed exploit leaked by Shadow Brokers)
- 80 NHS organisations affected; operations cancelled, ambulances diverted
- NHS did not pay; recovered through restoration and workarounds
- Attributed to North Korea's Lazarus Group
- UK cost: ~£92 million

**Significance:** Critical infrastructure vulnerability; highlighted patch management failures (MS17-010 patch released 2 months before attack); raised questions about state accountability for cyber operations.

---

## 9. Digital Forensics in Cyber Crime Investigations

### Chain of Custody
The chain of custody documents every person who has handled evidence and every action taken with it. Without a complete, documented chain of custody, evidence may be inadmissible.

### Key Forensic Principles
- **Preserve the original** — work on forensic copies (bit-for-bit images), never originals
- **Document everything** — detailed notes, timestamps, photographs
- **Hash verification** — MD5/SHA-256 hash of original and copy must match to prove integrity
- **Minimal interference** — use write blockers to prevent accidental modification

### Legal Standards for Digital Evidence
- **ACPO Good Practice Guide for Digital Evidence** (UK) — widely followed by UK law enforcement
- Admissibility: Digital evidence must be authentic, reliable, and properly obtained
- Hearsay rules: computer-generated evidence treated differently from human-created records

### Key Legislation for Evidence
- **Police and Criminal Evidence Act 1984 (PACE)** — rules on search, seizure, and handling of evidence
- **Criminal Procedure and Investigations Act 1996 (CPIA)** — disclosure obligations in criminal proceedings

---

## 10. Emerging Issues in Cyber Crime

### Dark Web and Cryptocurrency
- The dark web (Tor-accessible sites) hosts markets for drugs, stolen data, hacking services
- Cryptocurrency provides pseudo-anonymity for payments
- Law enforcement has successfully seized major dark web markets (Silk Road, AlphaBay, Hansa)
- Chain analysis companies (Chainalysis) trace cryptocurrency transactions

### Social Engineering
- Manipulation of humans rather than systems to obtain information or access
- **Phishing:** Bulk deceptive emails
- **Spear phishing:** Targeted, personalised attacks
- **Vishing:** Phone-based manipulation (e.g. impersonating HMRC, bank fraud teams)
- **Smishing:** SMS-based phishing

### Artificial Intelligence and Cyber Crime
- **Deepfakes:** AI-generated video/audio used for fraud, disinformation, CEO fraud
- **AI-generated phishing:** More convincing and personalised phishing at scale
- **Adversarial AI:** Bypassing AI-based security tools

### Internet of Things (IoT) Crime
- Smart home devices, wearables, industrial sensors as attack vectors
- IoT devices often have poor security (default credentials, no patch management)
- Mirai demonstrated how IoT botnets can cause massive damage

### Child Sexual Abuse Material (CSAM) Online
- Illegal globally; technology companies required to detect and report under NCMEC CyberTipline (US) and equivalent mechanisms
- End-to-end encryption creates tension between privacy rights and child protection — active policy debate
- GCHQ/NCSC have contributed to debate about "ghost keys" and backdoors

### Cyber Crime Jurisdiction Challenges
- Cyber crime is inherently global; legal systems are national
- Budapest Convention on Cybercrime (2001) — first international treaty on internet crime; 66 signatories
- Challenges: Non-signatory states (Russia, China) provide safe havens for criminal groups
- Mutual Legal Assistance Treaties (MLATs) facilitate cross-border evidence sharing but are slow

---

*Key reading: Brenner, S. (2010) Cybercrime: Criminal Threats from Cyberspace. Computer Misuse Act 1990. NCSC Cyber Crime Reports. NCA Strategic Assessments.*
