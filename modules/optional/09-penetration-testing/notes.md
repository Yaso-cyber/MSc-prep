# Optional Module 9: Penetration Testing 🎯

> **Beginner note:** Penetration testing (pen testing) is authorised, simulated hacking — you're paid to find security weaknesses before real attackers do. It's one of the most hands-on areas of cybersecurity. Even if you're headed for GRC, understanding how attacks work makes you a far better security professional.

---

## Table of Contents
1. [What is Penetration Testing?](#1-what-is-penetration-testing)
2. [Types of Penetration Tests](#2-types-of-penetration-tests)
3. [The Penetration Testing Methodology](#3-the-penetration-testing-methodology)
4. [Reconnaissance](#4-reconnaissance)
5. [Scanning and Enumeration](#5-scanning-and-enumeration)
6. [Exploitation](#6-exploitation)
7. [Post-Exploitation](#7-post-exploitation)
8. [Web Application Penetration Testing](#8-web-application-penetration-testing)
9. [Reporting](#9-reporting)
10. [Legal and Ethical Framework](#10-legal-and-ethical-framework)

---

## 1. What is Penetration Testing?

**Penetration testing** is an authorised, simulated cyberattack performed against a computer system, network, or application to evaluate its security. The goal is to find exploitable vulnerabilities before real attackers do — and provide actionable remediation guidance.

### Penetration Testing vs. Vulnerability Assessment

| Aspect | Vulnerability Assessment | Penetration Testing |
|--------|------------------------|---------------------|
| Goal | Identify and catalogue vulnerabilities | Exploit vulnerabilities to demonstrate real impact |
| Depth | Broad scan, many targets | Deep dive, specific targets |
| Method | Automated scanners + manual review | Automated + significant manual effort |
| Output | List of vulnerabilities with severity ratings | Demonstrated attack chains with business impact |
| Analogy | Security guard checking if doors are locked | Security consultant actually trying to break in |

### Why Do Organisations Do Penetration Testing?
- **Validate security controls** — find out if defences actually work under attack
- **Compliance requirements** — PCI DSS, ISO 27001, CREST/CBEST, regulatory requirements mandate regular pen testing
- **Risk quantification** — understand what an attacker can actually achieve
- **Prioritise remediation** — demonstrated exploitation helps prioritise which vulnerabilities to fix first
- **Security programme improvement** — findings feed into security strategy and control improvements

---

## 2. Types of Penetration Tests

### By Knowledge Level (Boxes)

**Black Box Testing**
- Tester has no prior knowledge of the target — simulates an external attacker
- Must perform full reconnaissance from scratch
- Most realistic simulation of an external threat actor
- Takes longer; may miss some vulnerabilities

**White Box Testing**
- Tester has complete knowledge: source code, architecture, credentials, infrastructure diagrams
- Most thorough — can find deep code-level vulnerabilities
- Less realistic as a simulation but maximises coverage
- Used for code review and secure design assessment

**Grey Box Testing**
- Partial knowledge — credentials for one account level, some documentation
- Simulates an insider threat or compromised user
- Good balance of coverage and realism
- Most common in practice

### By Scope

| Type | What's Tested |
|------|--------------|
| **External Network** | Internet-facing systems (web servers, email, VPN, APIs) |
| **Internal Network** | Systems inside the corporate network (assume attacker already inside) |
| **Web Application** | Web app for OWASP Top 10 and beyond |
| **Mobile Application** | iOS/Android app and API backend |
| **Social Engineering** | Phishing campaigns, vishing, physical access |
| **Wireless** | Wi-Fi security, rogue access points |
| **Physical** | Tailgating, lock picking, badge cloning |
| **Red Team** | Full-scope, long-duration adversary simulation across all vectors |

### Red Team vs. Penetration Test

| Aspect | Penetration Test | Red Team Exercise |
|--------|----------------|-------------------|
| Duration | Days to weeks | Weeks to months |
| Scope | Defined scope | Unrestricted (defined objective only) |
| Goal | Find vulnerabilities | Achieve a specific objective (access CEO email, exfiltrate data) |
| Blue team awareness | Usually aware | Blue team does NOT know it's happening |
| Purpose | Technical vulnerability finding | Test full detection and response capability |

---

## 3. The Penetration Testing Methodology

Most professional pen testers follow a structured methodology. Common frameworks:
- **PTES (Penetration Testing Execution Standard)**
- **OSSTMM (Open Source Security Testing Methodology Manual)**
- **NIST SP 800-115** (Technical Guide to Information Security Testing)
- **OWASP Testing Guide** (web applications)

### Standard Phases

```
Pre-engagement
     ↓
Reconnaissance
     ↓
Scanning & Enumeration
     ↓
Vulnerability Analysis
     ↓
Exploitation
     ↓
Post-Exploitation
     ↓
Reporting
     ↓
Remediation & Retesting
```

---

## 4. Reconnaissance

**Reconnaissance** (recon) is gathering information about the target before active testing begins. The goal: understand the attack surface, identify systems and technologies, find names and emails.

### Passive Reconnaissance
Gathering information without directly interacting with the target — the target cannot detect this activity.

**OSINT (Open-Source Intelligence) sources:**

| Source | What to Find |
|--------|-------------|
| **Company website** | Technologies used, staff names, job listings (technology stack hints) |
| **LinkedIn** | Employee names, roles, email format patterns |
| **GitHub** | Source code leaks, API keys in commits, infrastructure hints |
| **Shodan** | Internet-connected devices — finds exposed servers, open ports, banner info |
| **Censys** | Similar to Shodan — internet-wide scanning |
| **VirusTotal / PassiveDNS** | Historical DNS records, subdomains |
| **WHOIS** | Domain registration info, registrant contact |
| **Google Dorks** | `site:target.com filetype:pdf`, `site:target.com inurl:admin` |
| **Wayback Machine** | Historical website content — old pages may reveal forgotten systems |
| **theHarvester** | Automated tool to harvest emails, subdomains, IPs from public sources |

### Active Reconnaissance
Directly interacting with target systems — the target could potentially log this activity.

- **DNS enumeration:** Zone transfers, subdomain brute-forcing (`dnsx`, `Sublist3r`, `amass`)
- **Port scanning:** Low-intensity scans that are less likely to trigger alerts
- **Web crawling:** Exploring website structure for hidden pages and directories

---

## 5. Scanning and Enumeration

### Port Scanning with Nmap

**Nmap** is the essential network scanning tool.

```bash
# Basic TCP SYN scan (requires root)
nmap -sS 192.168.1.0/24

# Version detection + OS detection + default scripts
nmap -sV -O -sC 192.168.1.10

# All ports + aggressive
nmap -p- -A 192.168.1.10

# Fast scan of top 1000 ports
nmap -F 192.168.1.10

# Output to all formats
nmap -oA scan_results 192.168.1.10
```

### Service Enumeration
Once ports are found, enumerate each service for version information and configuration issues:

| Service | Port | Enumeration Tools |
|---------|------|------------------|
| HTTP/HTTPS | 80/443 | nikto, dirb, gobuster, Burp Suite |
| SMB | 445 | enum4linux, smbclient, nmap scripts |
| FTP | 21 | Nmap NSE scripts, manual login attempt |
| SSH | 22 | Version fingerprinting, Nmap |
| RDP | 3389 | Nmap, check NLA enforcement |
| SMTP | 25 | User enumeration, open relay check |
| DNS | 53 | Zone transfer attempt, subdomain enum |

### Vulnerability Scanning
Automated tools scan for known vulnerabilities based on service versions and configuration:

- **Nessus** — industry-leading commercial vulnerability scanner
- **OpenVAS** — open-source alternative
- **Nikto** — web server vulnerability scanner

*Important:* Vulnerability scanners produce false positives. A skilled tester manually verifies each finding before reporting it.

---

## 6. Exploitation

**Exploitation** involves actively exploiting vulnerabilities to gain unauthorised access or demonstrate impact.

### Metasploit Framework

The most widely used exploitation framework.

```bash
msfconsole                    # Start Metasploit
search eternalblue            # Search for modules
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 192.168.1.10
set LHOST 192.168.1.5         # Your listener IP
run                           # Execute exploit
```

**Key concepts:**
- **Module:** A piece of code (exploit, payload, auxiliary, post)
- **Payload:** Code that runs on the target after exploitation (Meterpreter, shell)
- **Meterpreter:** Advanced interactive payload — file system access, process injection, keylogging, pivoting
- **Listener:** Service waiting for the payload to call back

### Common Exploitation Techniques

**Password Attacks:**
- **Brute force:** Try all possible passwords (slow; account lockout is a concern)
- **Dictionary attack:** Try passwords from a wordlist (`rockyou.txt`, custom lists)
- **Credential stuffing:** Try username/password pairs from previous data breaches
- **Password spraying:** Try one common password against many accounts (avoids lockout)
- **Pass-the-Hash:** Capture NTLM hash from memory and use it directly without cracking

**Exploit Categories:**
- Remote Code Execution (RCE) — run arbitrary code on a remote system
- SQL Injection → database access → OS command execution
- File inclusion/upload → web shell → RCE
- Deserialization attacks → RCE via malformed serialised objects
- Buffer overflows → control execution flow

---

## 7. Post-Exploitation

Once initial access is gained, the tester (like an attacker) works to maximise their foothold.

### Privilege Escalation

**Goal:** Elevate from a low-privilege account to administrator/root.

**Windows privilege escalation vectors:**
- Unquoted service paths (service binary path without quotes can be exploited)
- Weak service permissions (can replace the service binary)
- AlwaysInstallElevated (MSI packages run with SYSTEM privileges)
- Token impersonation (SeImpersonatePrivilege, JuicyPotato/PrintSpoofer)
- Kernel exploits (unpatched Windows OS vulnerabilities)

**Linux privilege escalation vectors:**
- SUID binaries (setuid bit allows running as owner, often root)
- Sudo misconfiguration (`sudo -l` reveals what can be run as root)
- Writable cron jobs running as root
- Writable PATH directories (hijack a program called by a root cron job)
- Kernel exploits

**Tools:** WinPEAS/LinPEAS (automated privilege escalation enumeration), BeRoot, Sherlock.

### Lateral Movement

**Goal:** Move from the compromised host to other systems in the network.

Common techniques:
- **Pass-the-Hash:** Use captured NTLM hash to authenticate to other Windows systems without knowing the plaintext password
- **Pass-the-Ticket:** Use captured Kerberos tickets to authenticate
- **Kerberoasting:** Request service tickets for service accounts (SPN) and crack them offline
- **WMI/PsExec:** Execute commands on remote systems using legitimate admin tools
- **RDP:** Use compromised credentials to remote desktop to other systems

**Tools:** Mimikatz (credential extraction), Impacket, Evil-WinRM, BloodHound (visualise AD attack paths).

### Persistence Mechanisms

Demonstrate impact by showing how an attacker would maintain access:
- Registry run keys
- Scheduled tasks
- Creating a new admin user
- Installing a backdoor service
- Web shell deployment

**Note:** In a pen test, only demonstrate persistence briefly and document exactly what was done so the client can fully remediate.

### Pivoting

**Goal:** Use a compromised host as a "jump point" to reach systems that aren't directly accessible from the tester's machine (e.g. an internal database server behind a firewall).

```
Tester → [Internet] → Compromised web server → [Internal network] → Database server
```

Tools: SSH tunnels, Chisel, Metasploit's `portfwd`, SOCKS proxies through Meterpreter.

---

## 8. Web Application Penetration Testing

Web application testing follows the **OWASP Testing Guide** methodology.

### Essential Tools

| Tool | Purpose |
|------|---------|
| **Burp Suite** | Intercept, modify, replay HTTP/HTTPS requests; the essential web testing tool |
| **OWASP ZAP** | Open-source web scanner and intercepting proxy |
| **sqlmap** | Automated SQL injection testing |
| **nikto** | Web server vulnerability scanner |
| **ffuf / gobuster** | Directory and file fuzzing |
| **wfuzz** | Flexible web fuzzer |

### Burp Suite Workflow

```
Browser → [Burp Proxy] → Web Server
```

Burp intercepts every request between your browser and the target. You can:
- Inspect requests and responses in detail
- Modify requests (change parameters, cookies, headers) and replay
- Fuzz parameters with wordlists (Intruder)
- Scan for vulnerabilities automatically (Scanner)
- Decode/encode values (Decoder)

### Testing for OWASP Top 10

**SQL Injection Testing:**
1. Identify input fields that interact with a database
2. Submit test payloads: `'`, `' OR '1'='1`, `1; SELECT @@version--`
3. Observe responses for errors, unexpected data, or behaviour changes
4. Use sqlmap to confirm and extract data: `sqlmap -u "http://target/page?id=1" --dbs`

**XSS Testing:**
1. Identify input fields reflected in output
2. Submit test payloads: `<script>alert(1)</script>`, `"><script>alert(1)</script>`
3. Observe if script executes in browser
4. Test for DOM-based XSS by examining JavaScript handling of input

**Authentication Testing:**
- Try default credentials (admin/admin, admin/password)
- Test for brute force (no lockout or CAPTCHA?)
- Test session token predictability or weak entropy
- Test for session fixation (login changes token?)
- Test JWT vulnerabilities (algorithm confusion, weak secrets)

---

## 9. Reporting

**The report is the deliverable.** A brilliant pen test is worthless if the report doesn't communicate findings clearly and actionably.

### Report Structure

**Executive Summary**
- Written for non-technical decision-makers (CISO, board)
- Overall risk posture
- Critical findings in plain language
- Key recommendations
- Risk rating (e.g. Critical/High/Medium/Low overall)

**Technical Report**

For each finding:

| Field | Content |
|-------|---------|
| **Title** | Clear, descriptive name |
| **Severity** | Critical / High / Medium / Low / Informational |
| **CVSS Score** | Standardised severity score |
| **Affected Systems** | Specific IP/URL/component |
| **Description** | What the vulnerability is and why it matters |
| **Evidence** | Screenshots, request/response pairs, code snippets |
| **Steps to Reproduce** | Exact steps to confirm the finding |
| **Impact** | What an attacker could do with this |
| **Recommendation** | Specific, actionable remediation guidance |
| **References** | CVE IDs, OWASP links, vendor advisories |

### Severity Rating

| Severity | CVSS Range | Typical Remediation SLA |
|---------|-----------|------------------------|
| **Critical** | 9.0–10.0 | Immediate (< 24–48 hours) |
| **High** | 7.0–8.9 | Urgent (< 1 week) |
| **Medium** | 4.0–6.9 | Planned (< 1 month) |
| **Low** | 0.1–3.9 | Scheduled (< 3 months) |
| **Informational** | N/A | At next maintenance cycle |

### Remediation Retesting
After the client remediates findings, a retest confirms:
- Fix is correctly implemented
- Fix doesn't introduce new vulnerabilities
- Root cause (not just symptom) was addressed

---

## 10. Legal and Ethical Framework

### Get It in Writing
**Always obtain explicit written authorisation before testing.** Verbal permission is insufficient. Without written authorisation, penetration testing constitutes criminal activity under:
- **Computer Misuse Act 1990 (UK)** — Section 1: unauthorised access
- **Computer Fraud and Abuse Act (US)**
- **Cybercrime laws in all jurisdictions**

### Rules of Engagement (RoE)
A document defining exactly what the tester is permitted to do:
- **Scope:** Which IP ranges, URLs, systems are in scope and out of scope
- **Timing:** When testing is permitted (and not permitted — e.g. avoid production peak hours)
- **Permitted techniques:** What attack types are allowed (social engineering? DoS?)
- **Emergency contact:** Who to call if something breaks or a critical finding is found
- **Data handling:** How to handle any sensitive data encountered during testing
- **Reporting format and timeline**

### Handling Sensitive Data
During a pen test, you may encounter real sensitive data:
- Do not exfiltrate real personal data even as proof of concept — capture a screenshot of the query structure/number of rows
- Note the data was accessible without actually downloading it
- Report it; delete any accidentally captured data securely after reporting

### Professional Codes of Conduct
- **CREST** — UK body for pen testing; CREST-certified testers follow a code of conduct
- **(ISC)² Code of Ethics** — protect society, act with integrity, provide diligent service
- Never exceed the scope defined in the rules of engagement
- Report findings honestly — don't downgrade findings to please clients

### Responsible Disclosure
When vulnerabilities are found in products (during a test or independently):
1. Report privately to the vendor/organisation (with a proposed fix deadline — typically 90 days)
2. Vendor acknowledges and works on a fix
3. After the fix is released (or deadline passes), public disclosure
4. Never weaponise or sell vulnerabilities for malicious use

---

## 📌 Summary

- **Pen testing** is authorised simulated attack — always get written permission
- **Types:** Black/grey/white box, external/internal/web/red team — each has different scope and purpose
- **Methodology:** Recon → Scan → Exploit → Post-exploit → Report
- **Recon tools:** Shodan, theHarvester, Google Dorks, Amass — gather intelligence without touching the target
- **Scanning:** Nmap for ports/services; Nessus/OpenVAS for vulnerabilities
- **Exploitation:** Metasploit for known CVEs; Burp Suite for web apps; manual testing is essential
- **Post-exploitation:** Demonstrate real impact — privilege escalation, lateral movement, data access
- **Reporting:** The deliverable — clear evidence, business impact, actionable remediation
- **Legal:** Computer Misuse Act; written RoE essential; scope must be respected

---

👉 **[Flashcards](flashcards.md)** | **[Exam Practice](exam-practice.md)** | **[Study Schedule →](../../study-schedule/study-plan.md)**
