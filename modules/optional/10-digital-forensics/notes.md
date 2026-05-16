# Optional Module 10: Digital Forensics 🔍

> **Beginner note:** Digital forensics is about investigating cyber incidents and crimes using scientific methods. Think of it like detective work, but for computers. When something goes wrong — a breach, ransomware, insider theft — forensics investigators piece together what happened, how, and who was responsible.

---

## Table of Contents
1. [What is Digital Forensics?](#1-what-is-digital-forensics)
2. [Forensic Principles](#2-forensic-principles)
3. [The Investigation Process](#3-the-investigation-process)
4. [Disk Forensics](#4-disk-forensics)
5. [Memory Forensics](#5-memory-forensics)
6. [Network Forensics](#6-network-forensics)
7. [Log Analysis](#7-log-analysis)
8. [Incident Response and Forensics](#8-incident-response-and-forensics)
9. [Anti-Forensics](#9-anti-forensics)
10. [Legal and Ethical Considerations](#10-legal-and-ethical-considerations)

---

## 1. What is Digital Forensics?

**Digital forensics** is the application of scientific methods and procedures to collect, preserve, analyse, and present digital evidence in a way that is legally sound and admissible in court.

### Sub-disciplines

| Sub-discipline | Focus |
|---------------|-------|
| **Disk/File System Forensics** | Analysis of storage media (hard drives, SSDs, USB drives) |
| **Memory Forensics** | Analysis of volatile RAM contents |
| **Network Forensics** | Analysis of network traffic captures and logs |
| **Mobile Forensics** | Investigation of smartphones, tablets, wearables |
| **Log Forensics** | Analysis of application, OS, and security logs |
| **Malware Forensics** | Analysing malicious code structure and behaviour |
| **Cloud Forensics** | Investigating incidents in cloud environments |

### Why Forensics Matters
- **Incident response:** Understand what happened during a breach to contain and remediate effectively
- **Legal proceedings:** Provide evidence admissible in criminal prosecution or civil litigation
- **Regulatory compliance:** Demonstrate due diligence; provide evidence of breach scope for regulatory reporting
- **Internal investigations:** Investigate suspected insider threats, policy violations
- **Learning:** Understand attack methods to improve future defences

---

## 2. Forensic Principles

### The Locard Exchange Principle
Every contact leaves a trace. When an attacker interacts with a system, they inevitably leave evidence — and potentially take some away (logged activity, modified files, network connections). Digital forensics leverages these traces.

### Core Forensic Principles

**1. Preserve the Evidence**
Never work directly on original evidence. Create a forensic image (exact bit-for-bit copy) and work on the copy. If you modify the original, you may taint or destroy evidence and potentially render it inadmissible.

**2. Chain of Custody**
Document every person who has handled the evidence, when, and what they did. A gap in chain of custody can invalidate evidence in legal proceedings. Use evidence bags, tamper-evident seals, and detailed logs.

**3. Integrity Verification**
Hash the original evidence (SHA-256) before and after imaging. If hashes match, the evidence is unmodified. Present hash values as evidence of integrity.

**4. Document Everything**
Write down every step, tool used, and finding. Forensic notes may become court exhibits. If it's not documented, it didn't happen in a legal context.

**5. Use Validated Tools**
Use forensic tools with known, validated behaviour. Tools like FTK (Forensic Toolkit) and Autopsy have been validated and are court-accepted. Understand what each tool does so you can explain its outputs.

**6. Least Privilege on Evidence**
Use write blockers to prevent accidental modification of storage media during imaging. Hardware write blockers are preferred — they physically prevent any write commands reaching the drive.

---

## 3. The Investigation Process

### ACPO (Association of Chief Police Officers) Principles (UK)
Four core principles from the ACPO Good Practice Guide for Digital Evidence:
1. No action taken by law enforcement or their agents should change data held on a computer or storage media that may subsequently be relied upon in court
2. In circumstances where a person finds it necessary to access original data, that person must be competent to do so and give evidence explaining the relevance and implications
3. An audit trail of all processes applied to digital evidence should be created and preserved
4. The person in charge of the investigation has overall responsibility for ensuring that the law and these principles are adhered to

### Investigation Steps

```
Identification → Preservation → Collection → Examination → Analysis → Presentation
```

**1. Identification**
Identify potential evidence sources: which systems are involved? What types of data might be relevant? Consider: computers, servers, mobile devices, network infrastructure, cloud services, backup systems, CCTV.

**2. Preservation**
Prevent alteration of evidence. For live systems: consider whether to pull the plug (stops malware; preserves disk state but loses RAM contents) or capture memory first then image the disk. For network evidence: preserve packet captures and logs before they rotate.

**3. Collection**
Create forensic images using write-blocked media. For live systems, use memory acquisition tools (Magnet RAM Capture, WinPmem) before imaging disks. Collect logs from SIEM, firewalls, and directory services.

**4. Examination**
Apply forensic tools to acquired images to extract data: carved files, deleted files, metadata, browser history, registry hives, event logs, artefacts.

**5. Analysis**
Interpret the extracted data in the context of the investigation. Build a timeline. Identify indicators of compromise. Determine what happened and when.

**6. Presentation**
Produce a clear, accurate report suitable for the intended audience (technical report for security team; executive summary for management; formal statement for legal proceedings).

---

## 4. Disk Forensics

### Forensic Imaging
Creating a **forensic image** — a bit-for-bit exact copy of a storage device, including all allocated space, unallocated space, slack space, and deleted files.

**Tools:**
- **dd** — Unix command-line tool; `dd if=/dev/sda of=image.dd` — creates a raw image
- **FTK Imager** — widely used graphical tool; creates E01, AFF, raw formats; verifies hash automatically
- **Guymager** — Linux-based graphical imager

**Hash verification:**
```
SHA-256 of original drive: a1b2c3d4...
SHA-256 of image file:     a1b2c3d4...  ← must match
```

### File System Concepts

**Allocated vs. Unallocated Space**
- **Allocated space:** Sectors currently in use by active files. The file system knows about these files.
- **Unallocated space:** Sectors not currently assigned to any file. May contain remnants of previously deleted files.
- **Slack space:** The gap between the end of file data and the end of its last cluster. May contain fragments of previous data.

**What happens when you delete a file?**
On most file systems, "deleting" a file simply marks the space as available — it doesn't overwrite the data. The file's directory entry is removed (or marked deleted), but the actual data remains until overwritten by new data. Forensic tools can often recover deleted files.

**File Carving**
When file system structures are damaged or overwritten, file carving can recover files by scanning raw bytes for known file headers and footers.

*Example:* JPEG files start with `FF D8 FF` and end with `FF D9`. A carving tool can find these patterns in unallocated space and extract the image data.

### Key Artefacts in Disk Forensics

**Windows Artefacts:**

| Artefact | Location | What It Shows |
|----------|---------|--------------|
| **Event Logs** | `C:\Windows\System32\winevt\Logs\` | System events, logins, policy changes |
| **Registry** | `HKLM\`, `HKCU\` hives in `C:\Windows\System32\config\` | System config, installed software, run keys (persistence), user activity |
| **$MFT (Master File Table)** | NTFS root | Record of every file's creation, modification, and access timestamps |
| **Prefetch files** | `C:\Windows\Prefetch\` | Evidence of program execution (even deleted programs) |
| **LNK files** | `%APPDATA%\Microsoft\Windows\Recent\` | Recently accessed files — provides access history even if original deleted |
| **Browser history** | Various browser profile folders | Sites visited, downloads, searches |
| **ShimCache** | Registry `SYSTEM` hive | Record of executable files on the system |
| **AmCache** | `C:\Windows\AppCompat\Programs\Amcache.hve` | Hash and metadata of recently executed programs |
| **Volume Shadow Copies** | VSS snapshots | Previous versions of files — may contain data attackers deleted |

**Linux Artefacts:**

| Artefact | Location | What It Shows |
|----------|---------|--------------|
| **Syslog** | `/var/log/syslog` or `/var/log/messages` | System events |
| **Auth log** | `/var/log/auth.log` | Authentication events (SSH logins, sudo use) |
| **Bash history** | `~/.bash_history` | Commands typed (can be cleared) |
| **Cron jobs** | `/etc/cron*`, `/var/spool/cron/` | Scheduled tasks (persistence mechanism) |
| **proc filesystem** | `/proc/` | Live process information (volatile — memory forensics) |

### Timestamps (MACB)
For each file, forensic tools record four timestamps:
- **M** — Modified: when file content was last changed
- **A** — Accessed: when file was last opened
- **C** — Changed: when file metadata (permissions, etc.) was last changed
- **B** — Birth: when file was created

**Timeline analysis:** Building a chronological picture of file system events helps reconstruct an attack sequence. Note: attackers can forge timestamps ("timestomping") — always corroborate with multiple evidence sources.

---

## 5. Memory Forensics

### Why Memory Forensics?

Running memory (RAM) contains information that is never written to disk:
- Active processes (including malware injected into legitimate processes)
- Network connections (open, established, closed)
- Encryption keys in use
- User credentials (passwords, Kerberos tickets)
- Running malware code
- Command history
- Registry hives loaded into memory

Memory is **volatile** — lost when the system powers off. Capturing memory must happen before any shutdown.

### Memory Acquisition

**Live acquisition tools:**
- **Magnet RAM Capture** (Windows, free)
- **WinPmem** (Windows, open source)
- **LiME (Linux Memory Extractor)** — kernel module loaded to dump Linux memory
- **osxpmem** — macOS memory capture

Capture output is a raw memory image (.raw, .mem, .dmp).

### Memory Analysis with Volatility

**Volatility** is the leading open-source memory forensics framework. It analyses memory images to extract artefacts.

Key Volatility plugins:

| Plugin | What It Shows |
|--------|--------------|
| `pslist` / `pstree` | Running processes and their parent-child relationships |
| `cmdline` | Command-line arguments for each process |
| `netscan` | Network connections (including recently closed) |
| `filescan` | Files open in process handles |
| `dlllist` | DLLs loaded by each process |
| `malfind` | Find memory regions with executable code not mapped to known files (injected code) |
| `hivelist` | Registry hives loaded in memory |
| `lsadump` | Extract LSA secrets (may include cached credentials) |

### Memory Forensics Investigation Questions

1. **What processes were running?** — Look for unusual processes, misspelled process names (svchost.exe vs svch0st.exe), processes running from unexpected locations
2. **What network connections existed?** — External connections, unusual ports, connections to known bad IPs
3. **Was code injected into legitimate processes?** — `malfind` detects memory regions with executable code that don't correspond to any legitimate file
4. **What credentials were in memory?** — Password hashes, Kerberos tickets, plaintext credentials in some configurations

---

## 6. Network Forensics

### What is Network Forensics?
Capturing and analysing network traffic to reconstruct communications, detect attacks, and understand data flows during an incident.

### Packet Capture

**Wireshark** is the most commonly used packet analysis tool — it captures and decodes network packets, showing all layers of the protocol stack.

Key capabilities:
- Filter by IP, protocol, port, content
- Follow a TCP stream to reconstruct a conversation
- Decode protocols automatically
- Statistics on conversations, protocol usage

**tcpdump** — command-line packet capture tool for Linux. Captures to .pcap files for later analysis in Wireshark.

### NetFlow Analysis
Full packet capture requires enormous storage. **NetFlow/IPFIX** records metadata about flows without full content:
- Source/destination IP and port
- Protocol
- Volume (bytes, packets)
- Timestamps

Useful for: identifying which systems communicated, data exfiltration volumes, unusual connection patterns.

### What to Look For in Network Forensics

| Investigation | What to Examine |
|--------------|----------------|
| **Malware C2 communication** | Unusual outbound connections; beaconing patterns (regular intervals); connections to low-reputation IPs/domains; unusual protocols on standard ports (e.g. HTTPS on port 443 to an unrecognised IP) |
| **Data exfiltration** | Large outbound data transfers; connections to cloud storage or external servers; DNS tunnelling (unusually long DNS queries) |
| **Lateral movement** | SMB connections between workstations; unusual RDP connections; WMI or PsExec traffic |
| **Initial access** | Web traffic around the initial compromise time; email attachment downloads; exploit traffic |

### DNS Forensics
DNS logs are particularly valuable because:
- Nearly all network communication involves DNS lookups
- Malware often makes distinctive DNS queries (DGA — domain generation algorithm traffic)
- DNS tunnelling leaves characteristic query patterns (long, high-entropy subdomain strings)
- DNS provides a timeline of what domains were accessed even when HTTPS content is encrypted

---

## 7. Log Analysis

### Why Logs Matter
Logs are often the primary evidence source in forensic investigations. They record who did what, when, and from where.

### Key Log Sources

| Source | Events Recorded |
|--------|----------------|
| **Windows Event Logs** | Logins (4624, 4625, 4648), account changes (4720, 4732), privilege use, process creation (4688) |
| **Active Directory Logs** | Authentication, group membership changes, account lockouts, Kerberos events |
| **Web Server Logs** | HTTP requests (URL, method, status code, source IP, user agent, timestamp) |
| **Firewall Logs** | Allowed/blocked connections, port scans |
| **DNS Server Logs** | Domain resolution requests and responses |
| **DHCP Logs** | IP address assignments — maps IPs to devices at a point in time |
| **VPN/Remote Access Logs** | Authentication, session duration, data transferred |
| **Authentication (RADIUS/LDAP)** | Login attempts, success/failure |
| **Email Server Logs** | Message delivery, spam filtering, attachment analysis |

### Windows Event IDs to Know

| Event ID | Description |
|----------|------------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Logon attempt using explicit credentials |
| 4672 | Special privileges assigned to new logon |
| 4698 | Scheduled task created |
| 4720 | User account created |
| 4732 | Member added to security-enabled local group |
| 4688 | Process created (requires audit policy) |
| 4697 | Service installed in the system |

### Log Analysis Challenges
- **Volume:** Large organisations generate billions of log events per day
- **Correlation:** An attack spans multiple systems; matching events across different logs requires timestamps synchronised via NTP
- **Log tampering:** Attackers may clear or modify logs to hide their tracks (Event ID 1102: Security event log cleared)
- **Retention:** Logs must be retained long enough — most attacks aren't detected immediately; 12 months minimum is typical
- **Centralisation:** Logs dispersed across hundreds of systems are hard to correlate; SIEM centralises them

---

## 8. Incident Response and Forensics

### The Relationship Between IR and Forensics
Incident response and forensics are closely related:
- **IR** focuses on containing the threat and restoring operations quickly
- **Forensics** focuses on understanding exactly what happened and preserving evidence

These objectives can conflict: IR may want to wipe and rebuild affected systems immediately; forensics needs to preserve those systems for analysis. Organisations must decide upfront how to balance speed vs. evidence preservation.

### Forensics-First vs. IR-First
- **Critical infrastructure, criminal matters:** Forensics-first — preserve evidence before remediation; investigation needed for prosecution or regulatory reporting
- **Business operations priority:** IR-first — restore operations; collect as much evidence as possible but prioritise recovery
- **Best practice:** Capture memory image and disk image before rebuilding; gives both preservation AND allows rapid remediation

### DFIR (Digital Forensics and Incident Response)
Modern practice often integrates both disciplines. DFIR teams:
- Respond to incidents
- Collect forensic evidence during response
- Analyse evidence to understand attack scope and method
- Support legal and regulatory requirements
- Provide threat intelligence feedback to improve defences

### Indicators of Compromise (IoCs) and Indicators of Attack (IoAs)
- **IoC:** Evidence that a compromise has occurred — specific, observable artefacts (file hash, IP address, registry key, malware filename). Useful for detection after the fact.
- **IoA:** Evidence that an attack is in progress — behavioural patterns (process execution, network communication patterns, privilege escalation sequences). More forward-looking; can detect novel attacks.

---

## 9. Anti-Forensics

Attackers actively try to hinder forensic investigation.

### Common Anti-Forensics Techniques

| Technique | How It Works | Forensic Countermeasure |
|-----------|-------------|------------------------|
| **Log clearing** | Delete or clear event logs | Off-system log aggregation (SIEM) before attacker clears local logs |
| **Timestomping** | Modify file timestamps | Cross-reference with MFT, registry, prefetch — harder to fake all simultaneously |
| **Secure deletion** | Overwrite file content before deletion | May leave traces in unallocated space; overwrite patterns detectable |
| **Encryption** | Encrypt files/communications | Memory forensics may recover encryption keys; network forensics may capture pre-encryption traffic |
| **Steganography** | Hide data within innocent-looking files | Specialised detection tools; statistical analysis |
| **Fileless malware** | Execute entirely in memory | Memory forensics captures running code; network forensics captures C2 traffic |
| **Living off the land (LotL)** | Use legitimate tools (PowerShell, WMI) | Behavioural analysis; PowerShell script block logging |
| **Anti-VM** | Detect sandbox environments and lie dormant | Bare-metal analysis; environmental camouflage |

---

## 10. Legal and Ethical Considerations

### Admissibility of Digital Evidence
For evidence to be admissible in legal proceedings:
- **Authenticity:** Prove the evidence is what you claim it is (hash verification)
- **Integrity:** Demonstrate it hasn't been tampered with (chain of custody, hash throughout)
- **Reliability:** The tools and methods used are sound and validated
- **Best evidence rule:** Original or best available copy should be presented

### Legal Authority to Investigate
Before collecting evidence from systems:
- In corporate environments: explicit authorisation from appropriate management; evidence that investigation falls within acceptable use policy and employment contract
- For law enforcement: appropriate warrant or authority
- For third-party systems (cloud, ISP): legal process (court order, warrant) or explicit consent

### Privacy Considerations
Digital forensics on employee devices may collect personal communications, health information, or other private data. Investigators must:
- Scope the investigation appropriately (don't collect everything if only specific data is needed)
- Handle personal data in compliance with GDPR
- Treat sensitive personal data (health, sexual orientation, religion) with heightened care
- Maintain professional confidentiality — only share findings with those with a need to know

### Expert Witness
A forensic investigator may need to give evidence in court as an expert witness. Requirements:
- Objective, impartial — an expert's duty is to the court, not their employer
- Clearly distinguish between facts (observed evidence) and opinion (interpretation)
- Explain technical findings in terms a non-technical judge or jury can understand
- Be prepared to have methodology challenged by opposing experts

---

## 📌 Summary

- **Forensic principles:** Preserve originals, work on copies, verify with hashes, maintain chain of custody, document everything
- **Investigation process:** Identification → Preservation → Collection → Examination → Analysis → Presentation
- **Disk forensics:** Unallocated space may contain deleted files; Windows artefacts (registry, prefetch, event logs) are key evidence sources
- **Memory forensics:** Captures running processes, network connections, injected malware, and credentials invisible in disk analysis
- **Network forensics:** Packet captures and NetFlow reconstruct communications; DNS logs are particularly valuable
- **Log analysis:** Windows Event IDs, firewall logs, DNS logs — centralise in SIEM to enable cross-system correlation
- **Anti-forensics:** Attackers try to destroy evidence; mitigate by centralising logs offsite, capturing memory early
- **Legal:** Admissibility requires authenticity, integrity, and sound methodology; always obtain legal authority to investigate

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Penetration Testing →](../09-penetration-testing/notes.md)
