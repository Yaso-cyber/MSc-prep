# 📝 Computer Security – Practice Exam

> Allow approximately 2 hours. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (6 marks)
Explain the OWASP Top 10 concept. Choose **three** entries from the OWASP Top 10 (2021) and for each: explain what the vulnerability is, give a realistic attack scenario, and state one specific defence.

<details>
<summary>📋 Model Answer</summary>

**OWASP Top 10** is a regularly updated list of the ten most critical web application security risks, maintained by the Open Web Application Security Project. It is widely used as a baseline security standard for web application development. (1 mark)

**A03: Injection (SQL Injection example)**
A user input field (e.g. login form) passes input directly into a SQL query string. Attacker enters `' OR '1'='1` — the query logic is altered to return all users, bypassing authentication. In a worse case: `'; DROP TABLE orders; --` destroys the database.
Defence: **Parameterised queries** — input is passed as a parameter, never interpreted as SQL. (1.5 marks)

**A01: Broken Access Control**
A user with a standard account modifies the URL from `/account?id=123` to `/account?id=124`, accessing another user's private data. The application fails to verify that the authenticated user is authorised to access the requested resource.
Defence: **Server-side authorisation checks** on every request — verify that the logged-in user is permitted to access the specific resource, not just that they are logged in. (1.5 marks)

**A07: Authentication Failures**
An application allows unlimited login attempts, enabling a brute-force attack. Or session tokens are predictable/short, allowing session hijacking. Or passwords are stored in plaintext.
Defence: **Account lockout / rate limiting** after failed attempts; use strong random session tokens with appropriate expiry; store passwords using Argon2id with salting. (1 mark)

*Other acceptable answers include A02 Cryptographic Failures, A09 Logging Failures, A10 SSRF, etc.*

</details>

---

### Q2 (8 marks)
Describe the security measures provided by a modern operating system to prevent exploitation of buffer overflow vulnerabilities. For each measure, explain both how it works and its limitations.

<details>
<summary>📋 Model Answer</summary>

**1. ASLR (Address Space Layout Randomisation)** (2 marks)
Randomises the base addresses of the stack, heap, and loaded libraries each time a program runs. An attacker who wants to redirect execution to shellcode needs to know where the shellcode or a useful gadget is in memory — ASLR makes this unpredictable.
*Limitation:* A 32-bit address space has limited entropy — brute-force is feasible. Info leaks in applications can reveal actual addresses (defeating ASLR). Some implementations only partially randomise addresses.

**2. Stack Canaries** (2 marks)
A random value ("canary") is placed on the stack before the saved return address. Before a function returns, the value is checked — if it changed, a stack buffer overflow occurred, and the program terminates.
*Limitation:* Only protects the return address on the stack. Heap overflows, format strings, and overwrites targeting other data structures are not protected. Can potentially be defeated if the attacker can leak the canary value first.

**3. NX/DEP (No-Execute / Data Execution Prevention)** (2 marks)
Marks memory regions as either writable OR executable, but not both. Injected shellcode sits in data memory (non-executable), so even if control flow is redirected to it, the CPU refuses to execute it.
*Limitation:* Doesn't prevent Return-Oriented Programming (ROP) attacks, which reuse existing executable code fragments ("gadgets") already present in legitimate libraries — no new code needs to be injected.

**4. Safe Libraries and Compiler Warnings** (2 marks)
Modern compilers warn about use of unsafe functions (e.g. `gets()`, `strcpy()` in C) and can automatically replace them with size-checked alternatives. Address Sanitizer (ASan) detects buffer overflows at runtime during testing.
*Limitation:* Requires developer awareness and adoption; legacy code may use unsafe functions; not all vulnerabilities are in explicitly unsafe functions.

</details>

---

### Q3 (6 marks)
What is the difference between authentication and authorisation? Give a real-world analogy for each. Why must both be implemented correctly to maintain security?

<details>
<summary>📋 Model Answer</summary>

