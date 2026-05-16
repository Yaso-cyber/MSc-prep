# 📝 Digital Forensics – Practice Exam

> Allow approximately 90 minutes. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
You have been called to investigate a suspected insider data theft at a law firm. An employee is suspected of copying confidential client files to an external USB drive before resigning. The employee's computer is currently switched off. Describe the forensic process you would follow, explaining what evidence you would prioritise and why.

<details>
<summary>📋 Model Answer</summary>

**Authorisation and Documentation (1 mark)**
Before touching anything: obtain written authorisation from management and legal counsel; confirm the investigation falls within the acceptable use policy and employment contract (establishes legal basis); document the scene (photograph computer, note its state — off); record date, time, and all attending investigators.

**Forensic Imaging (2 marks)**
Since the computer is off, start with disk imaging (no memory to capture). Connect a hardware write blocker to the hard drive; use FTK Imager to create a forensic image (E01 or raw format). Record SHA-256 hashes of: (a) the source drive, (b) the resulting image. These hashes prove the image is an exact copy. Store the original drive securely sealed; conduct all analysis on the image copy.

**Priority Evidence for USB/File Exfiltration (3 marks)**

1. **USB artefacts:** The Windows Registry `SYSTEM\CurrentControlSet\Enum\USBSTOR` key records every USB device ever connected (device type, serial number, first connection, last connection). Paired with `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2`, this shows when the device was mounted. This is primary evidence that a USB was used.

2. **File access artefacts:** `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs` and LNK files in the Recent folder show recently accessed files — evidence of which client files the employee accessed. The MFT ($MFT) shows file creation, modification, and access timestamps — look for timestamps matching known USB connection times.

3. **Prefetch and execution evidence:** If the employee used file-copying utilities or other tools, Prefetch files (`C:\Windows\Prefetch`) show what programs were executed and when. Shellbags (registry artefacts) show which folders were browsed even if files are deleted.

4. **Application logs:** If files were accessed via specific applications (case management software), their logs may record access. Check SharePoint/DMS access logs if files were document-management-hosted.

**Timeline Construction (1 mark)**
Build a chronological timeline correlating: USB first/last connection times (registry), file access times (LNK, MFT, RecentDocs), program execution (prefetch). This narrative — "at 16:45 on date X, USB device [serial] was connected; between 16:47 and 17:03, these 47 client files were accessed; device was removed at 17:05" — is compelling evidence.

**Reporting (1 mark)**
Produce a forensic report documenting methodology, tools (with versions), findings, and the evidence basis for each finding. Clearly separate observed facts from inference/opinion. The report must withstand scrutiny if challenged by a defence expert.

</details>

---

### Q2 (6 marks)
Explain the purpose of memory forensics. A security analyst has captured a memory image from a Windows server believed to be compromised. Describe three specific Volatility analysis steps they should perform and what each would reveal.

<details>
<summary>📋 Model Answer</summary>

**Purpose of Memory Forensics (1 mark)**
Memory forensics analyses the volatile RAM contents of a running (or recently running) system to find evidence that is never written to disk: active processes (including fileless malware and code injected into legitimate processes), live network connections, encryption keys, cached credentials, and command execution history. Without memory capture, this evidence is permanently lost when the system shuts down.

