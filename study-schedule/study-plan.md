# 📅 16-Week MSc Information Security Study Plan

> **Designed for:** Complete beginners preparing for Royal Holloway MSc Information Security (September 2026 start)
> **Intensity:** ~15–20 hours/week | Adjust to your schedule
> **Goal:** Solid foundational knowledge across all core + chosen optional modules before day one

---

## 📋 How to Use This Plan

1. Each week has a primary topic plus a review/practice session
2. **Don't skip the practice sessions** — active recall (flashcards, practice exams) is more effective than re-reading notes
3. Mark each item as complete as you go — the sense of progress matters
4. If you fall behind, condense by doing just notes + flashcards (skip exam practice until your catch-up week)
5. The final two weeks are pure review and mock exam practice — resist the urge to skip these

---

## 🗓️ Weeks 1–4: Foundations

### Week 1 — Network Security Fundamentals

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: How Networks Work + OSI Model | [Network Security Notes](../modules/core/01-network-security/notes.md) §1–2 |
| Tue | Read: Core Protocols (DNS, HTTP, ARP, DHCP) + IP Addressing | Notes §3–4 |
| Wed | Read: TCP/UDP + Network Attacks (DoS, MitM, ARP Poisoning) | Notes §5–6 |
| Thu | Read: Firewalls + IDS/IPS + VPNs | Notes §7–9 |
| Fri | Read: Wireless Security + Zero Trust | Notes §10–11 |
| Sat | Flashcard session: all 20 cards until all correct | [Flashcards](../modules/core/01-network-security/flashcards.md) |
| Sun | Practice exam: attempt all questions | [Exam Practice](../modules/core/01-network-security/exam-practice.md) |

**Week 1 Goals:** Understand the OSI model layers, TCP three-way handshake, common protocols and their weaknesses, how firewalls work

---

### Week 2 — Cryptography Fundamentals

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: Core Concepts + Symmetric Encryption (AES, modes) | [Cryptography Notes](../modules/core/02-cryptography/notes.md) §1–3 |
| Tue | Read: Asymmetric Encryption (RSA, ECC, Diffie-Hellman) | Notes §4–5 |
| Wed | Read: Hash Functions + MACs | Notes §6–7 |
| Thu | Read: Digital Signatures + PKI + Certificates | Notes §8–9 |
| Fri | Read: TLS + Key Management + Post-Quantum | Notes §10–12 |
| Sat | Flashcard session: all 27 cards | [Flashcards](../modules/core/02-cryptography/flashcards.md) |
| Sun | Practice exam: attempt all questions | [Exam Practice](../modules/core/02-cryptography/exam-practice.md) |

**Week 2 Goals:** Explain symmetric vs asymmetric encryption, how TLS works, why password hashing needs Argon2, what digital signatures prove

---

### Week 3 — Computer Security

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: Security Fundamentals + OS Security | [Computer Security Notes](../modules/core/03-computer-security/notes.md) §1–2 |
| Tue | Read: Access Control models | Notes §3 |
| Wed | Read: Common Vulnerabilities (buffer overflows, integer overflows, race conditions) | Notes §4 |
| Thu | Read: Web Application Security (SQLi, XSS, CSRF, OWASP Top 10) | Notes §5 |
| Fri | Read: Malware + Secure Software Development + Authentication | Notes §6–8 |
| Sat | Flashcard session: all 20 cards | [Flashcards](../modules/core/03-computer-security/flashcards.md) |
| Sun | Practice exam: attempt all questions | [Exam Practice](../modules/core/03-computer-security/exam-practice.md) |

**Week 3 Goals:** Explain buffer overflows and defences, SQL injection exploitation and prevention, STRIDE threat model, OWASP Top 10

---

