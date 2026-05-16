# 🃏 Computer Security Flashcards

---

**Q1:** What are the three components of the CIA Triad?
> **A:** **Confidentiality** (only authorised parties can access data), **Integrity** (data is accurate and unmodified), **Availability** (systems work when needed). Every security control maps back to protecting one or more of these.

---

**Q2:** What is the Principle of Least Privilege?
> **A:** Every user, process, and system component should have only the **minimum permissions** necessary to perform its function — nothing more. This limits the blast radius if an account is compromised or a process behaves maliciously.

---

**Q3:** What is ASLR and what attack does it defend against?
> **A:** **Address Space Layout Randomisation** randomises the memory addresses of key program components (stack, heap, libraries) each time a program runs. It defends against **buffer overflow exploits** that rely on knowing where to redirect execution — if addresses are random, the attacker can't reliably target them.

---

**Q4:** What is a stack canary?
> **A:** A **stack canary** is a random value placed on the stack just before the return address before a function executes. Before the function returns, the runtime checks that the canary value is unchanged. If a buffer overflow overwrites it, the mismatch is detected and the program terminates rather than executing attacker code.

---

**Q5:** What is a buffer overflow and how does it enable code execution?
> **A:** A buffer overflow occurs when a program writes more data into a fixed-size memory buffer than it can hold, overwriting adjacent memory. If the overwritten memory includes a **return address** on the stack, an attacker can replace it with the address of malicious shellcode, causing the program to execute the attacker's code with the program's privileges.

---

**Q6:** What is SQL injection and how is it prevented?
> **A:** SQL injection inserts malicious SQL code into input fields that are concatenated into database queries, allowing attackers to read/modify/delete data or bypass authentication. Prevention: use **parameterised queries / prepared statements** where user input is passed as data, never as part of the query structure. Also: input validation and least-privilege database accounts.

---

**Q7:** What is XSS (Cross-Site Scripting) and what are its three types?
> **A:** XSS injects malicious JavaScript into web pages viewed by other users. Types: (1) **Reflected** — script in URL, reflected in response, runs immediately. (2) **Stored** — script persisted in database, runs for every visitor. (3) **DOM-based** — client-side script handles input unsafely without any server involvement. Prevention: output encoding, Content Security Policy (CSP), HTTPOnly cookies.

---

**Q8:** What is CSRF and what is the standard defence?
> **A:** **Cross-Site Request Forgery** tricks a logged-in user's browser into making unintended requests to another site, exploiting the fact that browsers automatically include cookies. Standard defence: **CSRF tokens** — unique unpredictable values included in forms and verified server-side. Since the attacker can't read the token from another origin, they can't forge valid requests.

---

**Q9:** What is the STRIDE threat model?
> **A:** STRIDE is a threat categorisation used in threat modelling: **S**poofing (identity), **T**ampering (data), **R**epudiation (denying actions), **I**nformation Disclosure (data leakage), **D**enial of Service (availability), **E**levation of Privilege (gaining higher access). Each letter represents a threat type and corresponding violated security property.

---

**Q10:** What is the difference between DAC, MAC, and RBAC?
> **A:** **DAC (Discretionary)** — resource owner controls access (e.g. Unix file permissions). **MAC (Mandatory)** — system enforces access based on labels/classifications regardless of owner wishes (e.g. military systems, SELinux). **RBAC (Role-Based)** — access determined by job role, not individual identity (e.g. "HR manager" role gets HR system access).

---

**Q11:** What is a zero-day vulnerability?
> **A:** A vulnerability that is **unknown to the vendor**, meaning no patch exists yet. Extremely valuable to attackers because defenders cannot simply "install the patch." Defence relies on layered controls: network segmentation, anomaly detection, and behavioural monitoring to catch unusual activity even without a specific signature.

---

**Q12:** What is the difference between a virus and a worm?
> **A:** A **virus** requires a host file to attach to and user action (e.g. running the infected file) to spread. A **worm** is self-contained and self-propagating — it spreads automatically across networks without requiring a host file or user interaction (e.g. by exploiting a network service vulnerability).

---

**Q13:** What is ransomware and what is the most important defence?
> **A:** Ransomware encrypts victims' files and demands payment for the decryption key. Modern ransomware also exfiltrates data for "double extortion." The **most important defence is maintained, tested, offline backups** — separate from the network so ransomware can't encrypt them. Other key defences: network segmentation, MFA, patching, and EDR.

---

**Q14:** What are the three authentication factors and which combinations create MFA?
> **A:** (1) **Something you know** (password, PIN). (2) **Something you have** (OTP token, smart card, phone). (3) **Something you are** (biometric — fingerprint, face). **MFA requires two or more different factor types** — two passwords is not MFA. Example: password (know) + SMS code (have) = MFA.

---

**Q15:** What is TOCTOU and what type of vulnerability is it?
> **A:** **Time-of-Check to Time-of-Use** is a **race condition** vulnerability. A program checks a resource (e.g. file permissions), then uses it — but an attacker changes the resource between the check and use. Example: check that a symlink points to a safe file, then follow it — attacker swaps the symlink to point to `/etc/passwd` in between. Mitigation: atomic operations that combine check and use.

---

**Q16:** What is the difference between SAST and DAST?
> **A:** **SAST (Static Analysis)** analyses source code without running it — finds issues like SQLi patterns, hard-coded secrets, unsafe function calls. **DAST (Dynamic Analysis)** tests the running application by sending attack payloads — finds runtime vulnerabilities. Both are complementary and should be used together in a DevSecOps pipeline.

---

**Q17:** What is a rootkit?
> **A:** Malware designed to **hide itself and other malware** deep within the operating system — often modifying kernel functions, system call tables, or bootloaders. Very difficult to detect from within a running OS because the OS's own tools are compromised. Detection requires booting from trusted media or using hypervisor-based detection.

---

**Q18:** What is disk encryption and why isn't it sufficient alone?
> **A:** Disk encryption (e.g. BitLocker, FileVault) encrypts all data on a drive, protecting against **physical theft** — an attacker who steals a laptop gets only encrypted data. However, it doesn't protect data while the system is running (encryption is transparent to the logged-in user). Doesn't protect against network attacks, malware, or compromised accounts.

---

**Q19:** What is CVSS and why does it matter?
> **A:** The **Common Vulnerability Scoring System** rates vulnerability severity on a 0–10 scale based on factors including attack vector (network/local), attack complexity, required privileges, user interaction, and impact on CIA. Helps organisations **prioritise patching** — a CVSS 9.8 needs immediate attention; a CVSS 3.2 can be scheduled. Works alongside CVE identifiers.

---

**Q20:** What are fileless malware attacks and why are they harder to detect?
> **A:** Fileless malware runs entirely **in memory** without writing files to disk, often injecting code into legitimate processes (e.g. PowerShell, WMI). Traditional signature-based antivirus relies on scanning files — with no files to scan, it can't detect fileless malware. Detection requires **behavioural analysis** (EDR), monitoring memory, and logging PowerShell/WMI activity.

---

*Total: 20 flashcards | Practice until all answers feel immediate*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
