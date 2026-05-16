# 📝 Security Management – Practice Exam

> Allow approximately 2 hours. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain the ISO/IEC 27001 certification process. What is the purpose of the Statement of Applicability (SoA), and why is it a central document in the ISMS?

<details>
<summary>📋 Model Answer</summary>

**Certification Process** (5 marks)

1. **Gap Analysis:** The organisation assesses its current security posture against ISO 27001 requirements to identify what needs to be implemented or improved.
2. **ISMS Development:** Establish scope, information security policy, risk assessment methodology, conduct risk assessment, produce risk treatment plan, and develop the SoA.
3. **Control Implementation:** Implement selected Annex A controls and document evidence of operation.
4. **Stage 1 Audit (Documentation Review):** An accredited certification body auditor reviews ISMS documentation — policy, risk assessment, SoA, procedures — to confirm the ISMS is planned and documented. Findings are typically minor non-conformities to address before Stage 2.
5. **Stage 2 Audit (Certification Audit):** On-site audit testing whether documented controls are actually implemented and operating effectively. The auditor interviews staff, observes processes, and samples evidence.
6. **Certification Decision:** If satisfied, the certification body issues an ISO 27001 certificate valid for 3 years, with annual surveillance audits and a full re-certification at 3 years.

**Statement of Applicability** (3 marks)

The SoA lists every control from ISO 27001 Annex A (93 controls in ISO 27002:2022) and for each states: (a) whether it is applicable to the organisation, (b) whether it is implemented, and (c) if excluded, the justification for exclusion.

It is central because it: documents the organisation's considered decisions about every possible control; connects the risk assessment output to the controls selected; demonstrates to auditors that the organisation has addressed all areas systematically; and serves as the master inventory of the ISMS's control set. Auditors treat the SoA as a primary evidence document.

</details>

---

### Q2 (6 marks)
Outline the key obligations imposed on organisations by GDPR with respect to data security. What must an organisation do when it discovers a personal data breach?

<details>
<summary>📋 Model Answer</summary>

**Data Security Obligations under GDPR (Article 32)** (3 marks)

Article 32 requires "appropriate technical and organisational measures" to ensure a level of security appropriate to the risk. This includes consideration of:
- **Pseudonymisation and encryption** of personal data
- **Ongoing confidentiality, integrity, availability, and resilience** of processing systems
- **Ability to restore availability and access** to personal data promptly after a physical or technical incident
- A process for **regularly testing and evaluating** the effectiveness of technical and organisational security measures

The key phrase is "appropriate to the risk" — organisations must perform a risk assessment and implement proportionate controls. This is not a prescriptive list of specific tools, but a risk-based obligation.

**Breach Response Obligations** (3 marks)

1. **Internal detection and logging:** All breaches must be recorded internally (Article 33(5)), even if they don't require external reporting.
2. **Supervisory authority notification (Article 33):** If the breach is "likely to result in a risk to the rights and freedoms of individuals," the organisation must notify the supervisory authority (ICO in the UK) **within 72 hours** of becoming aware. If notification is delayed, reasons must be provided.
3. **Individual notification (Article 34):** If the breach is likely to result in a **high risk** to individuals, those individuals must also be notified **without undue delay** in clear, plain language.
4. **Content of notification:** Must include: nature of the breach (categories/approximate number of individuals/records); contact details of DPO; likely consequences; measures taken or proposed to address the breach.

Note: Not all breaches require external notification — the threshold is "likely to result in a risk." Low-risk incidents (e.g. sending an email to the wrong recipient accidentally) may only require internal recording.

</details>

---

### Q3 (6 marks)
Distinguish between Business Continuity Planning (BCP) and Disaster Recovery Planning (DRP). Explain the RTO and RPO metrics and describe how they influence the choice of backup and recovery strategy.

<details>
<summary>📋 Model Answer</summary>

**BCP vs DRP** (2 marks)

**Business Continuity Planning** addresses the organisation's ability to continue delivering critical business functions during any type of disruption — not just IT failures. It covers people (alternate staffing), premises (alternate locations), processes (manual workarounds), and communications. BCP has a broader organisational scope.

**Disaster Recovery Planning** focuses specifically on restoring IT systems, data, and infrastructure after a disruptive event. DRP is a subset of BCP — business continuity is impossible without IT recovery, but BCP also covers non-IT elements.

**RTO and RPO** (2 marks)

