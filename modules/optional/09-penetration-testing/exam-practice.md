# 📝 Penetration Testing – Practice Exam

> Allow approximately 90 minutes. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Describe the typical phases of a penetration test. For each phase, briefly explain the objective, one key technique or tool used, and what output the phase produces.

<details>
<summary>📋 Model Answer</summary>

**Phase 1: Pre-Engagement / Scoping** (1.5 marks)
*Objective:* Define and agree the terms of the test — what is in scope, what is not, what techniques are permitted, timing, emergency contacts, and legal authority.
*Key document:* Rules of Engagement (RoE) / Statement of Work, signed by both parties.
*Output:* Written authorisation, defined scope, agreed methodology and timeline.

**Phase 2: Reconnaissance** (1.5 marks)
*Objective:* Gather as much intelligence about the target as possible before active testing — understand the attack surface, technologies, and personnel.
*Key tools:* theHarvester (email/subdomain collection from public sources), Shodan (internet-facing device discovery), Amass/dnsx (subdomain enumeration), Google Dorks, LinkedIn research.
*Output:* Target IP ranges, domain structure, employee names and emails, technology stack, potential entry points.

**Phase 3: Scanning and Enumeration** (1.5 marks)
*Objective:* Actively probe the target to identify open ports, running services, service versions, and initial vulnerability indicators.
*Key tools:* Nmap (port scanning and service detection), Nessus/OpenVAS (vulnerability scanning), Nikto (web server scanning), enum4linux (SMB/Windows enumeration).
*Output:* Map of open services, service versions, operating systems, initial list of potential vulnerabilities.

**Phase 4: Exploitation** (1.5 marks)
*Objective:* Exploit discovered vulnerabilities to gain initial access — demonstrate that the vulnerability is genuinely exploitable, not just theoretical.
*Key tools:* Metasploit (exploit framework), Burp Suite (web exploitation), sqlmap (SQLi), manual exploitation for specific CVEs.
*Output:* Initial foothold on one or more target systems, documented with screenshots of successful exploitation.

**Phase 5: Post-Exploitation** (1 mark)
*Objective:* Demonstrate maximum achievable impact — escalate privileges, move laterally to other systems, access sensitive data, establish persistence (briefly, to document).
*Key tools:* Mimikatz (credential extraction), BloodHound (Active Directory attack path mapping), Metasploit post-exploitation modules.
*Output:* Evidence of impact — admin/root access, access to sensitive data, lateral movement paths.

**Phase 6: Reporting** (1 mark)
*Objective:* Communicate all findings clearly and actionably to both technical and executive audiences.
*Output:* Penetration test report containing executive summary, detailed findings with evidence, impact descriptions, and specific remediation recommendations for each finding.

</details>

---

### Q2 (6 marks)
Explain what SQL injection is. Demonstrate with a concrete example how an attacker would test for and exploit a SQL injection vulnerability in a login form. What specific remediation would you recommend?

<details>
<summary>📋 Model Answer</summary>

**What SQL injection is** (1 mark)
SQL injection occurs when user-supplied input is incorporated directly into a SQL query without sanitisation, allowing an attacker to modify the query's logic. Since the input is interpreted as SQL rather than data, the attacker can read, modify, or delete database contents, bypass authentication, or in some configurations execute operating system commands.

**Vulnerable login form example** (2 marks)
Suppose a login form sends a POST request with `username=alice&password=secret`. The server builds this query:
```sql
SELECT * FROM users WHERE username='alice' AND password='secret'
```
If a row is returned, login succeeds.

**Test:** Enter `' OR '1'='1' --` as the username, with any password.
The query becomes:
```sql
SELECT * FROM users WHERE username='' OR '1'='1' --' AND password='anything'
```
The `--` comments out the password check. `'1'='1'` is always true, so the query returns all users. The attacker logs in as the first user in the database (often the admin).

**Testing approach:**
1. Submit a single quote (`'`) in the username field — watch for database error messages revealing the backend
2. Try Boolean-based payloads: `' OR 1=1--` (should log in) vs `' OR 1=2--` (should fail)
3. If confirmed vulnerable, use sqlmap to enumerate databases, tables, and extract data: `sqlmap -u "http://target/login" --data "username=*&password=test" --dbs`