**Step 1: Process Analysis — `pslist`/`pstree`/`psscan` (1.5 marks)**
Lists all running processes with their PIDs, parent PIDs, and start times. Looking for: processes with misspelled names impersonating legitimate ones (e.g. `svch0st.exe`, `lsas.exe`); processes running from unusual paths (`svchost.exe` from `C:\Users\temp\` rather than `C:\Windows\System32\`); unexpected parent-child relationships (e.g. `word.exe` spawning `cmd.exe` — indicates macro-based initial access); `psscan` can find processes hidden by rootkits that `pslist` misses.

**Step 2: Network Connections — `netscan`/`connections` (1.5 marks)**
Lists all current and recently closed network connections with local/remote IPs, ports, and owning process. Reveals: outbound connections to unknown/malicious IPs; processes making unexpected network connections (e.g. `notepad.exe` with an outbound TCP connection — indicates process injection); beaconing patterns (regular connections to C2 servers); connections on unusual ports or protocols.

**Step 3: Injected Code Detection — `malfind` (2 marks)**
Scans memory for regions that have executable permissions but are not mapped to any file on disk (indicating code injection). Fileless malware and process hollowing techniques inject malicious code into legitimate processes' memory space — it appears to run from `svchost.exe` but the actual code has no corresponding file. `malfind` identifies these suspicious memory regions and dumps the injected code for analysis. The dumped code can be hashed and submitted to VirusTotal or reverse-engineered to understand its function.

</details>

---

### Q3 (6 marks)
An organisation's web server has been compromised. As a forensic investigator, which log sources would you examine and what specific artefacts would you look for in each? Explain why each source is valuable.

<details>
<summary>📋 Model Answer</summary>

**Web Server Access Logs** (1.5 marks)
Contain every HTTP request: timestamp, source IP, request method, URL, HTTP status code, user agent, bytes transferred. Look for: SQL injection attempts (unusual characters in URLs: `' OR 1=1`); directory traversal (`../../../etc/passwd`); scanning activity (many 404 errors in sequence); successful exploitation (200 response to a malicious payload URL); webshell access (repeated requests to an unusual PHP/ASPX file, especially POST requests). Access logs provide the primary evidence of the initial attack vector.

**System/Application Event Logs** (1.5 marks)
Windows Event Logs or Linux syslog record OS-level activity. Look for: process creation events spawned by the web server process (IIS spawning cmd.exe, Apache spawning bash — indicates command injection/RCE); account creation (attacker creating persistence accounts); service installation; privilege escalation events. Process creation logging (Event ID 4688) must be enabled — not default in all Windows configurations.

**DNS Logs** (1.5 marks)
Records all DNS queries made by the server. Particularly valuable post-compromise: malware on the server will typically make DNS queries to resolve its C2 domain. Look for: queries to newly registered domains (typosquatting legitimate services); high-entropy domain names (DGA malware); repeated queries at regular intervals (beaconing); DNS tunnelling (unusually long subdomain strings used to exfiltrate data). DNS provides a record of external communications even when HTTPS content is encrypted.

**Firewall/Network Logs** (1.5 marks)
Records all allowed/blocked connections. Look for: outbound connections from the web server to unusual external IPs (indicates established C2); data volumes (large outbound transfers suggest exfiltration); connections to known malicious IPs/ASNs; protocol anomalies; lateral movement from the server to internal systems (the server should not initiate SMB connections to workstations). Correlating firewall timestamps with web server logs helps establish the exact sequence: attack → exploitation → C2 establishment.

</details>

---

## Section B – Essay Question

### Q4 (20 marks)
Anti-forensics techniques are increasingly used by sophisticated attackers to hinder investigation and attribution. Discuss three major anti-forensics techniques, explaining how each works, what evidence it destroys or conceals, and what countermeasures forensic investigators and security operations teams can use to mitigate the impact of each.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Introduction (2 marks)**
Anti-forensics encompasses techniques specifically designed to prevent, complicate, or mislead digital forensic investigation. As organisations improve forensic capabilities, attackers adapt — sophisticated threat actors (APTs, ransomware groups) now routinely use anti-forensics as part of their operational security. Effective defence requires understanding these techniques and implementing countermeasures proactively.

**Technique 1: Log Clearing and Tampering (6 marks)**
*How it works:* Attackers clear Windows Event Logs (using `wevtutil cl Security`, `Clear-EventLog`), delete bash/PowerShell history, and remove syslog entries. Event ID 1102 is generated when the Security log is cleared — ironic, but often the attacker clears it after. Log files may be modified directly if the attacker has sufficient privileges.

*Evidence destroyed:* Authentication events (who logged in), process execution history, account changes, network events recorded by the OS. Without logs, investigators cannot trace the attacker's actions on the system.

*Countermeasures:* **Centralised log forwarding to a SIEM** is the primary countermeasure — logs are streamed to a remote system in near-real-time. By the time an attacker clears local logs, entries already exist offsite. Use immutable logging: Azure Sentinel/Splunk with write-once storage; CloudTrail in AWS with S3 Object Lock. Alert immediately on Event ID 1102 (log clearing). UEBA/anomaly detection flags log gaps.

**Technique 2: Timestomping (6 marks)**
*How it works:* Attackers use tools (Metasploit modules, custom scripts) to modify file MACB timestamps — setting creation, modification, and access times to historical dates so malicious files blend in with legitimately old files. An attacker creates a backdoor on 1 May 2024 but sets its timestamp to 15 January 2019, making it appear to predate the incident.

*Evidence destroyed:* The ability to place malicious files in a timeline and correlate with other events. If timestamps are falsified, investigators may fail to identify newly created malware as part of the incident.

*Countermeasures:* NTFS stores timestamps in two places: $STANDARD_INFORMATION (what Explorer shows; what timestomping tools modify) and $FILE_NAME (less accessible; requires direct MFT manipulation to change). Discrepancies between these two sets of timestamps are a strong indicator of timestomping. Cross-reference with other evidence: prefetch files, registry timestamps (which timestomping doesn't modify), event log timestamps, and network connection timestamps. No single timestamp source should be trusted in isolation.

**Technique 3: Fileless Malware and Living off the Land (LotL) (6 marks)**
*How it works:* Fileless malware executes entirely in memory without writing files to disk, often by injecting into legitimate processes or using built-in OS tools (PowerShell, WMI, mshta.exe). Living off the Land uses legitimate system tools for malicious purposes — `wmic` for lateral movement, PowerShell for downloading payloads, certutil.exe for decoding malware. Because legitimate tools are used, file-based signatures don't trigger.

*Evidence destroyed:* Traditional filesystem artefacts — no malware files to find, no hash to match, no file system timestamps. Anti-virus and traditional forensics tools that rely on file system examination miss it entirely.

*Countermeasures:* **Memory forensics** (Volatility `malfind`) detects injected code in memory even without on-disk files. **PowerShell Script Block Logging** records the content of every PowerShell command executed, even obfuscated ones (after deobfuscation). **Sysmon (System Monitor)** provides detailed process creation, network connection, and file creation telemetry to SIEM. **Behavioural EDR tools** monitor process behaviour rather than files — detecting PowerShell spawning encoded commands from Office macros, for example. These countermeasures must be in place before an incident — retroactive installation doesn't help.

</details>

---

## Section C – Multiple Choice

**1.** What does the 'A' in MACB timestamps stand for?
- **A) Accessed** ✓
- B) Altered
- C) Archived
- D) Authenticated

**2.** Which tool is most commonly used for analysing memory images in digital forensics?
- A) Wireshark
- B) Autopsy
- **C) Volatility** ✓
- D) FTK Imager

**3.** Which Windows Event ID records a successful user logon?
- A) 4625
- **B) 4624** ✓
- C) 4688
- D) 1102

**4.** File carving differs from normal file recovery because it:
- A) Requires the file system to be intact
- B) Only works on NTFS file systems
- **C) Identifies files by their headers and footers without relying on file system metadata** ✓
- D) Requires a hardware write blocker

**5.** The primary purpose of a hardware write blocker is to:
- A) Speed up forensic imaging
- B) Decrypt encrypted drives for analysis
- **C) Prevent any write commands from reaching the original evidence drive** ✓
- D) Verify the hash of the forensic image

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next: Penetration Testing →](../09-penetration-testing/notes.md)**
