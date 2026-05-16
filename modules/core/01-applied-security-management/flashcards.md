# 🃏 Security Management Flashcards

---

**Q1:** What is the difference between governance and management in information security?
> **A:** **Governance** is the strategic direction set by leadership — it defines *what* should happen, who is accountable, and what the risk appetite is. **Management** is the operational implementation — *how* policies and controls are carried out day-to-day. Governance asks "Are we doing the right things?"; management asks "Are we doing things right?"

---

**Q2:** What does CISO stand for and what is their role?
> **A:** **Chief Information Security Officer** — the senior executive responsible for establishing and maintaining the organisation's information security vision, strategy, and programme. Reports to the CEO or CTO; translates technical security into business terms; advises the board on cyber risk; manages the security team and budget.

---

**Q3:** What are the four risk treatment options?
> **A:** (1) **Mitigate/Reduce** — implement controls to lower likelihood or impact. (2) **Accept** — acknowledge the risk and consciously decide to do nothing (suitable for low risks). (3) **Transfer** — shift financial impact to a third party (e.g. cyber insurance). (4) **Avoid** — eliminate the activity that generates the risk entirely. All residual risks after treatment should be documented and accepted by the asset owner.

---

**Q4:** What is the Risk = Threat × Vulnerability × Impact formula?
> **A:** Risk is a function of three components: the **threat** (what could harm us), the **vulnerability** (the weakness that could be exploited), and the **impact** (how bad it would be if exploited). Reducing any one of these reduces overall risk. This is why controls that reduce likelihood (patch a vulnerability) or impact (backup and recovery) both address risk.

---

**Q5:** What is a Risk Register?
> **A:** A documented record of all identified risks facing the organisation. For each risk, it records: description, likelihood rating, impact rating, risk score, current controls, treatment decision, risk owner, and review date. It's a living document — regularly reviewed and updated as risks, controls, and business context change.

---

**Q6:** What are the four levels of the policy hierarchy?
> **A:** From high to low specificity: (1) **Policy** — high-level statement of intent and direction. (2) **Standard** — specific, measurable requirements that must be met. (3) **Guideline** — recommended best practices (not mandatory). (4) **Procedure** — step-by-step operational instructions for specific tasks.

---

**Q7:** What is ISO/IEC 27001 and what does it certify?
> **A:** An international standard specifying requirements for an **Information Security Management System (ISMS)** — the set of policies, processes, and controls for managing information security risk. Organisations can achieve certification by undergoing a two-stage external audit demonstrating they have implemented and are operating an effective ISMS. Certification is valid for 3 years with annual surveillance audits.

---

**Q8:** What does the acronym PDCA stand for and how does it relate to ISO 27001?
> **A:** **Plan-Do-Check-Act** — a continual improvement cycle. In ISO 27001: Plan = establish the ISMS (risk assessment, select controls); Do = implement; Check = monitor, audit, measure effectiveness; Act = improve based on findings. This cycle ensures the ISMS doesn't become stale but continuously improves with the evolving threat landscape.

---

**Q9:** What are the six functions of the NIST Cybersecurity Framework 2.0?
> **A:** **Govern** (strategy, policy, accountability), **Identify** (assets, risks), **Protect** (safeguards), **Detect** (discover events), **Respond** (take action), **Recover** (restore capabilities). Memory: **GI-PRDR** ("GI – Please Defend and Recover"). GOVERN is new in v2.0; the original five were Identify, Protect, Detect, Respond, Recover.

---

**Q10:** What are the seven key data protection principles under GDPR?
> **A:** (1) Lawfulness, fairness, transparency. (2) Purpose limitation. (3) Data minimisation. (4) Accuracy. (5) Storage limitation. (6) Integrity and confidentiality (security). (7) Accountability. Memory: **LPAM SIA**.

---

**Q11:** What is the GDPR breach notification timeline?
> **A:** Personal data breaches that are likely to result in a risk to individuals' rights and freedoms must be reported to the relevant supervisory authority (e.g. the ICO in the UK) within **72 hours** of becoming aware. If individuals are at high risk, they must also be notified "without undue delay." Failure to notify can result in fines up to €10 million or 2% of global turnover.