**Remediation** (3 marks)

1. **Parameterised queries / prepared statements** — the primary fix. Input is passed as a parameter to a pre-compiled query template, never interpreted as SQL:
   ```python
   cursor.execute("SELECT * FROM users WHERE username=%s AND password=%s", (username, password))
   ```
   This is the only reliable defence — input cannot change query structure.

2. **Input validation** — whitelist acceptable characters for usernames (alphanumeric only); reject inputs containing SQL metacharacters as an additional layer.

3. **Least privilege database accounts** — the web application's database account should have only `SELECT` on the tables it needs; not `DROP`, `INSERT`, or `UNION SELECT` on other tables.

4. **Web Application Firewall (WAF)** — can detect and block common SQLi patterns; a defence-in-depth layer, not a substitute for fixing the underlying code.

</details>

---

### Q3 (6 marks)
A penetration test against a company's internal network reveals that an attacker with an initial low-privilege user account could obtain domain administrator credentials within three steps. Describe a likely attack path and recommend specific countermeasures for each step.

<details>
<summary>📋 Model Answer</summary>

**Attack Path**

**Step 1: Kerberoasting** (2 marks)
As any domain user, request a Kerberos service ticket for a service account with a Service Principal Name (SPN) — e.g. the SQL Server service account. The ticket is encrypted with the service account's password hash. Use `GetUserSPNs.py` (Impacket) to extract tickets. If the service account uses a weak/guessable password (common for legacy service accounts), crack it offline with Hashcat. Obtain the service account credentials.

*Countermeasure:* Enforce strong, long (20+ character random) passwords for all service accounts; use Managed Service Accounts (MSA/gMSA) which have automatically rotated passwords too complex to crack; monitor for high volumes of SPN ticket requests from a single user.

**Step 2: Local Admin Reuse / Pass-the-Hash** (2 marks)
The cracked service account has local administrator rights on several servers. Log into those servers. Use Mimikatz to dump LSASS memory, extracting NTLM hashes for all accounts that have recently logged in — including a domain admin who logged in to perform maintenance. Use Pass-the-Hash to authenticate as the domain admin without needing the plaintext password.

*Countermeasures:* Implement LAPS (Local Administrator Password Solution) — unique local admin passwords per machine, preventing lateral movement via hash reuse; enable Credential Guard to protect LSASS from memory dumping; use Privileged Access Workstations (PAWs) so domain admin credentials only appear on dedicated secure machines; principle of least privilege — service accounts should not have local admin rights on end-user machines.

**Step 3: Domain Dominance** (2 marks)
With the domain admin hash, authenticate to the Domain Controller using pass-the-hash or pass-the-ticket. Execute DCSync (Mimikatz) to extract all domain password hashes, including the KRBTGT account hash. Create a Golden Ticket (forged Kerberos ticket with KRBTGT hash) providing permanent domain-level authentication that persists even after password changes.

*Countermeasures:* Enable Protected Users security group for privileged accounts (prevents NTLM authentication, disables credential caching); enable SIDHistory auditing; monitor for DCSync operations (Event ID 4662 with the GUID for directory replication rights); implement tiered administration (Tier 0 admins only operate on Tier 0 systems, never logging credentials onto workstations); monitor for anomalous Kerberos ticket requests.

</details>

---

## Section B – Essay Question

### Q4 (20 marks)
Penetration testing is increasingly used as a risk management tool, but it has significant limitations that organisations must understand. Critically evaluate penetration testing as a security control: discuss its value to an organisation's security programme; analyse its key limitations; compare it to alternative assurance methods; and recommend how organisations should incorporate it into a balanced security assurance strategy.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Value of Penetration Testing (5 marks)**
Penetration testing provides unique value: it demonstrates actual exploitability, not just theoretical vulnerability — a CVSS 9.8 vulnerability that can't be reached from the network has different practical risk than one directly exploitable from the internet. It reveals attack chains — individual vulnerabilities combine in ways automated scanners miss; a pen tester follows the attack path from initial foothold through privilege escalation and lateral movement. It validates security controls — do firewalls, IDS, and monitoring actually work under a realistic attack? Regular pen testing provides evidence for compliance programmes (PCI DSS Requirement 11.3, ISO 27001). It provides concrete evidence that resonates with executives — a report showing "we accessed the CEO's email and payroll database in 4 hours" has more business impact than a vulnerability scan score.