### Week 4 — Security Management

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: What is Security Management + Governance | [Security Management Notes](../modules/core/04-security-management/notes.md) §1–2 |
| Tue | Read: Risk Management (risk assessment, treatment, register) | Notes §3 |
| Wed | Read: Security Policies + ISO/IEC 27001 | Notes §4–5 |
| Thu | Read: NIST CSF + Legal/Regulatory (GDPR) | Notes §6–7 |
| Fri | Read: Security Awareness + Incident Management + BCP/DR | Notes §8–10 |
| Sat | Flashcard session: all 20 cards | [Flashcards](../modules/core/04-security-management/flashcards.md) |
| Sun | Practice exam: attempt all questions | [Exam Practice](../modules/core/04-security-management/exam-practice.md) |

**Week 4 Goals:** Understand the risk management cycle, ISO 27001 PDCA, GDPR obligations, incident response lifecycle, BCP vs DR

---

## 🗓️ Weeks 5–6: First Review and Consolidation

### Week 5 — Core Modules Deep Review

| Day | Activity |
|-----|---------|
| Mon | Re-do Week 1 flashcards; focus on any cards you got wrong |
| Tue | Re-do Week 2 flashcards; focus on any cards you got wrong |
| Wed | Re-do Week 3 flashcards; focus on any cards you got wrong |
| Thu | Re-do Week 4 flashcards; focus on any cards you got wrong |
| Fri | Re-read any notes sections you felt uncertain about |
| Sat | Cross-topic practice: how do concepts link? (e.g. cryptography in TLS → network security; GDPR → security management → incident response) |
| Sun | Rest or light reading |

### Week 6 — Mock Exam: Core Modules

| Day | Activity |
|-----|---------|
| Mon | Timed exam attempt: Network Security (2 hours) — don't look at answers first |
| Tue | Review answers; note gaps; re-read relevant notes sections |
| Wed | Timed exam attempt: Cryptography (2 hours) |
| Thu | Review answers; note gaps |
| Fri | Timed exam attempt: Computer Security (2 hours) |
| Sat | Review answers; note gaps |
| Sun | Timed exam attempt: Security Management (2 hours) + review |

---

## 🗓️ Weeks 7–11: Optional Modules (GRC, Cloud, AI Focus)

### Week 7 — Cloud Security

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: Cloud Computing Fundamentals + Service Models | [Cloud Security Notes](../modules/optional/05-cloud-security/notes.md) §1–2 |
| Tue | Read: Deployment Models + Shared Responsibility Model | Notes §3–4 |
| Wed | Read: IAM in the Cloud (in depth) | Notes §5 |
| Thu | Read: Data Security + Network Security in the Cloud | Notes §6–7 |
| Fri | Read: Cloud Threats + CSPM + Compliance + Zero Trust | Notes §8–11 |
| Sat | Flashcard session: all 12 cards | [Flashcards](../modules/optional/05-cloud-security/flashcards.md) |
| Sun | Practice exam | [Exam Practice](../modules/optional/05-cloud-security/exam-practice.md) |

**Week 7 Goals:** Shared Responsibility Model, IAM least privilege, common misconfigurations, CSPM, encryption at rest/transit

---

### Week 8 — AI & Machine Learning for Security

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: AI/ML Fundamentals (supervised, unsupervised, reinforcement) | [AI/ML Security Notes](../modules/optional/06-ai-ml-security/notes.md) §1 |
| Tue | Read: ML Techniques in Security (classification, clustering, anomaly detection, NLP) | Notes §2 |
| Wed | Read: AI-Powered Security Defences (IDS, malware detection, UEBA) | Notes §3 |
| Thu | Read: Adversarial Machine Learning (evasion, poisoning, extraction) | Notes §4 |
| Fri | Read: AI as Attack Tool + Privacy + LLMs + Ethics | Notes §5–8 |
| Sat | Flashcard session: all 12 cards | [Flashcards](../modules/optional/06-ai-ml-security/flashcards.md) |
| Sun | Practice exam | [Exam Practice](../modules/optional/06-ai-ml-security/exam-practice.md) |

**Week 8 Goals:** Adversarial ML attack types, AI-enhanced phishing/deepfakes, differential privacy, prompt injection, XAI

