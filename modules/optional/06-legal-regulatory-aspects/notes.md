# Optional Module 6: Legal and Regulatory Aspects of Information Security ⚖️

> **Beginner note:** GRC stands for Governance, Risk, and Compliance. This is the management side of cybersecurity — the frameworks, processes, and regulations that organisations use to make sure their security decisions are strategic, defensible, and lawful. If you want to become a security consultant, auditor, CISO, or compliance manager, this is your core subject.

---

## Table of Contents
1. [What is GRC?](#1-what-is-grc)
2. [Information Security Risk Management In Depth](#2-information-security-risk-management-in-depth)
3. [Risk Frameworks](#3-risk-frameworks)
4. [Security Controls and Control Frameworks](#4-security-controls-and-control-frameworks)
5. [Compliance Management](#5-compliance-management)
6. [Third-Party and Supply Chain Risk](#6-third-party-and-supply-chain-risk)
7. [Security Auditing](#7-security-auditing)
8. [GRC Tools and Platforms](#8-grc-tools-and-platforms)
9. [Metrics and Reporting](#9-metrics-and-reporting)
10. [Building a GRC Career](#10-building-a-grc-career)

---

## 1. What is GRC?

**GRC (Governance, Risk, and Compliance)** is a strategic approach integrating three related domains:

| Component | What It Addresses | Core Question |
|-----------|------------------|---------------|
| **Governance** | Direction, accountability, and oversight | Are we making the right decisions about security? |
| **Risk** | Identifying, assessing, and managing threats | What could go wrong, how likely is it, and how do we respond? |
| **Compliance** | Meeting legal, regulatory, and contractual obligations | Are we meeting the rules we're required to follow? |

### Why GRC Matters
Without GRC, organisations tend to:
- React to threats rather than anticipate them
- Make security decisions in isolation from business strategy
- Duplicate effort across different compliance requirements
- Struggle to demonstrate security effectiveness to leadership
- Face regulatory penalties and reputational damage

GRC brings these activities together into a coherent programme with shared data, processes, and accountability.

### The Integrated GRC Approach
Rather than treating governance, risk, and compliance as separate activities with separate teams, integrated GRC:
- Uses a common risk taxonomy and risk register
- Maps compliance requirements to the same control framework
- Produces unified reporting for leadership
- Avoids "compliance for compliance's sake" by anchoring compliance in actual risk management
- Enables evidence from one assessment to satisfy multiple frameworks

---

## 2. Information Security Risk Management In Depth

### Risk Management Standards

**ISO 31000 (Risk Management — Guidelines)**
The international standard for risk management in general (not just security). Provides principles, framework, and process applicable to any type of risk, including information security risk. Complements ISO 27001.

**ISO/IEC 27005 (Information Security Risk Management)**
Specific guidance for information security risk management, aligned with ISO 27001. Describes how to perform risk assessment and treatment in an ISMS context.

### Risk Assessment Methodologies

**OCTAVE (Operationally Critical Threat, Asset, and Vulnerability Evaluation)**
A risk assessment framework developed at Carnegie Mellon University. Focuses on organisational risk from the business perspective. Self-directed — facilitates internal teams performing their own assessment without requiring external consultants.

Key phases:
1. Build enterprise-wide security requirements
2. Create a threat profile for each critical asset
3. Identify key vulnerabilities
4. Develop a security strategy

**CRAMM (CCTA Risk Analysis and Management Method)**
A structured risk assessment method developed by the UK government. Quantitative approach — assigns numerical values to assets, threats, and vulnerabilities to produce numerical risk scores. Often used in government and large enterprises in the UK.

**FAIR (Factor Analysis of Information Risk)**
A quantitative model for understanding, analysing, and quantifying information risk in financial terms. Decomposes risk into component factors (threat event frequency, vulnerability, loss magnitude) to produce a range of probable loss expressed in monetary value.

```
Risk = Probable Frequency × Probable Magnitude
```

Particularly useful for communicating with business executives in financial language they understand.

### Quantitative Risk Metrics Revisited

**SLE (Single Loss Expectancy):**
```
SLE = Asset Value (£) × Exposure Factor (EF)
```
Where EF is the percentage of asset value lost if the threat occurs.

**ARO (Annual Rate of Occurrence):**
How many times per year you expect the threat event to occur (based on historical data, threat intelligence, industry statistics).

**ALE (Annualised Loss Expectancy):**
```
ALE = SLE × ARO
```
The expected annual financial loss from a specific threat.

**CBA (Cost-Benefit Analysis) of Controls:**
```
Value of Control = ALE (before control) - ALE (after control) - Annual Cost of Control
```
If positive, the control is cost-effective.

**Example:**
- Asset: Customer database, value £500,000
- Threat: SQL injection leading to data breach
- EF: 0.4 (estimated 40% loss of asset value per incident — includes fines, remediation, reputation)
- SLE: £500,000 × 0.4 = £200,000
- ARO: 0.25 (estimated once every 4 years)
- ALE: £200,000 × 0.25 = **£50,000 per year**
- Annual cost of parameterised query development and WAF: £15,000
- Value: £50,000 - £35,000 (ALE with control, reduced by ~70%) - £15,000 = **£20,000 net benefit**

### Risk Appetite, Tolerance, and Capacity

| Term | Definition |
|------|-----------|
| **Risk Appetite** | The level of risk an organisation is *willing* to accept to achieve its objectives (strategic decision) |
| **Risk Tolerance** | The acceptable variation around the risk appetite — the boundaries within which deviations are acceptable |
| **Risk Capacity** | The maximum level of risk the organisation *can* absorb without failing |

**Practical example:** A startup might have a high risk appetite (willing to accept more risk to move fast) compared to a bank (very low risk appetite — regulatory consequences of failures are severe).

Risk appetite must be set by the board, not by the IT team.

---

## 3. Risk Frameworks

### ISO/IEC 27001 and ISO 27005 Risk Assessment

ISO 27001 requires:
1. Define a risk assessment methodology (criteria for acceptable risk, likelihood/impact scales)
2. Identify risks: for each asset, identify threats and vulnerabilities
3. Assess risks: evaluate likelihood and impact; produce risk scores
4. Determine risk owners: who is accountable for each risk
5. Apply risk treatments: mitigate, accept, transfer, avoid
6. Produce the risk treatment plan and Statement of Applicability

### NIST Risk Management Framework (RMF)

The NIST RMF is a structured process for managing security risk in information systems, widely used in US government and adopted globally.

**Seven Steps:**
1. **Prepare** — establish context, risk tolerance, risk management strategy
2. **Categorise** — categorise system and information based on impact (FIPS 199)
3. **Select** — choose appropriate security controls (NIST SP 800-53)
4. **Implement** — put controls in place
5. **Assess** — evaluate whether controls are correctly implemented and effective
6. **Authorise** — senior official makes a risk-based decision to authorise system operation
7. **Monitor** — continuously monitor controls and report on security status

### COBIT (Control Objectives for Information and Related Technology)
An IT governance and management framework by ISACA. Provides a comprehensive framework for managing IT risks and ensuring IT supports business goals. Popular in audit and compliance contexts.

### TARA (Threat Agent Risk Assessment)
An Intel-developed methodology for threat modelling at scale — assesses which threat agents (individuals and groups with specific capabilities and motivations) are most relevant to an organisation and what their likely attack methods are.

---

## 4. Security Controls and Control Frameworks

### Types of Controls

**By Function:**
| Type | Purpose | Examples |
|------|---------|---------|
| **Preventive** | Stop incidents before they happen | Firewall, access controls, encryption, training |
| **Detective** | Identify incidents that have occurred | IDS, audit logs, SIEM, security reviews |
| **Corrective** | Fix problems after detection | Patch management, incident response, backups |
| **Deterrent** | Discourage attackers | Warning banners, visible CCTV, prosecution policy |
| **Compensating** | Alternative control when primary isn't possible | Enhanced monitoring when patching isn't possible |

**By Nature:**
| Type | Description | Examples |
|------|-------------|---------|
| **Technical** | Implemented in technology | Firewall rules, encryption, AV |
| **Administrative** | Policies, procedures, processes | Security policy, hiring background checks |
| **Physical** | Physical environment controls | Locked doors, CCTV, badge access |

### CIS Controls (Critical Security Controls)
18 prioritised security controls published by the Center for Internet Security. Designed to be actionable and effective — starting with the most impactful.

Top 5 (IG1 — Implementation Group 1, all organisations should do these):
1. **Inventory and Control of Enterprise Assets** — know what you have
2. **Inventory and Control of Software Assets** — know what's running
3. **Data Protection** — protect your data
4. **Secure Configuration of Enterprise Assets and Software** — harden everything
5. **Account Management** — manage who has access

### NIST SP 800-53 (Security and Privacy Controls)
The comprehensive catalogue of security controls for US federal information systems. Over 1,000 controls organised into 20 families (Access Control, Audit and Accountability, Configuration Management, etc.). Widely used as a reference even outside US government.

### Control Mapping
Different frameworks use different control catalogues, but many controls overlap. Mapping allows:
- Evidence collected for one framework to satisfy another
- Gap analysis against multiple frameworks simultaneously
- Unified control testing programme

**Example:** ISO 27001 Annex A.12.4 (Logging and monitoring) ↔ NIST 800-53 AU (Audit and Accountability) ↔ CIS Control 8 (Audit Log Management) — all require similar logging practices; evidence of one contributes to all.

---

## 5. Compliance Management

### Compliance vs. Security
**Compliance:** Meeting defined requirements (legal, regulatory, contractual). Binary — pass/fail. Based on point-in-time assessment.
**Security:** Actually being protected from threats. Continuous. Risk-based.

They overlap but aren't the same: you can be compliant but not secure (pass the checklist; have unknown risks); you can be secure but not compliant (have strong controls but not in the auditable format required).

**Best practice:** Use compliance as a floor, not a ceiling. Meet compliance requirements as a baseline; use risk management to identify and address risks above that baseline.

### Major Compliance Frameworks

**PCI DSS (Payment Card Industry Data Security Standard)**
Required for organisations that store, process, or transmit cardholder data. Maintained by the PCI SSC (Payment Card Industry Security Standards Council). 12 high-level requirements covering network security, data protection, access control, monitoring, and policy.

Key requirements:
- Requirement 1: Install and maintain network security controls
- Requirement 3: Protect stored account data (encrypt/tokenise PAN)
- Requirement 8: Identify users and authenticate access to system components (MFA)
- Requirement 10: Log and monitor all access to system components and cardholder data

**NIS2 Directive (EU Network and Information Security Directive 2)**
Applies to operators of essential services and important entities in the EU. Requires: security policies, incident response, business continuity, supply chain security, vulnerability handling, cryptography, MFA. Significant fines for non-compliance (up to €10M or 2% of global turnover for important entities; €20M or 4% for essential entities). Transposed into UK law separately.

**Cyber Essentials (UK)**
UK government-backed scheme for basic cyber hygiene. Mandatory for suppliers working on government contracts. Two levels:
- **Cyber Essentials:** Self-assessed
- **Cyber Essentials Plus:** Externally verified technical assessment

Five control themes:
1. Firewalls
2. Secure configuration
3. User access control
4. Malware protection
5. Security update management (patching)

**SOC 2**
AICPA attestation standard for service organisations. Reports on controls relevant to security, availability, processing integrity, confidentiality, and privacy. Type I: point-in-time; Type II: over a period (6-12 months). Required by many enterprise SaaS customers.

### Compliance Lifecycle
```
Identify applicable regulations/standards
         ↓
Gap assessment against requirements
         ↓
Remediation plan (prioritised by risk)
         ↓
Implement controls and collect evidence
         ↓
Internal audit / assessment
         ↓
External audit / certification
         ↓
Maintain controls; monitor for changes in regulations
         ↓ (continuous)
Annual review / re-certification
```

---

## 6. Third-Party and Supply Chain Risk

### Why Third-Party Risk Matters
Modern organisations rely on hundreds or thousands of vendors, suppliers, and service providers. Each one is a potential security risk — if they're breached, your data or systems may be compromised.

**High-profile examples:**
- **SolarWinds (2020):** Attackers compromised a software update mechanism, distributing malicious code to 18,000+ customers including US government agencies.
- **Target breach (2013):** Attackers entered via a compromised HVAC vendor that had network access.
- **Kaseya VSA (2021):** MSP software vendor compromised, enabling ransomware delivery to ~1,500 businesses.

### Third-Party Risk Management (TPRM) Process

1. **Vendor Discovery and Inventory** — know who all your vendors are, especially those with data or network access
2. **Risk Classification** — classify vendors by risk level (criticality of data they access, depth of network access)
3. **Due Diligence** — assess vendor security posture: questionnaires, certifications (ISO 27001, SOC 2), penetration test evidence
4. **Contract Requirements** — include security requirements, right-to-audit clauses, breach notification obligations, data processing agreements (GDPR requirement)
5. **Ongoing Monitoring** — periodic reassessment, continuous monitoring via tools (BitSight, SecurityScorecard), track news of vendor breaches
6. **Offboarding** — ensure data is returned/destroyed when relationships end; access revoked

### Software Supply Chain Security

Modern software relies heavily on open-source libraries and third-party components. Each dependency is a potential vulnerability.

**SBOMs (Software Bill of Materials):** A complete list of all software components in a product — including transitive dependencies. Enables rapid identification of exposure when a new vulnerability is discovered in a component.

**Log4Shell (Log4j, CVE-2021-44228):** A critical vulnerability in the Log4j logging library (embedded in thousands of Java applications). Organisations without SBOMs spent days/weeks identifying whether they were affected. Those with SBOMs knew within hours.

---

## 7. Security Auditing

### What is a Security Audit?
A systematic, independent examination of whether the organisation's security controls are properly designed, implemented, and operating effectively.

**Types of audits:**
- **Internal audit:** Conducted by the organisation's own internal audit function (third line of defence)
- **External audit:** Conducted by an independent third party (e.g. for ISO 27001 certification)
- **Regulatory audit:** Conducted by a regulator or their appointed firm (e.g. FCA, ICO)

### Audit Process
1. **Planning:** Define scope, objectives, methodology, sampling approach
2. **Fieldwork:** Evidence collection — documentation review, staff interviews, technical testing
3. **Analysis:** Evaluate evidence against criteria (policy requirements, standard requirements)
4. **Reporting:** Document findings, non-conformities, observations, and recommendations
5. **Follow-up:** Track remediation of findings; verify effectiveness of corrective actions

### Audit Evidence Types
| Type | Examples | Strength |
|------|---------|---------|
| **Documentation** | Policies, procedures, records | Moderate (documents can be drafted without being followed) |
| **Interviews** | Staff knowledge, process descriptions | Moderate (people say what should happen; may differ from reality) |
| **Observation** | Watching a process being performed | Strong (directly observed) |
| **Technical testing** | Vulnerability scans, configuration review | Strong (factual, objective) |
| **Independent confirmation** | Third-party reports, certificates | High (external validation) |

### Non-Conformity Types (ISO Auditing)
- **Major non-conformity:** Absence or complete failure of a required element; systemic failure
- **Minor non-conformity:** Isolated failure of part of a required element; doesn't immediately invalidate the system
- **Observation/Opportunity for Improvement (OFI):** Not a failure; area that could be improved

---

## 8. GRC Tools and Platforms

GRC tools help organisations manage and automate governance, risk, and compliance activities at scale.

### Capabilities of GRC Platforms

| Capability | What It Does |
|-----------|-------------|
| **Policy Management** | Central repository for policies; version control; distribution; attestation tracking |
| **Risk Register** | Track risks, owners, scores, treatments, and review dates |
| **Control Management** | Map controls to requirements; track implementation; assign evidence |
| **Compliance Management** | Track requirements from multiple frameworks; map to controls |
| **Audit Management** | Plan audits, collect evidence, track findings and remediation |
| **Incident Management** | Log and track security incidents; link to risk register |
| **Vendor Risk Management** | Track third-party assessments and risk ratings |
| **Dashboards/Reporting** | Real-time risk posture reporting for executives and regulators |

### Example GRC Tools
- **ServiceNow GRC** — enterprise-grade, part of the ServiceNow platform
- **RSA Archer** — widely used in large enterprises and financial services
- **LogicGate** — more flexible, modern approach
- **MetricStream** — popular in regulated industries
- **Vanta / Drata / Secureframe** — automated compliance tools popular with tech startups (auto-collect evidence from cloud environments)

---

## 9. Metrics and Reporting

### Security Metrics for GRC

The challenge: security is hard to measure. Many traditional metrics are activity-based ("how much we did") rather than outcome-based ("how secure are we").

**Good metrics should be:** SMART — Specific, Measurable, Achievable, Relevant, Time-bound.

**Technical Metrics:**
| Metric | What It Measures |
|--------|----------------|
| Mean Time to Detect (MTTD) | Average time between an incident occurring and detecting it |
| Mean Time to Respond (MTTR) | Average time to contain/resolve an incident after detection |
| Patch compliance rate | % of critical patches applied within SLA |
| Vulnerability density | Number of vulnerabilities per code size or per asset |
| Phishing simulation click rate | % of staff who click simulated phishing emails |

**GRC/Compliance Metrics:**
- % of risks with assigned owners and current risk scores
- % of controls with current evidence (evidence freshness)
- Overdue audit findings
- Days since last penetration test
- Vendor risk assessment completion rate
- Policy attestation completion rate
- Training completion rate

### Reporting to Leadership

The security team must translate technical metrics into business language:
- **Risk dashboards** — traffic-light (RAG) status of key risks
- **Trend reporting** — is the organisation getting more or less secure over time?
- **Incident costs** — financial impact of security incidents
- **Benchmarking** — how does our posture compare to industry peers?
- **Regulatory exposure** — what compliance gaps exist and what are the potential fines?

---

## 10. Building a GRC Career

### Key GRC Roles

| Role | Focus | Typical Certifications |
|------|-------|----------------------|
| **Information Security Analyst (GRC)** | Day-to-day risk and compliance work | CISM, CISSP, ISO 27001 Lead Implementer |
| **Compliance Manager** | Meeting regulatory requirements | CISA, CRISC, specific industry certs |
| **Risk Manager** | Identifying and managing enterprise risks | CRISC, CISM, IRM |
| **Internal Auditor** | Independent assurance on controls | CISA, ISO 27001 Lead Auditor |
| **CISO** | Strategic leadership of security programme | CISSP, CISM, MBA |
| **DPO (Data Protection Officer)** | GDPR compliance | CIPP/E, BCS Data Protection |
| **Security Consultant (GRC)** | Advisory services to clients | CISSP, CISM, ISO certs |

### Key GRC Certifications

| Certification | Body | Focus |
|--------------|------|-------|
| **CISM** (Certified Information Security Manager) | ISACA | Security management and governance |
| **CISA** (Certified Information Systems Auditor) | ISACA | IS audit, control, and security |
| **CRISC** (Certified in Risk and Information Systems Control) | ISACA | Enterprise risk management |
| **CISSP** | (ISC)² | Broad security knowledge (management track) |
| **ISO 27001 Lead Implementer/Auditor** | Multiple bodies | ISO 27001 implementation and auditing |
| **CIPP/E** | IAPP | European data protection/privacy |

### GRC Career Path Tips
1. Start with the certifications: CISM or ISO 27001 Lead Implementer are strong starting points
2. Build understanding of multiple frameworks (ISO 27001, NIST, PCI DSS) — versatility is valuable
3. Develop business communication skills — GRC professionals present to boards and regulators
4. Get practical experience: volunteer for compliance projects; internal audit rotations
5. Understand the legal context: data protection law, sector regulations relevant to your target industry
6. Build your network: ISACA chapters, CIISec, (ISC)² chapters run events and networking

---

## 📌 Summary

- **GRC** integrates governance (direction), risk (what could go wrong), and compliance (meeting requirements)
- **Risk assessment** follows: identify assets → identify threats/vulnerabilities → assess likelihood/impact → select treatments
- **Quantitative risk** metrics (ALE, SLE) allow financial justification of security investment
- **Control frameworks** (CIS Controls, NIST 800-53, ISO 27002) provide catalogues of controls to select from
- **Compliance** (GDPR, PCI DSS, Cyber Essentials) sets a minimum baseline — genuine security goes beyond it
- **Third-party risk** is increasingly important — supply chain attacks have become a major threat vector
- **GRC tools** automate and centralise policy, risk, control, and compliance management
- Career paths: CISM, CISA, CRISC are the primary GRC credentials

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Digital Forensics →](../08-digital-forensics/notes.md)
