# 🃏 Penetration Testing Flashcards

---

**Q1:** What is the difference between a vulnerability assessment and a penetration test?
> **A:** A **vulnerability assessment** identifies and catalogues vulnerabilities without exploiting them — it's a broad survey. A **penetration test** actually *exploits* vulnerabilities to demonstrate real-world impact and attack chains — it's a simulated attack. Pen testing provides stronger evidence of risk (shows what an attacker *can* do) but is more expensive and time-intensive. Both are complementary; vulnerability assessments are typically more frequent.

---

**Q2:** What are the three "box" types of penetration testing?
> **A:** **Black box** — no prior knowledge; simulates an external attacker starting from nothing; most realistic but potentially least thorough. **White box** — full knowledge (source code, architecture, credentials); most thorough coverage; less realistic as attack simulation. **Grey box** — partial knowledge (e.g. user-level credentials, some documentation); good balance of realism and coverage; most common in practice.

---

**Q3:** What must a penetration tester always obtain before beginning a test?
> **A:** **Explicit written authorisation** — a signed Rules of Engagement document defining scope, permitted techniques, timing, emergency contacts, and data handling. Verbal permission is legally insufficient. Testing without written authorisation is criminal under the Computer Misuse Act 1990 (UK). The authorisation should also identify out-of-scope systems to prevent accidental damage to third-party or production systems.

---

**Q4:** What is OSINT and name three OSINT sources used in pen testing?
> **A:** **Open-Source Intelligence** — gathering information about a target from publicly available sources without directly interacting with their systems. Sources: **Shodan** (internet-connected devices, open ports, service banners); **theHarvester** (automated email, subdomain, IP harvesting from public sources); **LinkedIn** (employee names, roles, technology clues from job listings); **Google Dorks** (advanced Google queries to find exposed files, admin pages, sensitive info); **GitHub** (source code leaks, committed credentials).

---

**Q5:** What is Nmap and what is the purpose of the `-sV` and `-sC` flags?
> **A:** **Nmap** is the essential network scanning tool — discovers live hosts, open ports, and services. `-sV` performs **version detection** — probes open ports to determine what software and version is running (e.g. Apache 2.4.41, OpenSSH 7.9). `-sC` runs **default NSE scripts** — applies a set of standard Nmap scripts to perform basic vulnerability checks and gather additional information about each service.

---

**Q6:** What is Metasploit and what is a "payload" in this context?
> **A:** **Metasploit** is the most widely used penetration testing framework — it provides a database of exploits and tools for exploitation and post-exploitation. A **payload** is code that runs on the target *after* successful exploitation — it establishes the attacker's access. Examples: a reverse shell (target connects back to the attacker), Meterpreter (a full-featured interactive session providing file access, process manipulation, pivoting, and more).

---

**Q7:** What is Pass-the-Hash and what attack does it enable?
> **A:** **Pass-the-Hash (PtH)** is a lateral movement technique where an attacker uses a captured **NTLM password hash** to authenticate to other Windows systems — without needing to crack the hash to find the plaintext password. The Windows authentication protocol accepts the hash directly. Extracted using Mimikatz from LSASS memory. Countermeasure: Credential Guard (isolates LSASS); LAPS (unique local admin passwords per machine); disabling NTLM where possible.

---

**Q8:** What is privilege escalation and what are two common Linux escalation vectors?
> **A:** Privilege escalation elevates from a low-privilege to a higher-privilege (root/admin) account. Two common Linux vectors: (1) **SUID binaries** — executables with the SetUID bit run as their owner (often root) regardless of who executes them; if a SUID binary can be manipulated to run arbitrary commands, root access is gained. (2) **Sudo misconfiguration** — `sudo -l` reveals what commands the current user can run as root; if a misconfigured entry allows running an editor or interpreter, it can be used to get a root shell.

---

**Q9:** What is Burp Suite and why is it essential for web application testing?
> **A:** **Burp Suite** is an intercepting HTTP/HTTPS proxy that sits between the tester's browser and the target web application. It captures every request and response, allowing the tester to: inspect and modify requests before they're sent (change parameters, cookies, headers); replay modified requests; fuzz parameters with payloads (Intruder); scan for vulnerabilities automatically; decode/encode values. It makes testing dynamic web application behaviour — including authentication, session management, and input handling — practical.

---

**Q10:** What should every penetration test finding include in the report?
> **A:** Each finding should include: **Title** (clear name), **Severity** (Critical/High/Medium/Low), **CVSS Score**, **Affected systems** (specific IP/URL), **Description** (what it is and why it matters), **Evidence** (screenshots, request/response), **Steps to Reproduce** (exact replication steps), **Impact** (what an attacker achieves), **Recommendation** (specific, actionable fix), **References** (CVE IDs, OWASP links). The report is the final deliverable — quality writing is as important as quality testing.

---

**Q11:** What is the difference between a penetration test and a red team exercise?
> **A:** A **penetration test** has a defined technical scope, typically lasts days to weeks, the security team usually knows it's happening, and the goal is finding technical vulnerabilities. A **red team exercise** simulates a realistic, long-duration adversary campaign (weeks to months) across all attack vectors (technical, social, physical) toward a specific objective (e.g. "access the CFO's email"); the blue team does NOT know it's happening, testing their detection and response capabilities. Red team exercises test the whole security programme; pen tests test specific technical defences.

---

**Q12:** What is Kerberoasting?
> **A:** A lateral movement/privilege escalation technique in Active Directory environments. Any authenticated domain user can request a **Kerberos service ticket** for accounts registered with a Service Principal Name (SPN) — typically service accounts. The ticket is encrypted with the service account's password hash. The attacker captures this ticket and cracks it offline using a dictionary or brute force attack. If the service account has a weak password, the plaintext is recovered, potentially granting elevated AD access. Defence: strong, long random passwords for service accounts; managed service accounts.

---

*Total: 12 flashcards*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