---

### Week 9 — Risk Management & GRC (Deep Dive)

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: What is GRC + Risk Management In Depth | [GRC Notes](../modules/optional/07-risk-management-grc/notes.md) §1–2 |
| Tue | Read: Risk Frameworks (ISO 31000, FAIR, OCTAVE, NIST RMF) | Notes §3 |
| Wed | Read: Security Controls + Control Frameworks (CIS Controls, NIST 800-53) | Notes §4 |
| Thu | Read: Compliance Management (PCI DSS, NIS2, Cyber Essentials, SOC 2) | Notes §5 |
| Fri | Read: Third-Party Risk + Security Auditing + GRC Tools + Metrics | Notes §6–9 |
| Sat | Flashcard session: all 14 cards | [Flashcards](../modules/optional/07-risk-management-grc/flashcards.md) |
| Sun | Practice exam (including ALE calculation) | [Exam Practice](../modules/optional/07-risk-management-grc/exam-practice.md) |

**Week 9 Goals:** Calculate ALE, explain ISO 27001 vs NIST CSF, TPRM process, compliance frameworks, GRC career paths

---

### Week 10 — Digital Forensics

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: What is Digital Forensics + Forensic Principles | [Forensics Notes](../modules/optional/08-digital-forensics/notes.md) §1–2 |
| Tue | Read: Investigation Process + Disk Forensics | Notes §3–4 |
| Wed | Read: Memory Forensics (Volatility) | Notes §5 |
| Thu | Read: Network Forensics + Log Analysis | Notes §6–7 |
| Fri | Read: IR & Forensics + Anti-Forensics + Legal Considerations | Notes §8–10 |
| Sat | Flashcard session: all 12 cards | [Flashcards](../modules/optional/08-digital-forensics/flashcards.md) |
| Sun | Practice exam | [Exam Practice](../modules/optional/08-digital-forensics/exam-practice.md) |

**Week 10 Goals:** Forensic chain of custody, disk vs memory forensics, key Windows artefacts, anti-forensics countermeasures

---

### Week 11 — Penetration Testing

| Day | Activity | Resource |
|-----|---------|---------|
| Mon | Read: What is Pen Testing + Types of Tests | [Pen Testing Notes](../modules/optional/09-penetration-testing/notes.md) §1–2 |
| Tue | Read: Methodology + Reconnaissance | Notes §3–4 |
| Wed | Read: Scanning/Enumeration + Exploitation | Notes §5–6 |
| Thu | Read: Post-Exploitation + Web Application Pen Testing | Notes §7–8 |
| Fri | Read: Reporting + Legal/Ethical Framework | Notes §9–10 |
| Sat | Flashcard session: all 12 cards | [Flashcards](../modules/optional/09-penetration-testing/flashcards.md) |
| Sun | Practice exam | [Exam Practice](../modules/optional/09-penetration-testing/exam-practice.md) |

**Week 11 Goals:** Pen test phases, black/grey/white box, Nmap usage, Metasploit concepts, legal requirements, report structure

---

## 🗓️ Weeks 12–13: Optional Modules Review

### Week 12 — Optional Module Flashcard Blitz

| Day | Activity |
|-----|---------|
| Mon | Cloud Security flashcards × 3 rounds |
| Tue | AI/ML Security flashcards × 3 rounds |
| Wed | GRC flashcards × 3 rounds |
| Thu | Digital Forensics flashcards × 3 rounds |
| Fri | Penetration Testing flashcards × 3 rounds |
| Sat | Mixed random review: pull cards from all modules |
| Sun | Identify weakest areas; schedule extra reading |

### Week 13 — Optional Module Mock Exams

| Day | Activity |
|-----|---------|
| Mon | Timed: Cloud Security exam (90 min) → review |
| Tue | Timed: AI/ML Security exam (90 min) → review |
| Wed | Timed: GRC exam (2 hours — includes ALE calculation) → review |
| Thu | Timed: Digital Forensics exam (90 min) → review |
| Fri | Timed: Penetration Testing exam (90 min) → review |
| Sat–Sun | Rest and note key gaps from exam reviews |