**Authentication** (2 marks): The process of verifying *who* someone is — confirming their claimed identity. It answers "Are you really who you say you are?"
*Analogy:* Showing your passport at an airport — the officer verifies your identity matches the document.

**Authorisation** (2 marks): The process of determining *what* an authenticated entity is permitted to do. It answers "What are you allowed to access or perform?"
*Analogy:* Your boarding pass specifies which gate and seat you can use — even with a valid passport, you can't board a different flight.

**Why both are essential** (2 marks): Authentication without authorisation — even if the system correctly identifies a user, if every authenticated user can access everything, there's no access control. A regular employee could access payroll or system configurations. Authorisation without authentication — checking permissions against an identity that hasn't been verified is meaningless: anyone could claim to be any identity. Together they form the core of the identification-authentication-authorisation triad. A failure in either collapses the entire access control model.

</details>

---

## Section B – Essay Questions

### Q4 (20 marks)
*"Modern malware, particularly ransomware, has evolved into a sophisticated, multi-stage attack that renders many traditional security controls ineffective."*

Critically evaluate this statement. Describe the typical stages of a modern ransomware attack, analyse which traditional controls fail at each stage, and propose a comprehensive defence strategy that accounts for the evolved threat.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Typical Ransomware Attack Stages and Traditional Control Failures (10 marks)**

1. **Initial Access (Phishing/RDP/Vulnerability):** Email with malicious attachment or link, or brute-forced Remote Desktop Protocol credentials, or unpatched internet-facing vulnerabilities. *Traditional AV fails* if the payload is polymorphic or fileless; *perimeter firewall* doesn't help if RDP is intentionally exposed; *signature-based detection* misses novel malware.

2. **Persistence and Living off the Land (LotL):** Attackers use legitimate tools (PowerShell, WMI, PsExec) to avoid detection rather than installing new malware. *Traditional AV* doesn't flag PowerShell; *user behaviour* appears normal.

3. **Lateral Movement and Credential Theft:** Using tools like Mimikatz to harvest credentials from memory; spreading via SMB, WMI, or pass-the-hash. *Flat network architecture* means free lateral movement; *password reuse* amplifies impact; *traditional monitoring* doesn't correlate East-West traffic.

4. **Backup Discovery and Destruction:** Ransomware groups specifically search for and delete/encrypt backup systems before detonating ransomware, disabling the primary recovery mechanism. *Online backups* are vulnerable if connected to the network.

5. **Data Exfiltration (Double Extortion):** Sensitive data exfiltrated to attacker-controlled servers before encryption, used as leverage ("pay or we publish"). *DLP tools* may miss encrypted/compressed exfiltration; *monitoring* may not flag large transfers.

6. **Encryption and Ransom Demand:** AES-encrypted files, RSA-encrypted AES key (only attacker has private key). No possibility of decryption without paying — *encryption is used against the victim*.

**Comprehensive Defence Strategy (8 marks)**

- **Email security:** Advanced phishing filtering, sandboxing attachments, user training, DMARC/SPF/DKIM
- **MFA everywhere:** Especially RDP and VPN; eliminates credential brute-forcing as entry vector
- **Patch management:** Rapid patching of internet-facing services; vulnerability scanning
- **Network segmentation:** VLANs/microsegmentation limits lateral movement; servers in isolated segments
- **Privileged Access Management (PAM):** Just-in-time admin access; separate admin accounts
- **EDR/XDR:** Behavioural detection of LotL techniques; memory scanning; threat hunting
- **Immutable, offline backups:** 3-2-1 rule; test restoration regularly; air-gapped backups cannot be encrypted by ransomware
- **Incident Response Plan:** Pre-planned, tested response reduces dwell time and recovery time
- **Threat hunting:** Proactively search for indicators of compromise before ransomware detonates

