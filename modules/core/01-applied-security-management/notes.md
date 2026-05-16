# Core Module 1: Applied Security Management 🏢

> **Beginner note:** Security management is about running a security programme for an organisation. It's less about hacking and more about strategy, policy, frameworks, and people. For a GRC career, this module is gold — it teaches you the language and structures that security professionals use to communicate with executives and regulators.

---

## Table of Contents
1. [What is Security Management?](#1-what-is-security-management)
2. [Information Security Governance](#2-information-security-governance)
3. [Risk Management](#3-risk-management)
4. [Security Policies and Frameworks](#4-security-policies-and-frameworks)
5. [ISO/IEC 27001](#5-isoiec-27001)
6. [NIST Cybersecurity Framework](#6-nist-cybersecurity-framework)
7. [Legal and Regulatory Requirements](#7-legal-and-regulatory-requirements)
8. [Security Awareness and Training](#8-security-awareness-and-training)
9. [Incident Management](#9-incident-management)
10. [Business Continuity and Disaster Recovery](#10-business-continuity-and-disaster-recovery)

---

## 1. What is Security Management?

**Information security management** is the systematic approach to managing sensitive company information so that it remains secure. It encompasses:

- **People** — roles, responsibilities, training
- **Processes** — policies, procedures, controls
- **Technology** — tools that implement and enforce controls

### Why Management Matters as Much as Technology
Most security breaches involve some human or process element:
- Phishing succeeds because people click links
- Misconfigured servers exist because processes lack review
- Data breaches persist because logging and monitoring aren't implemented
- Compliance failures occur because policies aren't followed

Technology alone cannot solve security problems. A holistic management approach is needed.

### The Security Manager's Core Responsibilities
- Developing and maintaining the information security policy
- Conducting risk assessments and managing the risk register
- Ensuring compliance with laws and regulations
- Managing security incidents
- Reporting to leadership on security posture
- Overseeing security awareness programmes
- Managing relationships with auditors and regulators

---

## 2. Information Security Governance

**Governance** is the set of responsibilities and practices used by leadership to provide strategic direction, ensure objectives are met, and manage risk appropriately.

### Why Governance Exists
Without governance, security becomes:
- Ad hoc (different teams doing different things)
- Unfunded (no consistent budget allocation)
- Unaccountable (no one responsible when things go wrong)
- Invisible (executives don't understand or support security)

### Governance Structures

**Board and Executive Level:**
The board is ultimately responsible for risk management, including cyber risk. Many organisations now have:
- A **CISO (Chief Information Security Officer)** — senior executive responsible for information security
- A **Security Steering Committee** — cross-functional group overseeing security decisions
- Board-level cyber risk reporting

**Three Lines of Defence Model:**
| Line | Who | Role |
|------|-----|------|
| **1st Line** | Operations / IT teams | Own and manage risks day-to-day; implement controls |
| **2nd Line** | Risk / Compliance / Security teams | Oversight, policy, monitoring, challenge of 1st line |
| **3rd Line** | Internal / External Audit | Independent assurance and testing |

### Security Roles

| Role | Responsibility |
|------|---------------|
| **Asset Owner** | Business unit head responsible for a system/data asset; accountable for its security |
| **Data Controller** | Organisation that determines the purpose and means of processing personal data (GDPR term) |
| **Data Processor** | Organisation that processes data on behalf of the controller |
| **Security Administrator** | Technical implementer of security controls |
| **CISO** | Strategic lead for the security programme |

---

## 3. Risk Management

**Risk** is the potential for a threat to exploit a vulnerability and cause harm to the organisation.

```
Risk = Threat × Vulnerability × Impact
```

### Key Terms

| Term | Definition | Example |
|------|-----------|---------|
| **Asset** | Something of value to the organisation | Customer database, web server, intellectual property |
| **Threat** | Potential cause of harm | Malicious hacker, ransomware, flood |
| **Threat Actor** | Entity behind a threat | Nation-state, criminal gang, disgruntled employee |
| **Vulnerability** | Weakness that could be exploited | Unpatched software, weak password policy |
| **Likelihood** | Probability of a threat occurring | High / Medium / Low |
| **Impact** | Harm if the threat materialises | Financial loss, reputational damage, regulatory fine |
| **Risk** | Likelihood × Impact | Combined measure used to prioritise |
| **Control** | Measure to reduce risk | Patch management, firewall, training |
| **Residual Risk** | Risk remaining after controls are applied | What you accept or further mitigate |

### Risk Assessment Process

**Step 1: Asset Identification** — What does the organisation have that needs protecting? (Hardware, software, data, people, processes)

**Step 2: Threat Identification** — What could go wrong? Use threat intelligence, past incidents, industry reports.

**Step 3: Vulnerability Assessment** — What weaknesses exist? Technical scans, policy reviews, interviews.

**Step 4: Risk Evaluation** — For each threat/vulnerability pair: estimate likelihood and impact.

**Step 5: Risk Treatment** — For each identified risk, choose one of four responses:

| Treatment | Description | Example |
|-----------|-------------|---------|
| **Mitigate/Reduce** | Implement controls to reduce likelihood or impact | Install a patch, deploy MFA |
| **Accept** | Acknowledge the risk and do nothing (often for low risks) | Accept low-probability, low-impact risk |
| **Transfer** | Shift the financial impact (e.g. cyber insurance) | Purchase cyber insurance |
| **Avoid** | Eliminate the activity that creates the risk | Stop using an insecure system |

**Step 6: Risk Register** — Document all identified risks, their scores, treatments, owners, and review dates.

### Qualitative vs. Quantitative Risk Assessment

| Approach | How It Works | Pros | Cons |
|----------|-------------|------|------|
| **Qualitative** | Rates risk as High/Medium/Low | Simple, fast, broadly applicable | Subjective; hard to compare across organisations |
| **Quantitative** | Expresses risk in financial terms (£) | Objective; supports business decisions | Requires historical data; complex; false precision |

**ALE (Annualised Loss Expectancy):** A quantitative metric
```
ALE = SLE × ARO
SLE (Single Loss Expectancy) = Asset Value × Exposure Factor
ARO (Annual Rate of Occurrence) = How often per year the event occurs
```

---

## 4. Security Policies and Frameworks

### Policy Hierarchy

| Level | Document | Purpose |
|-------|----------|---------|
| **Policy** | High-level statement of intent | "The organisation will protect personal data" |
| **Standard** | Specific, measurable requirements | "Passwords must be at least 12 characters" |
| **Guideline** | Recommended practices (not mandatory) | "Consider using a password manager" |
| **Procedure** | Step-by-step instructions | "How to reset a user's password" |

### Key Security Policies Every Organisation Needs
- **Information Security Policy** — overarching policy statement
- **Acceptable Use Policy (AUP)** — what employees can and cannot do with IT resources
- **Access Control Policy** — how accounts and permissions are managed
- **Data Classification Policy** — how to label and handle data by sensitivity
- **Incident Response Policy** — how to respond to security incidents
- **Password Policy** — password requirements and management
- **Remote Working Policy** — security requirements for working outside the office
- **Bring Your Own Device (BYOD) Policy** — rules for personal devices accessing company resources
- **Third-Party/Supplier Policy** — security requirements for vendors

### Data Classification
Classifying data helps ensure it gets appropriate protection:

| Classification | Example | Controls |
|---------------|---------|---------|
| **Top Secret / Confidential** | Acquisition plans, private keys | Encrypted, strictly access-controlled, need-to-know |
| **Internal / Restricted** | HR records, financial data | Access-controlled, logged |
| **Internal Use Only** | Internal memos, procedures | Not for external sharing |
| **Public** | Marketing materials, public website | No restrictions |

---

## 5. ISO/IEC 27001

**ISO/IEC 27001** is the international standard for **Information Security Management Systems (ISMS)**. It specifies requirements for establishing, implementing, maintaining, and continually improving an ISMS.

> Think of it as a quality management framework specifically for information security — like ISO 9001 for quality, but for security.

### What is an ISMS?
An **Information Security Management System** is the set of policies, processes, procedures, and controls an organisation uses to manage information security risk systematically.

### Key Concepts of ISO 27001

**Plan-Do-Check-Act (PDCA) Cycle:**
```
PLAN  → Establish the ISMS: define scope, policy, risk assessment, select controls
DO    → Implement the ISMS: implement controls, training, procedures
CHECK → Monitor and review: measure effectiveness, internal audits, management review
ACT   → Maintain and improve: correct problems, implement improvements
```

**Annex A Controls:**
ISO 27001 includes Annex A — a reference set of 93 security controls (in ISO 27002:2022) organised into four themes:
- **Organisational controls** (37) — policies, roles, asset management, supplier security
- **People controls** (8) — screening, training, disciplinary process
- **Physical controls** (14) — physical access, equipment security, clear desk
- **Technological controls** (34) — access control, cryptography, logging, vulnerability management

### Certification Process
1. **Gap Analysis** — assess current state vs. ISO 27001 requirements
2. **Remediation** — address gaps; implement missing controls
3. **Stage 1 Audit (Documentation Review)** — external auditor reviews ISMS documentation
4. **Stage 2 Audit (Implementation Audit)** — auditor tests that controls are actually working
5. **Certification** — certificate issued (valid 3 years with annual surveillance audits)
6. **Continual Improvement** — ISMS must evolve as business and threats change

### Benefits of ISO 27001 Certification
- Demonstrates security commitment to customers and partners
- Provides competitive advantage in tenders
- Systematic approach to identifying and managing risk
- May satisfy regulatory requirements
- Reduces likelihood and impact of security incidents

### Statement of Applicability (SoA)
A document stating which Annex A controls are applicable to the organisation, and for each: whether it's implemented, and if excluded, why. The SoA is a key deliverable in ISO 27001 certification.

---

## 6. NIST Cybersecurity Framework

The **NIST CSF (Cybersecurity Framework)**, published by the US National Institute of Standards and Technology, provides guidance for managing cybersecurity risk. Version 2.0 (2024) is the current version.

### The Six Core Functions

| Function | What It Means | Example Activities |
|----------|--------------|-------------------|
| **GOVERN** | Establish cybersecurity strategy, policies, and accountability *(new in v2.0)* | Cybersecurity policy, risk management strategy, roles |
| **IDENTIFY** | Understand assets, risks, and capabilities | Asset inventory, risk assessment, supply chain risk |
| **PROTECT** | Safeguards to prevent or limit impact | Access control, training, data security, patching |
| **DETECT** | Discover cybersecurity events | Anomaly detection, continuous monitoring, logging |
| **RESPOND** | Take action when an incident occurs | Incident response plan, communications, forensics |
| **RECOVER** | Restore capabilities after an incident | Recovery planning, improvements, communications |

### CSF vs ISO 27001
- **NIST CSF:** Guidance framework (voluntary, outcome-focused, broad applicability). Common in US.
- **ISO 27001:** Certifiable standard with specific requirements. Global recognition.
- Many organisations use both: CSF for strategic alignment, ISO 27001 for certification.

---

## 7. Legal and Regulatory Requirements

### GDPR (General Data Protection Regulation)
The EU/UK data protection regulation — arguably the most impactful data privacy law globally.

**Key Principles (Article 5):**
1. **Lawfulness, fairness, and transparency** — must have a legal basis; tell people what you do
2. **Purpose limitation** — collect data only for specified, explicit, legitimate purposes
3. **Data minimisation** — collect only what's necessary
4. **Accuracy** — keep data accurate; rectify errors
5. **Storage limitation** — don't keep data longer than necessary
6. **Integrity and confidentiality** — protect data with appropriate security
7. **Accountability** — be able to demonstrate compliance

**Key Rights of Individuals:**
- Right of access (Subject Access Request)
- Right to rectification
- Right to erasure ("right to be forgotten")
- Right to portability
- Right to object (e.g. to direct marketing)
- Rights related to automated decision-making

**Security Requirements under GDPR:**
Article 32 requires "appropriate technical and organisational measures" — this means encryption, pseudonymisation, access controls, incident response, and regular testing.

**Breaches:** Must report to the ICO (UK) / relevant supervisory authority within 72 hours if the breach is likely to result in risk to individuals.

**Fines:** Up to €20 million or 4% of global annual turnover (whichever is higher).

### Other Key Regulations

| Regulation | Sector | Key Focus |
|-----------|--------|----------|
| **PCI DSS** | Payment cards | Security of cardholder data |
| **NIS2 Directive** | Critical infrastructure (EU) | Security of essential services |
| **UK Cyber Essentials** | Government suppliers | Basic cyber hygiene certification |
| **HIPAA** | Healthcare (US) | Protection of patient health information |
| **SOX** | Public companies (US) | Financial reporting integrity |
| **DORA** | Financial sector (EU) | Digital operational resilience |

### Computer Misuse Act 1990 (UK)
Criminalises:
- Section 1: Unauthorised access to computer material
- Section 2: Access with intent to commit further offences
- Section 3: Unauthorised modification of computer material (including malware deployment)
- Section 3A: Making/supplying tools for the above

Relevant for: ethical hacking (must have explicit written permission), incident response, and understanding legal boundaries.

---

## 8. Security Awareness and Training

**The Human Element:** Studies consistently show that the majority of security incidents involve human behaviour — phishing, weak passwords, misconfiguration, social engineering.

### The Human as a Vulnerability
- **Social engineering:** Manipulating people rather than hacking technology
- **Phishing:** Deceptive emails to steal credentials or deliver malware
- **Vishing:** Voice phishing (phone calls)
- **Smishing:** SMS phishing
- **Pretexting:** Creating a fabricated scenario to extract information
- **Tailgating:** Physically following an authorised person through a secure door

### Effective Security Awareness Programmes
- Regular mandatory training (at least annually, ideally more)
- Role-based training (different content for developers vs. executives vs. general staff)
- Simulated phishing campaigns — test without embarrassing; teach without lecturing
- Clear reporting mechanisms — "If you see something, say something"
- Positive culture — reward reporting; don't punish honest mistakes
- Metrics: phishing click rate over time, training completion rates

### Security Culture
Security is as much a cultural challenge as a technical one. A **positive security culture** means:
- Security is everyone's responsibility, not just IT's
- Staff feel safe reporting incidents without fear of blame
- Leadership visibly champions security
- Security is integrated into business decisions, not bolted on

---

## 9. Incident Management

### What is a Security Incident?
An **incident** is an event that actually or potentially jeopardises the confidentiality, integrity, or availability of information or systems. Contrast with an **event** (any observable occurrence) — not all events are incidents.

Examples: Data breach, ransomware attack, insider data theft, accidental data disclosure.

### Incident Response Lifecycle (NIST SP 800-61)

```
Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity
     ↑_______________________________________________________________|
```

**1. Preparation:**
- Incident Response Plan (IRP)
- Trained CSIRT (Computer Security Incident Response Team)
- Playbooks for common incident types
- Logging and monitoring infrastructure
- Communication plans (internal and external)

**2. Detection and Analysis:**
- Identify indicators of compromise (IoCs)
- Determine scope: which systems, what data
- Classify severity
- Preserve evidence (forensic chain of custody)

**3. Containment, Eradication, and Recovery:**
- **Containment:** Limit the damage — isolate affected systems, revoke compromised credentials
- **Eradication:** Remove the threat — delete malware, close vulnerabilities
- **Recovery:** Restore from backups, verify integrity, return to normal operations
- Staged recovery with enhanced monitoring

**4. Post-Incident Activity:**
- **Post-Incident Review (PIR) / Lessons Learned:** What happened? What worked? What didn't? What improvements are needed?
- Update playbooks, policies, and controls based on findings
- Report to stakeholders, regulators (if required), and affected individuals

### Incident Classification
| Severity | Description | Response Time | Example |
|---------|-------------|--------------|---------|
| P1 Critical | Severe impact to business operations | Immediate | Active ransomware, confirmed breach |
| P2 High | Significant impact or high risk | 4 hours | Malware on multiple systems |
| P3 Medium | Limited impact | 24 hours | Single system compromise |
| P4 Low | Minimal impact | 72 hours | Isolated phishing attempt |

---

## 10. Business Continuity and Disaster Recovery

### Business Continuity (BC) vs. Disaster Recovery (DR)

| Aspect | Business Continuity | Disaster Recovery |
|--------|--------------------|--------------------|
| **Focus** | Keeping the business running during a disruption | Restoring IT systems after a disaster |
| **Scope** | Whole organisation (people, processes, premises) | Primarily IT infrastructure and data |
| **Documents** | Business Continuity Plan (BCP) | Disaster Recovery Plan (DRP) |

> DR is a *subset* of BC — you can't have full business continuity without also recovering IT systems.

### Key Metrics

| Metric | Definition | Example |
|--------|-----------|---------|
| **RTO (Recovery Time Objective)** | Maximum acceptable time to restore a system/service | Email must be back within 4 hours |
| **RPO (Recovery Point Objective)** | Maximum acceptable data loss measured in time | No more than 1 hour of data loss (hourly backups) |

Lower RTO/RPO = more expensive recovery solution required.

### Backup Strategies

**3-2-1 Backup Rule:**
- **3** copies of data
- **2** different storage media types
- **1** copy stored offsite (or offline/air-gapped)

**Backup Types:**
- **Full backup:** Complete copy of all data. Slowest, most storage. Fastest restore.
- **Incremental backup:** Only data changed since last backup. Fast, less storage. Slowest restore (needs full + all incrementals).
- **Differential backup:** Data changed since last *full* backup. Middle ground.

### DR Site Types

| Type | Description | Cost | RTO |
|------|-------------|------|-----|
| **Hot site** | Fully configured, always running replica | High | Minutes |
| **Warm site** | Hardware ready; data needs to be restored | Medium | Hours |
| **Cold site** | Empty building; need to install everything | Low | Days/weeks |
| **Cloud DR** | Cloud-based failover (e.g. AWS Pilot Light) | Flexible | Minutes to hours |

### Testing Business Continuity Plans
Plans must be tested — paper plans that have never been exercised often fail when needed.

- **Document review** — check plan is current and complete
- **Tabletop exercise** — walk through scenarios in a meeting; no actual systems changed
- **Functional test** — test specific components (e.g. restore from backup)
- **Full-scale exercise** — simulate a real disaster; invoke the full plan

---

## 📌 Summary

- Security management combines **governance, risk, compliance, policy, people, and processes**
- **Risk management** identifies threats, assesses likelihood/impact, and selects treatments
- **ISO 27001** provides a certifiable ISMS framework; **NIST CSF** provides flexible guidance
- **GDPR** imposes legal obligations on data security and breach notification
- **Human factors** are the most common cause of incidents; training and culture are critical controls
- **Incident response** follows a lifecycle: prepare → detect → contain/eradicate/recover → learn
- **BCP/DRP** ensure the organisation survives disruptions; test with exercises regularly

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Cloud Security →](../../optional/05-cloud-security/notes.md)