---

## 🗓️ Weeks 14–16: Final Integration and Mastery

### Week 14 — Cross-Module Integration

This week focuses on how concepts across modules connect — important for exam essays and real-world application.

| Day | Theme | Connection to Explore |
|-----|-------|----------------------|
| Mon | Cryptography × Network Security | How TLS works end-to-end; PKI enabling HTTPS; TLS 1.3 and PFS |
| Tue | Computer Security × Cloud Security | Shared responsibility for OS/app security; cloud-specific vulnerability classes |
| Wed | Security Management × GRC | How ISO 27001 ISMS implements risk management; policy hierarchy in practice |
| Thu | AI/ML × All Modules | AI in IDS (network), malware detection (computer), fraud detection (management), UEBA (forensics) |
| Fri | Forensics × Incident Response × Management | How forensics supports IR; evidence for regulators; GDPR breach reporting |
| Sat | Pen Testing × All Modules | How pen testers exploit network, web app, cloud, and Windows/Linux weaknesses |
| Sun | Write down 5 things you still feel uncertain about → address next week |

---

### Week 15 — Final Weakness Targeting

| Day | Activity |
|-----|---------|
| Mon | Re-read any notes sections from your Week 14 uncertainty list |
| Tue | Timed: Full core module exam (pick the one you found hardest) |
| Wed | Timed: Full optional module exam (pick the one you found hardest) |
| Thu | Mixed flashcard session — all modules combined |
| Fri | Essay practice: write a timed 20-mark essay answer without notes |
| Sat | Review that essay against the model answer; identify gaps |
| Sun | Light reading; rest |

---

### Week 16 — Final Consolidation Before September

| Day | Activity |
|-----|---------|
| Mon | All-module flashcard session: aim for 100% |
| Tue | Read through all exam practice model answers — check your understanding |
| Wed | Review the Resources Guide — explore any areas of particular interest |
| Thu | Write a one-page summary of each module from memory — then check |
| Fri | Light review; read news in cybersecurity (Krebs on Security, The Register, NCSC advisories) |
| Sat | Prepare your learning environment for university: note-taking tools, reading apps, study groups |
| Sun | Rest! You've earned it. 🎉 |

---

## 📊 Recommended Weekly Time Allocation

```
Core Reading (notes):      6–8 hours
Flashcard Practice:        2–3 hours
Exam Practice:             3–4 hours
Review / Additional:       2–3 hours
─────────────────────────────────────
Total:                    13–18 hours
```

---

## 🎯 Milestones

| Week | Milestone |
|------|----------|
| 4 | All four core modules studied once |
| 6 | All core module practice exams attempted |
| 11 | All optional modules studied once |
| 13 | All optional module practice exams attempted |
| 15 | Weakest areas re-studied and re-tested |
| 16 | Confident in all topics; ready for September 🎓 |

---

## 💡 Learning Tips

**Active recall beats passive reading.** After reading a section, close the notes and try to write down the key points from memory. Check what you missed. Repeat until you can recall everything.

**Spaced repetition.** Review flashcards multiple times, spacing out the sessions. The forgetting curve is real — reviewing after 1 day, then 3 days, then 1 week dramatically improves retention.

**Make connections.** Cybersecurity concepts don't exist in isolation. "How does this concept relate to something I already know?" deepens understanding and improves essay writing.

**Use analogies.** Good security professionals can explain complex concepts simply. Practise explaining each topic to someone who knows nothing about computers.

**Stay current.** The threat landscape changes constantly. Follow NCSC (ncsc.gov.uk), Krebs on Security, and the weekly ThreatPost/Bleeping Computer for real-world context to concepts you're studying.

---

👉 **[Recommended Resources →](../resources/recommended-resources.md)** | **[Back to README →](../README.md)**