**Conclusion (2 marks):** The statement has significant merit. Modern ransomware groups (RaaS operators) are sophisticated, financially motivated, and adapt quickly to defensive measures. Traditional signature-based, perimeter-focused security is insufficient. A comprehensive defence requires layered controls, behavioural detection, network architecture changes, and crucially — offline backups that cannot be destroyed by the attacker.

</details>

---

### Q5 (15 marks)
A development team is building a new web application that will handle personal financial data. As a security consultant, advise them on how to implement security throughout the development lifecycle, covering both the process (SDL) and at least four specific technical controls for the application itself.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Security in the Development Lifecycle (5 marks)**

- **Requirements phase:** Define security requirements explicitly; classify data handled; identify regulatory requirements (e.g. PCI DSS for financial data)
- **Design phase:** Threat modelling using STRIDE; identify trust boundaries; design authentication and session management; decide on encryption at rest/transit; produce security architecture document
- **Implementation:** Enforce secure coding standards; mandatory code review for security; integrate SAST tools in CI/CD pipeline (SonarQube, Semgrep); developer security training
- **Testing:** Penetration test before go-live; DAST scanning (OWASP ZAP, Burp Suite); dependency scanning for vulnerable libraries (SCA); security-focused test cases
- **Deployment:** Secure configuration review (no default credentials, unnecessary services disabled); WAF deployment; TLS configuration check; secrets management (no credentials in code)
- **Maintenance:** Vulnerability monitoring (CVE alerts for dependencies); patch management SLA; regular penetration testing; incident response plan

**Technical Controls (10 marks — 2.5 per control)**

1. **Authentication & Session Management**
Strong password policy aligned with NIST (length-focused, breach-checked); MFA mandatory for financial accounts; sessions with random tokens (128-bit minimum entropy, HTTPOnly/Secure/SameSite cookie attributes); automatic session expiry; invalidate sessions on logout server-side.

2. **Protection Against Injection (SQLi, XSS, etc.)**
All database queries must use parameterised statements — never string concatenation; all user-supplied data HTML-encoded before rendering; Content Security Policy header prevents inline script execution; input validation with strict whitelist; output encoding library (e.g. OWASP Java Encoder).

3. **Encryption and Data Protection**
All data in transit over TLS 1.3; HSTS with long max-age and preloading; sensitive financial data encrypted at application layer with AES-256 (not just database/disk encryption); PAN (card numbers) tokenised; encryption keys managed in HSM/cloud KMS, not application code.

4. **Comprehensive Logging and Monitoring**
Log all authentication events (success, failure, MFA bypass attempts), all data access and modifications, all privilege changes; logs stored centrally and tamper-evident; real-time alerting on suspicious patterns (multiple failed logins, unusual access times, bulk data download); log retention per regulatory requirements (typically 1–3 years for financial data).

</details>

---

## Section C – Multiple Choice

**1.** Which OWASP Top 10 category covers SQL injection, XSS, and command injection?
- A) Broken Access Control
- **B) Injection** ✓
- C) Security Misconfiguration
- D) Cryptographic Failures

**2.** Which memory protection technique randomises where program code and data are loaded in memory?
- A) Stack canaries
- B) NX/DEP
- **C) ASLR** ✓
- D) SELinux

**3.** A user enters `' OR '1'='1' --` into a login form and gains access without knowing a valid password. What type of attack is this?
- **A) SQL Injection** ✓
- B) Cross-Site Scripting
- C) CSRF
- D) Buffer Overflow

**4.** Which type of malware is specifically designed to hide itself and other malware from the operating system?
- A) Worm
- B) Ransomware
- **C) Rootkit** ✓
- D) Adware

**5.** What does the "T" in STRIDE stand for?
- A) Tracing
- **B) Tampering** ✓
- C) Threatening
- D) Timing

**6.** Which password hashing algorithm is currently recommended by security standards?
- A) MD5
- B) SHA-256
- C) bcrypt with cost factor 4
- **D) Argon2id** ✓

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next Module: Security Management →](../04-security-management/notes.md)**