**Key Limitations (6 marks)**
*Snapshot in time:* Pen tests provide assurance as of the test date. New vulnerabilities emerge daily; systems change; the attack surface evolves. A "clean" pen test result from 6 months ago provides limited current assurance.
*Scope constraints:* Rules of engagement constrain what testers can do. Out-of-scope systems may harbour critical vulnerabilities. Testers may avoid aggressive testing that risks production disruption, missing vulnerabilities that a real attacker would exploit without restraint.
*Skill dependency:* The quality of a pen test is highly dependent on the skill and creativity of the individual tester. An inexperienced tester running only automated tools may miss sophisticated vulnerabilities that an expert would find manually.
*Point solution:* Pen testing finds vulnerabilities that exist at test time; it doesn't prevent new vulnerabilities being introduced. A development team that introduces new code weaknesses daily will have the same vulnerabilities six months later.
*False confidence:* "We passed our pen test" is dangerously misleading if interpreted as "we are secure." Even a thorough pen test cannot guarantee the absence of vulnerabilities — it can only confirm the presence of those found.
*Cost and frequency:* Comprehensive pen tests are expensive; most organisations test annually or less frequently, leaving long windows of undetected change.

**Alternative and Complementary Assurance Methods (5 marks)**

*Continuous vulnerability scanning:* Automated scans run weekly/daily catch new vulnerabilities as they emerge; less depth than pen testing but much more frequent. Complements pen testing.

*Bug bounty programmes:* Crowd-source security research by paying external researchers for verified vulnerability reports. Provides continuous assurance from a diverse pool of testers at variable cost (pay only for findings). Requires careful scope definition; not suitable for all organisations.

*Code review and SAST/DAST:* Finding vulnerabilities at the code level before deployment is fundamentally more efficient than finding them in production during a pen test. Shifts security left in the development lifecycle.

*Red team exercises:* More thorough than pen tests for mature security programmes — tests detection and response capability, not just technical vulnerability presence. Appropriate for advanced organisations with established defensive capabilities.

*Threat modelling:* Proactive identification of threats during design prevents vulnerabilities from being introduced in the first place — addressing risk at the source.

**Balanced Assurance Strategy (4 marks)**
A mature security assurance strategy layers multiple methods: continuous vulnerability management as the baseline (weekly scanning, automated DAST in CI/CD); annual or bi-annual penetration tests for in-depth assessment; web application testing with each major release (not just annually); red team exercises every 1-2 years for mature programmes; ongoing bug bounty for continuous coverage; code security reviews for high-risk applications. Pen test findings feed back into: developer training (common vulnerability classes), patching prioritisation (exploitable vulnerabilities first), detection improvement (test whether attacks generated alerts — blue team blind spots). The key is treating pen testing as one component of a continuous assurance programme, not an annual checkbox.

</details>

---

## Section C – Multiple Choice

**1.** Which Computer Misuse Act section covers basic unauthorised access to a computer system?
- **A) Section 1** ✓
- B) Section 2
- C) Section 3
- D) Section 3A

**2.** What does a grey box penetration test assume?
- A) The tester has complete knowledge of the target
- B) The tester has no prior knowledge of the target
- **C) The tester has partial knowledge, such as user-level credentials** ✓
- D) The tester only uses automated tools

**3.** Which Nmap flag enables version detection?
- A) `-O`
- B) `-sS`
- **C) `-sV`** ✓
- D) `-p-`

**4.** What does Mimikatz primarily do in a penetration test?
- A) Scans for open ports
- B) Exploits web application vulnerabilities
- **C) Extracts credentials and hashes from Windows memory** ✓
- D) Generates penetration test reports

**5.** In the context of web application testing, what is Burp Suite's primary function?
- A) Network packet capture
- B) Vulnerability database management
- **C) Intercepting and manipulating HTTP/HTTPS requests** ✓
- D) Password cracking

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Study Schedule →](../../study-schedule/study-plan.md)**