- **RTO (Recovery Time Objective):** The maximum acceptable time to restore a system or service to operational status after an incident. A shorter RTO means faster recovery is required.
- **RPO (Recovery Point Objective):** The maximum acceptable data loss measured in time. An RPO of 1 hour means backups must occur at least hourly, as the organisation cannot afford to lose more than 1 hour of data.

**Influence on Recovery Strategy** (2 marks)

Shorter RTO/RPO requires more expensive, technically sophisticated solutions:
- **Low RTO (minutes):** Requires a hot standby or real-time replication — continuously synchronised replica that can take over immediately. High cost.
- **Moderate RTO (hours):** A warm site with recent backups (e.g. hourly snapshots) restored to pre-configured hardware. Moderate cost.
- **High RTO (days):** Cold site with daily backups. Inexpensive but may be unacceptable for business-critical systems.
- **Low RPO:** Requires frequent or continuous replication; database transaction log shipping; synchronous mirroring.
- **High RPO (e.g. 24 hours):** Daily backups sufficient.

Trade-off: The cost of recovery capability must be balanced against the cost of downtime and data loss. Financial services may need 15-minute RTO/RPO; a small retailer might accept 24-hour RTO.

</details>

---

## Section B – Essay Questions

### Q4 (20 marks)
*"Effective information security cannot be achieved through technology alone — it requires a comprehensive management approach that addresses governance, risk, culture, and compliance."*

Evaluate this statement with reference to: the role of governance structures; how risk management shapes security decisions; the contribution of security culture; and the relationship between compliance and genuine security.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Introduction (2 marks)**
Define information security management as the combination of people, processes, and technology working together. Technology provides tools (firewalls, encryption, EDR) but cannot by itself determine what to protect, how to prioritise, or ensure consistent human behaviour.

**Governance (4 marks)**
Without governance, security lacks direction and accountability. Key governance elements: clear ownership (CISO, asset owners, data controllers); board-level oversight and risk appetite definition; security strategy aligned to business objectives; resource allocation. Without governance, security becomes reactive and inconsistent — different business units make their own decisions, creating gaps. Three Lines of Defence model distributes security responsibilities appropriately. Evidence: organisations with mature security governance recover from incidents faster and spend security budgets more effectively.

**Risk Management (5 marks)**
Technology controls should be selected in response to risk assessment, not purchased speculatively. Risk management: identifies what matters (asset inventory); prioritises limited resources (not all risks are equal); provides documented justification for investment ("we need an EDR because threat actors target ransomware via this vector"); ensures business decisions about risk are made consciously (accept/transfer/avoid). Without risk management, organisations over-invest in visible technologies (firewalls) while neglecting less visible but higher-risk areas (privileged access management, backup testing).

**Security Culture (5 marks)**
Phishing and social engineering succeed because of human behaviour. Technical controls can filter phishing emails but not all will be blocked; MFA reduces credential theft impact but doesn't prevent users being deceived. Culture issues: if staff bypass security controls (e.g. share passwords) because they're inconvenient, technology fails. A positive security culture means: staff feel responsible for security; reporting is encouraged (blame-free culture); leadership visibly champions security; security is integrated into business thinking, not imposed by IT. Culture change requires consistent messaging, reward structures, simulated exercises, and leadership modelling.

**Compliance vs. Genuine Security (4 marks)**
Compliance (ISO 27001 certification, GDPR, PCI DSS) provides a useful minimum baseline and external validation. However, "compliant but not secure" is a real phenomenon: organisations focus on passing audits rather than genuinely managing risk; annual audit snapshots may not reflect current state; compliance checklists can be satisfied with controls that don't address actual threats. Genuine security requires going beyond compliance — using threat intelligence, continuously improving, adapting to emerging threats. Best approach: use compliance frameworks as a foundation while adding risk-driven controls above the baseline.

**Conclusion (0 marks — integrated in sections)**
The statement is correct: technology is a tool, not a solution. Governance provides direction, risk management ensures relevance, culture ensures human compliance, and regulatory frameworks provide structure — technology implements what these higher-level decisions require.

</details>

---

### Q5 (12 marks)
A university with 15,000 students and 2,000 staff has suffered a data breach in which an attacker accessed a database containing student names, dates of birth, email addresses, and disability information. The breach occurred because a staff member's credentials were phished three weeks ago.

(a) Identify the regulatory obligations triggered by this breach (4 marks)
(b) Describe the incident response steps the university should take immediately (4 marks)
(c) Recommend three specific improvements to prevent a similar incident (4 marks)

