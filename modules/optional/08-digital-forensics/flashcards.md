# 🃏 Digital Forensics Flashcards

---

**Q1:** What is the Locard Exchange Principle and how does it apply to digital forensics?
> **A:** "Every contact leaves a trace" — when two things interact, they exchange material. Digitally: when an attacker interacts with a system, they inevitably leave evidence (log entries, file modifications, network connections, memory artefacts) and may take things away (data exfiltrated). Forensic investigation seeks to find and interpret these traces to reconstruct what happened.

---

**Q2:** Why must forensic investigators never work on original evidence?
> **A:** Working on the original evidence risks inadvertently modifying it — even booting a system changes timestamps and may modify files. Modified evidence may be inadmissible in legal proceedings. Instead, investigators create a **forensic image** (exact bit-for-bit copy), verify it with a hash (SHA-256), and work exclusively on the copy. The original is sealed and stored securely to preserve its integrity.

---

**Q3:** What is chain of custody and why is it critical?
> **A:** Chain of custody is a documented record of every person who has handled a piece of evidence, when they handled it, and what they did with it. It's critical because: a break in chain of custody (unaccounted time or handler) can render evidence **inadmissible** in court, as the defence can argue the evidence was tampered with during the gap. Maintained through evidence logs, tamper-evident seals, and signed custody forms.

---

**Q4:** What is a forensic image and how is integrity verified?
> **A:** A forensic image is an exact **bit-for-bit copy** of a storage device, including all sectors (allocated, unallocated, slack space). Integrity is verified by hashing both the original device and the image with SHA-256 — if hashes match exactly, the image is an unmodified, complete copy. This hash is documented and re-verified whenever the image is accessed, proving it hasn't been altered.

---

**Q5:** What is a write blocker and why is it used?
> **A:** A write blocker (hardware or software) physically prevents any write commands from reaching a storage device, ensuring the original evidence cannot be accidentally modified during forensic imaging. Hardware write blockers are preferred because they operate at the hardware level independently of the software tools being used — a software bug or misconfigured tool cannot bypass a hardware write blocker.

---

**Q6:** What happens when a file is "deleted" on most file systems?
> **A:** "Deleting" typically marks the file's directory entry as removed and marks its storage sectors as **available** for reuse — the actual file data remains on the disk until those sectors are overwritten by new data. Forensic tools can often **recover deleted files** from unallocated space, particularly if the disk hasn't been heavily written since deletion. This is why secure deletion tools perform multiple overwrites.

---

**Q7:** What is file carving and when is it needed?
> **A:** File carving recovers files by scanning raw storage bytes for known **file headers and footers** (magic bytes) rather than relying on file system structures. Needed when: file system structures are damaged or overwritten; files were deleted and directory entries are gone; recovering files from unallocated space. Example: JPEG files start with `FF D8 FF` — a carver finds this pattern in unallocated space and extracts the image data up to the footer.

---

**Q8:** What does memory forensics reveal that disk forensics cannot?
> **A:** Memory forensics captures the **volatile state** of a running system — information that exists only in RAM and is never written to disk: active processes (including fileless malware and injected code); live network connections; encryption keys currently in use; cached credentials and Kerberos tickets; running malware code; command history. Without a memory capture, this evidence is permanently lost when the system is powered off.

---

**Q9:** What is Volatility and name three plugins?
> **A:** **Volatility** is the leading open-source memory forensics framework that analyses memory image files to extract artefacts. Key plugins: `pslist`/`pstree` (list running processes and parent-child relationships); `netscan` (network connections including recently closed); `malfind` (detect memory regions with executable code not mapped to known files — identifies code injection); `cmdline` (command-line arguments for each process); `lsadump` (extract cached credentials from LSA secrets).

---

**Q10:** What Windows Event IDs are most important for forensic investigation?
> **A:** Key Event IDs: **4624** (successful logon — who logged in, when, from where); **4625** (failed logon — brute force detection); **4648** (logon with explicit credentials — pass-the-hash, credential reuse); **4672** (special privileges assigned — admin/system logon); **4688** (process creation — what was run, requires audit policy enabled); **4720** (user account created); **4698** (scheduled task created — persistence); **1102** (security log cleared — possible attacker cover-up).

---

**Q11:** What is timestomping and how can investigators detect it?
> **A:** Timestomping is an **anti-forensics technique** where attackers modify a file's MACB timestamps (Modified, Accessed, Changed, Birth) to hide when they created or modified the file — making it blend in with legitimate older files. Detection: timestamps in the MFT may differ from timestamps shown in the file system (NTFS has both standard information and $FILE_NAME attribute timestamps); cross-reference with registry entries, prefetch files, event logs, and parent directory timestamps — harder to fake all simultaneously.

---

**Q12:** What are Indicators of Compromise (IoCs) and Indicators of Attack (IoAs)?
> **A:** **IoCs** are specific, observable artefacts that indicate a compromise has occurred: file hashes of known malware, IP addresses/domains of C2 servers, specific registry keys, file paths of malware. IoCs are retrospective — you know a compromise happened. **IoAs** are behavioural patterns indicating an attack in progress: process injection, unusual process execution chains, privilege escalation sequences, anomalous network communication. IoAs can detect novel attacks that don't match known IoC signatures. Modern threat detection uses both.

---

*Total: 12 flashcards*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