---

**Q12:** What is an Information Security Management System (ISMS)?
> **A:** The **ISMS** is the complete framework an organisation uses to manage information security. It includes the scope definition, security policy, risk assessment methodology, risk treatment plan, Statement of Applicability, implemented controls, training programme, monitoring and review processes, and continual improvement activities. It's the "system" of ISO 27001.

---

**Q13:** What is the Statement of Applicability (SoA) in ISO 27001?
> **A:** The SoA is a document listing all controls from ISO 27001 Annex A. For each control, it states: Is it applicable? Is it implemented? If excluded, what is the justification? The SoA demonstrates that the organisation has considered all possible controls and made reasoned decisions. It is a required deliverable for ISO 27001 certification.

---

**Q14:** What is the difference between RTO and RPO?
> **A:** **RTO (Recovery Time Objective)** — the maximum acceptable time to restore a system or service after a disruption. **RPO (Recovery Point Objective)** — the maximum acceptable data loss measured in time (i.e., how old can the recovered data be?). Example: RTO = 4 hours (must be back online within 4 hours), RPO = 1 hour (can lose at most 1 hour of data, so backups every hour minimum).

---

**Q15:** What are the four phases of the NIST incident response lifecycle?
> **A:** (1) **Preparation** — IR plan, CSIRT team, playbooks, monitoring infrastructure. (2) **Detection and Analysis** — identify and understand the incident. (3) **Containment, Eradication, and Recovery** — limit damage, remove threat, restore operations. (4) **Post-Incident Activity** — lessons learned review, update plans and controls. The cycle feeds back — post-incident improvements enhance preparation.

---

**Q16:** What is the 3-2-1 backup rule?
> **A:** Keep **3** copies of data, on **2** different types of media, with **1** copy stored offsite (or offline/air-gapped). This protects against hardware failure (multiple copies), media-specific failure (different types), and site disasters or ransomware (offsite/air-gapped copy that can't be reached by an attacker).

---

**Q17:** What is the difference between a hot site, warm site, and cold site in disaster recovery?
> **A:** A **hot site** is a fully replicated, running secondary facility — failover takes minutes but costs the most. A **warm site** has hardware pre-installed but needs data restoration — hours to recover, moderate cost. A **cold site** is just a building/facility — everything needs to be installed from scratch — days or weeks to recover, lowest cost.

---

**Q18:** What is social engineering and name three techniques?
> **A:** Social engineering manipulates people rather than hacking technology, exploiting human psychology. Techniques include: **Phishing** (deceptive emails to steal credentials or deliver malware), **Vishing** (voice/phone phishing), **Smishing** (SMS phishing), **Pretexting** (fabricating a scenario to extract information), **Tailgating** (physically following someone through a secure door), **Baiting** (leaving infected USB drives where someone will find and use them).

---

**Q19:** What is data classification and why does it matter?
> **A:** Data classification assigns sensitivity labels to data (e.g. Confidential, Internal, Public) to ensure it receives appropriate protection proportional to its value and sensitivity. It matters because: not all data needs the same level of protection (wasted effort treating everything as top secret); different classifications trigger different handling rules (encryption, access controls, sharing restrictions); essential for compliance with regulations like GDPR (identifying personal data) and PCI DSS (cardholder data).

---

**Q20:** What is the Computer Misuse Act 1990 (UK) and what does it criminalise?
> **A:** A UK law covering computer-related crimes. Section 1: unauthorised access to computer material (basic hacking). Section 2: unauthorised access with intent to commit further offences. Section 3: unauthorised modification of computer material (malware deployment, data deletion). Section 3A: making or supplying tools for the above (dual-use tools like Metasploit in context). Relevance: penetration testers must have **explicit written authorisation** — verbal permission is not sufficient.

---

*Total: 20 flashcards | Review these weekly — they form the core GRC vocabulary*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