<details>
<summary>📋 Model Answer</summary>

**(a) Regulatory Obligations (4 marks)**

This breach involves personal data (names, DOB, email addresses) and **special category data** (disability information — Article 9 GDPR). Special category data has heightened protection requirements.

GDPR obligations triggered:
- **Article 33 — Supervisory Authority Notification:** The university must notify the ICO within **72 hours** of becoming aware. The clock started when the breach was discovered, not when it occurred. If more than 72 hours have passed since discovery, the university must notify immediately and explain the delay.
- **Article 34 — Individual Notification:** Because disability data is involved (special category), and the breach exposes individuals to potential discrimination, stigma, or distress, there is likely a **high risk to individuals' rights and freedoms**. The university must notify affected students **without undue delay** in clear language.
- **Internal recording (Article 33(5)):** All details must be logged in the internal breach register regardless.
- Additionally, as a UK education institution, the university may have obligations under the UK GDPR and the Data Protection Act 2018.

**(b) Immediate Incident Response Steps (4 marks)**

1. **Containment:** Immediately revoke/reset the compromised staff member's credentials across all systems. Disable the account pending investigation. Scan for evidence of additional compromised accounts (the attacker had three weeks — what else did they access?).
2. **Scope Assessment:** Determine exactly which data was accessed — query database access logs to identify what records were viewed/exfiltrated. Determine if any data was exfiltrated externally (review network logs, firewall egress data).
3. **Evidence Preservation:** Preserve all relevant logs (authentication logs, database access logs, network flow data) with timestamps and chain of custody for forensic investigation. Do not perform remediation that overwrites evidence.
4. **Notification Timeline Management:** Document exactly when the breach was discovered to establish the 72-hour GDPR notification clock. Prepare the ICO notification with required information (nature of breach, categories/numbers of individuals affected, likely consequences, measures taken). Prepare individual notifications for affected students.
5. **Communication:** Notify university leadership and legal team; engage DPO (Data Protection Officer); prepare internal communications. Do not publicly disclose details until the ICO has been notified and advice received.

**(c) Preventive Improvements (4 marks)**

1. **Multi-Factor Authentication (MFA) for all staff accounts:** The phishing attack stole credentials — MFA means stolen credentials alone are insufficient for access. Implement MFA for all staff logins, particularly email and systems holding sensitive data. Even if a phishing email succeeds in stealing a password, the attacker cannot login without the second factor. Priority: highest impact single control for credential-based attacks.

2. **Enhanced Phishing Training and Simulations:** Run regular simulated phishing campaigns to test and train staff. Focus especially on staff with access to sensitive systems. Implement technical controls: email filtering with sandbox analysis, DMARC/SPF/DKIM to reduce spoofed emails, URL reputation filtering. Report regularly on click rates to demonstrate improvement over time.

3. **Database Access Controls and Monitoring:** Review who has access to the student database — apply least privilege (staff should only access data needed for their role). Implement database activity monitoring (DAM) — alerting on unusual access patterns (bulk queries, access at unusual hours, access from new IP addresses). Three-week undetected access indicates monitoring was insufficient. Also consider field-level encryption for special category data (disability information) as an additional layer.

</details>

---

## Section C – Multiple Choice

**1.** Under GDPR, within how many hours must a personal data breach be reported to the supervisory authority?
- A) 24 hours
- **B) 72 hours** ✓
- C) 48 hours
- D) 7 days

**2.** In the Three Lines of Defence model, what does the second line represent?
- A) External audit
- **B) Risk, compliance, and security oversight functions** ✓
- C) IT operations
- D) Board of directors

**3.** What does RPO measure?
- A) Maximum time to restore a system after failure
- **B) Maximum acceptable data loss measured in time** ✓
- C) Cost of recovery operations
- D) Frequency of backups required by law

**4.** Which ISO standard specifically covers Information Security Management Systems?
- A) ISO 9001
- **B) ISO/IEC 27001** ✓
- C) ISO 31000
- D) ISO 22301

**5.** What is the primary purpose of a tabletop exercise in business continuity?
- A) Test full failover to a disaster recovery site
- **B) Walk through scenarios in discussion without changing live systems** ✓
- C) Train staff to use backup systems
- D) Audit compliance with BCP documentation

**6.** Which risk treatment option involves purchasing cyber insurance?
- A) Avoid
- B) Mitigate
- **C) Transfer** ✓
- D) Accept

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next: Cloud Security →](../../optional/05-cloud-security/notes.md)**
