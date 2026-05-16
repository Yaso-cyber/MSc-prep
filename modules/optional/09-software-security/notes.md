# Optional Module 9: Software Security 🛡️

> **Beginner note:** Computer security is about understanding how individual machines — operating systems, applications, and code — can be attacked and how to harden them. Think of it as the difference between network security (the roads and buildings) and computer security (locking the door and checking the plumbing inside).

---

## Table of Contents
1. [Security Fundamentals](#1-security-fundamentals)
2. [Operating System Security](#2-operating-system-security)
3. [Access Control](#3-access-control)
4. [Common Vulnerabilities](#4-common-vulnerabilities)
5. [Web Application Security](#5-web-application-security)
6. [Malware](#6-malware)
7. [Secure Software Development](#7-secure-software-development)
8. [Authentication and Identity](#8-authentication-and-identity)
9. [Endpoint Security](#9-endpoint-security)
10. [Vulnerability Management](#10-vulnerability-management)

---

## 1. Security Fundamentals

### The CIA Triad
Every security decision maps back to three core properties:

| Property | Meaning | Threat | Control |
|----------|---------|--------|---------|
| **Confidentiality** | Only authorised parties can access information | Eavesdropping, data theft | Encryption, access control |
| **Integrity** | Information is accurate and hasn't been tampered with | Modification attacks, malware | Hashing, digital signatures, change control |
| **Availability** | Systems are accessible when needed | DDoS, ransomware, hardware failure | Redundancy, backups, patching |

### Expanding the Model

| Additional Property | What It Means |
|--------------------|--------------|
| **Authenticity** | Data genuinely comes from the claimed source |
| **Non-repudiation** | Actions/messages cannot be denied after the fact |
| **Accountability** | Actions of entities can be traced back to them |

### Security Design Principles (Saltzer & Schroeder)
These classic principles from 1975 still guide modern security design:

1. **Economy of Mechanism** — Keep it simple. Complexity breeds vulnerabilities.
2. **Fail-Safe Defaults** — Default to denying access; grant only what's explicitly permitted.
3. **Complete Mediation** — Every access to every object must be checked for authorisation.
4. **Open Design** — Don't rely on keeping algorithms or designs secret.
5. **Separation of Privilege** — Require multiple conditions to be satisfied before granting access.
6. **Least Privilege** — Every process/user should have only the minimum permissions needed.
7. **Least Common Mechanism** — Minimise shared resources between users/processes.
8. **Psychological Acceptability** — Security mechanisms should be user-friendly enough that users don't work around them.

---

## 2. Operating System Security

The OS is the foundation everything else runs on. Securing the OS is fundamental.

### The Kernel
The **kernel** is the core of the operating system — it manages hardware resources, memory, processes, and file access. Applications communicate with hardware through system calls (syscalls) to the kernel.

**Why the kernel matters for security:**
- Running code in the kernel has unlimited power over the system
- Kernel exploits can bypass all OS-level security
- **Ring model:** CPUs have privilege levels — kernel runs in Ring 0 (most privileged); applications in Ring 3. This separation prevents applications from directly accessing hardware.

### Process Isolation
Each process runs in its own memory space. Process A cannot directly read Process B's memory.

**Virtual memory** provides each process an illusion of having its own address space. The OS maps virtual addresses to physical RAM — enforced by hardware (Memory Management Unit).

**Sandbox:** An isolated execution environment that restricts what a process can do (syscalls allowed, file access, network access). Used by browsers for web pages, antivirus for analysis.

### File System Permissions
Unix/Linux uses a permission model: **Owner, Group, Others** × **Read, Write, Execute**

```
-rwxr-x--- 1 alice admins   script.sh
 |||||||
 ||||||└── Others: no permissions
 |||└──┘   Group (admins): read + execute
 └┘└──┘    Owner (alice): read + write + execute
```

Windows uses **ACLs (Access Control Lists)** — more granular, specifying exact permissions for each user/group on each object.

### Windows Registry
A hierarchical database storing system configuration. Malware commonly uses registry keys to achieve **persistence** (surviving reboots by adding entries to startup locations like `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`).

### Linux File System Security
Key security-relevant directories:
- `/etc/passwd` and `/etc/shadow` — user account information (shadow file stores password hashes)
- `/etc/sudoers` — defines who can use `sudo` (run commands as root)
- `/var/log/` — system and application logs
- `/proc/` — virtual filesystem exposing process and system information

### Security-Enhanced Linux (SELinux) and AppArmor
**Mandatory Access Control** systems that enforce policies beyond standard Unix permissions:
- **SELinux** (used in Red Hat/Fedora): Defines what processes can do using security labels. Even root processes are constrained.
- **AppArmor** (used in Ubuntu/Debian): Profile-based, defines what files each application can access.

---

## 3. Access Control

**Access control** determines who can access what and what they can do with it.

### Three Steps of Access Control
1. **Identification** — Who are you? (username, employee ID)
2. **Authentication** — Prove it. (password, biometric, token)
3. **Authorisation** — What are you allowed to do? (permissions, roles)

### Access Control Models

| Model | How It Works | Example |
|-------|-------------|---------|
| **DAC (Discretionary)** | Resource owner controls access | Unix file permissions; NTFS |
| **MAC (Mandatory)** | System policy enforces access based on labels | Military classification (Top Secret, Secret, etc.), SELinux |
| **RBAC (Role-Based)** | Access granted based on job role | Database admin role, HR role |
| **ABAC (Attribute-Based)** | Access based on attributes (user, resource, environment) | "Allow access if user is in Finance AND location is UK AND time is business hours" |

### Principle of Least Privilege
Grant only the minimum permissions needed for a task. Limits damage from compromised accounts or software vulnerabilities.

Example: A web server process should not run as root/administrator. It only needs to read web files and listen on ports 80/443 — nothing more.

### Privilege Escalation
When an attacker gains higher privileges than initially granted:
- **Vertical escalation:** Regular user → admin/root
- **Horizontal escalation:** Access another user's data at the same privilege level

---

## 4. Common Vulnerabilities

### 4.1 Buffer Overflow
One of the oldest and most impactful vulnerability classes.

**What happens:** A program writes more data into a fixed-size memory buffer than it was designed to hold. The excess data overwrites adjacent memory — potentially overwriting return addresses, function pointers, or other data.

```
Buffer: [AAAA....] (supposed to hold 100 bytes)
Input:  [AAAA...AAAA...AAAA...AAAA...] (200 bytes)
                                     ^^^^^ overwrites return address!
```

**Impact:** Can allow an attacker to redirect execution to malicious code, achieve arbitrary code execution with the program's privileges.

**Defences:**
- **ASLR (Address Space Layout Randomisation):** Randomises memory addresses so attackers can't predict where their payload lands
- **Stack canaries:** A random value placed on the stack before the return address. Checked before the function returns — if the canary changed, the buffer was overflowed.
- **NX/DEP (No-Execute / Data Execution Prevention):** Marks memory regions as either executable OR writable, but not both — prevents executing injected code in data memory
- Use memory-safe programming languages (Rust, Python, Java) or safe C functions

### 4.2 Integer Overflow
Arithmetic operations produce values outside the valid range of an integer type. Can cause incorrect memory allocations (too small) leading to buffer overflows.

### 4.3 Format String Vulnerabilities
Passing user input directly to `printf()` or similar functions. Format specifiers like `%s`, `%x`, `%n` can read/write arbitrary memory.

### 4.4 Use-After-Free
Accessing memory after it has been freed/deallocated. The memory may have been reallocated for another purpose, leading to corruption or code execution.

### 4.5 Race Conditions
When a program's behaviour depends on the timing of multiple concurrent operations. **TOCTOU (Time-of-Check to Time-of-Use):** Check a condition (e.g. file permissions), then use the resource — an attacker can change the resource between the check and the use.

---

## 5. Web Application Security

Web apps are the most commonly attacked surface. OWASP (Open Web Application Security Project) publishes the **OWASP Top 10** — the most critical web application security risks.

### OWASP Top 10 (2021 Edition)

| Rank | Vulnerability | Brief Description |
|------|--------------|------------------|
| A01 | **Broken Access Control** | Users can access data/functions they shouldn't |
| A02 | **Cryptographic Failures** | Weak or missing encryption of sensitive data |
| A03 | **Injection** | Untrusted data sent as part of a command/query |
| A04 | **Insecure Design** | Missing security design from the start |
| A05 | **Security Misconfiguration** | Default settings, unnecessary features enabled |
| A06 | **Vulnerable Components** | Using outdated libraries with known vulnerabilities |
| A07 | **Authentication Failures** | Weak authentication, poor session management |
| A08 | **Software Integrity Failures** | Unsigned code updates, insecure CI/CD |
| A09 | **Logging Failures** | Insufficient logging to detect/investigate attacks |
| A10 | **SSRF** | Server-Side Request Forgery — server makes requests on attacker's behalf |

### SQL Injection (SQLi)
The most classic injection attack. User input is inserted into SQL queries without sanitisation, allowing the attacker to modify the query's logic.

**Vulnerable code (PHP example):**
```php
$query = "SELECT * FROM users WHERE username='" . $_GET['user'] . "'";
```

**Attack:** Enter `' OR '1'='1` as username → query becomes:
```sql
SELECT * FROM users WHERE username='' OR '1'='1'
```
This returns all users — authentication bypassed!

**Worse:** `'; DROP TABLE users; --` can delete the entire users table.

**Defences:**
- **Parameterised queries / prepared statements** — the input is never interpreted as SQL
- **Input validation** — whitelist acceptable characters
- **Stored procedures** with parameterisation
- **Least privilege** — database account should only have the permissions it needs

### Cross-Site Scripting (XSS)
Attacker injects malicious JavaScript into a web page that runs in other users' browsers.

**Types:**
- **Reflected XSS:** Malicious script in a URL, reflected in the response, runs immediately
- **Stored XSS:** Script stored in the database, runs every time the page is loaded by any user
- **DOM-based XSS:** Client-side script manipulates the DOM unsafely

**Impact:** Cookie theft (session hijacking), keylogging, redirecting users, defacement.

**Defences:**
- **Output encoding** — encode user data before rendering as HTML (`<` becomes `&lt;`)
- **Content Security Policy (CSP)** — HTTP header telling the browser which scripts are allowed
- **HTTPOnly cookies** — prevents JavaScript from accessing session cookies

### Cross-Site Request Forgery (CSRF)
A malicious website tricks a logged-in user's browser into making an unintended request to another site.

**Example:** You're logged into your bank. You visit an attacker's site. It contains:
```html
<img src="https://bank.com/transfer?to=attacker&amount=1000">
```
Your browser automatically includes your bank cookies — the transfer executes.

**Defences:** **CSRF tokens** — a unique, unpredictable value included in every form and verified server-side. The attacker can't forge the request because they don't know the token.

---

## 6. Malware

**Malware** (malicious software) is any software designed to harm a system, steal data, or gain unauthorised access.

### Types of Malware

| Type | What It Does | Distinctive Feature |
|------|-------------|---------------------|
| **Virus** | Attaches to legitimate files; spreads when files are shared | Requires host file; user action to spread |
| **Worm** | Self-replicates and spreads automatically across networks | No host needed; self-propagating |
| **Trojan** | Disguises itself as legitimate software | Requires user to run it; backdoor functionality |
| **Ransomware** | Encrypts victim's files; demands payment for decryption key | Financially motivated; uses cryptography against victims |
| **Spyware** | Silently collects information (keystrokes, screenshots) | Covert; exfiltrates data |
| **Adware** | Displays unwanted advertisements | Usually less harmful; often bundled with free software |
| **Rootkit** | Hides itself and other malware deep in the OS | Persistence and stealth; very hard to detect |
| **Botnet/Bot** | Remote-controlled compromised machine | Used for DDoS, spam, crypto-mining |
| **Keylogger** | Records keystrokes to steal passwords | Can be software or hardware |
| **Fileless Malware** | Runs entirely in memory; no files on disk | Evades file-based antivirus |

### Ransomware in Depth
Ransomware has become the dominant cyber threat facing organisations.

**How a typical ransomware attack works:**
1. **Initial access:** Phishing email, RDP brute force, or exploiting a vulnerability
2. **Persistence:** Establishes foothold, often using legitimate tools (living off the land)
3. **Lateral movement:** Spreads to other systems, seeks administrator credentials and backups
4. **Exfiltration:** Steals data for double extortion ("pay or we publish your data")
5. **Encryption:** Deploys ransomware to encrypt files across the network
6. **Ransom demand:** Displays ransom note

**Defences:** Offline backups, network segmentation, MFA, patching, endpoint detection and response (EDR).

### Persistence Mechanisms
Malware uses various techniques to survive reboots:
- Registry run keys (Windows)
- Scheduled tasks / cron jobs
- Startup folder
- DLL hijacking
- Boot sector infection
- Service installation

---

## 7. Secure Software Development

Security should be built in from the start, not bolted on at the end.

### Secure Development Lifecycle (SDL)
Microsoft's SDL framework adds security activities to each development phase:

| Phase | Security Activity |
|-------|-----------------|
| Requirements | Define security requirements; threat model |
| Design | Architecture review; threat modelling (STRIDE) |
| Implementation | Secure coding standards; static analysis |
| Testing | Penetration testing; dynamic analysis; fuzz testing |
| Deployment | Secure configuration; patch management |
| Maintenance | Vulnerability monitoring; incident response planning |

### Threat Modelling (STRIDE)
A structured approach to identifying security threats during design:

| STRIDE | Threat Type | Property Violated | Example |
|--------|------------|------------------|---------|
| **S**poofing | Pretending to be someone else | Authentication | Impersonating another user |
| **T**ampering | Modifying data | Integrity | Altering a database record |
| **R**epudiation | Denying actions | Non-repudiation | Claiming "I didn't send that" |
| **I**nformation Disclosure | Exposing data | Confidentiality | Leaking customer records |
| **D**enial of Service | Making unavailable | Availability | Crashing a service |
| **E**levation of Privilege | Gaining unauthorised rights | Authorisation | Regular user becoming admin |

### Static and Dynamic Analysis
- **SAST (Static Application Security Testing):** Analyses source code without running it. Finds vulnerabilities like SQL injection, hard-coded credentials, unsafe functions. Tools: Semgrep, SonarQube, Bandit.
- **DAST (Dynamic Application Security Testing):** Tests the running application by sending attack payloads. Finds runtime vulnerabilities. Tools: OWASP ZAP, Burp Suite.
- **IAST (Interactive AST):** Instruments the application during testing to observe behaviour from within.
- **SCA (Software Composition Analysis):** Identifies known vulnerabilities in third-party libraries. Tools: Snyk, Dependabot.

### Common Secure Coding Practices
- **Input validation:** Validate all input on the server side; whitelist acceptable values
- **Output encoding:** Encode before rendering to browser/command/database
- **Parameterised queries:** Never concatenate user input into SQL
- **Avoid dangerous functions:** `gets()`, `strcpy()`, `system()` in C/C++
- **Never hard-code credentials:** Use environment variables or secrets management services
- **Error handling:** Never expose stack traces or internal details to users
- **Dependency management:** Keep third-party libraries updated; monitor for CVEs

---

## 8. Authentication and Identity

### Authentication Factors
| Factor | Type | Examples |
|--------|------|---------|
| **Something you know** | Knowledge | Password, PIN, security question |
| **Something you have** | Possession | OTP token, smart card, mobile phone |
| **Something you are** | Inherence | Fingerprint, face, iris scan |
| **Somewhere you are** | Location | Geographic location (contextual) |

**Multi-Factor Authentication (MFA):** Requiring two or more different factor types. Even if a password is stolen, the attacker still needs the second factor.

### Password Policies
Common guidance (NIST SP 800-63B, the current standard):
- **Length over complexity** — passphrases of 4+ words are better than `P@ssw0rd1`
- **Check against breach databases** — don't allow known-compromised passwords
- **Don't force regular password changes** — this leads to incremental changes (Password1 → Password2)
- **Do require changes on breach evidence**
- **Block common passwords** — dictionary words, context-specific words

### Single Sign-On (SSO)
One set of credentials provides access to multiple applications. Reduces password fatigue and centralises authentication.

**Protocols:** SAML 2.0 (enterprise), OAuth 2.0 (delegated authorisation), OpenID Connect (identity layer on OAuth).

**Risk:** SSO is a high-value target — compromise of the Identity Provider (IdP) affects all connected services.

### Biometric Authentication
Uses physical or behavioural characteristics.

| Metric | What It Measures |
|--------|----------------|
| **FAR (False Acceptance Rate)** | How often unauthorised person is accepted |
| **FRR (False Rejection Rate)** | How often authorised person is rejected |
| **EER (Equal Error Rate)** | The point where FAR = FRR — lower is better |

---

## 9. Endpoint Security

**Endpoint security** protects individual devices: laptops, servers, mobile phones.

### Antivirus / Anti-Malware
- **Signature-based:** Matches files against database of known malware. Effective against known threats; blind to new ones.
- **Heuristic/Behavioural:** Monitors behaviour for suspicious patterns. Can detect unknown malware; higher false positives.

### EDR (Endpoint Detection and Response)
Advanced endpoint security that continuously monitors endpoint activity, records telemetry, and provides investigation and response capabilities. Goes beyond traditional AV to detect stealthy attacks.

### Host-Based Firewall
Controls which network connections are allowed to/from the device. Even inside the corporate network, a host firewall limits lateral movement.

### Disk Encryption
Encrypts all data on a drive, protecting against physical theft.
- Windows: **BitLocker** (AES-256, TPM integration)
- macOS: **FileVault**
- Linux: **LUKS (Linux Unified Key Setup)**

### Patch Management
Applying security updates promptly. The majority of successful attacks exploit known, patched vulnerabilities — attackers know that many organisations are slow to patch.

**The WannaCry ransomware (2017)** exploited a Windows vulnerability (EternalBlue/MS17-010) for which Microsoft had released a patch 2 months earlier. Organisations that hadn't patched were devastated.

---

## 10. Vulnerability Management

### CVE and CVSS
- **CVE (Common Vulnerabilities and Exposures):** A public list of known security vulnerabilities, each with a unique ID (e.g. CVE-2021-44228 for Log4Shell)
- **CVSS (Common Vulnerability Scoring System):** Standardised 0-10 score rating severity based on factors like attack vector, complexity, impact

| CVSS Score | Severity |
|-----------|---------|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

### Vulnerability Assessment vs Penetration Testing
- **Vulnerability assessment:** Identify and catalogue vulnerabilities (scan, don't exploit)
- **Penetration testing:** Attempt to exploit vulnerabilities to demonstrate real-world impact

### Zero-Day Vulnerabilities
A vulnerability that is unknown to the vendor — no patch exists yet. Particularly dangerous because organisations cannot defend by patching. Defences: defence-in-depth, monitoring for unusual behaviour.

---

## 📌 Summary

- **CIA Triad** underpins all security thinking; apply Least Privilege always
- **OS security:** process isolation, file permissions, access controls, patching
- **Common vulnerabilities:** buffer overflows, injection, XSS, CSRF — all exploitable with poor coding
- **Web security:** SQL injection and XSS are among the most common real-world attacks
- **Malware:** ransomware is the dominant threat; defence is layered (backups, segmentation, EDR)
- **Secure coding:** build security in from the start; STRIDE threat modelling; input validation everywhere
- **Authentication:** MFA is essential; passphrases beat complex passwords; SSO centralises risk

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Module 4: Security Management →](../04-security-management/notes.md)
