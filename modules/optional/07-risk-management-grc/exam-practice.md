# 📝 Risk Management & GRC – Practice Exam

> Allow approximately 2 hours. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain the quantitative risk assessment approach using ALE. Calculate the ALE for the following scenario and determine whether a proposed control is cost-effective:

*A company's web application server has an estimated value (including data, business continuity cost, and reputational impact) of £800,000. A penetration tester estimates that unmitigated SQL injection vulnerabilities give a 60% exposure factor. Threat intelligence suggests attacks of this type occur roughly once every two years. A proposed control (parameterised queries + WAF deployment) would reduce the exposure factor to 5% and the ARO to 0.1 (once every 10 years), and costs £12,000 per year to maintain.*

<details>
<summary>📋 Model Answer</summary>

**Step 1: Calculate SLE (Single Loss Expectancy) — Current** (2 marks)
```
SLE = Asset Value × Exposure Factor
SLE = £800,000 × 0.60 = £480,000
```

**Step 2: Calculate ALE (Annualised Loss Expectancy) — Current** (1 mark)
```
ARO = 1/2 = 0.5 (once every two years)
ALE (current) = SLE × ARO = £480,000 × 0.5 = £240,000 per year
```

**Step 3: Calculate ALE — With Control** (2 marks)
```
SLE (with control) = £800,000 × 0.05 = £40,000
ALE (with control) = £40,000 × 0.1 = £4,000 per year
```

**Step 4: Cost-Benefit Analysis** (2 marks)
```
Value of control = ALE (current) - ALE (with control) - Annual cost of control
Value = £240,000 - £4,000 - £12,000 = £224,000 net benefit per year
```

**Conclusion** (1 mark)
The control is highly cost-effective — it provides £224,000 in net annual benefit against a £12,000 investment. The organisation would be significantly worse off not implementing the control. This analysis would be presented to leadership to justify the security budget allocation.

*Note: Accept reasonable variations in interpretation of "once every two years" (0.5 ARO). Award marks for correct methodology even if minor calculation errors occur.*

</details>

---

### Q2 (6 marks)
Describe the key differences between ISO/IEC 27001 certification and the NIST Cybersecurity Framework. When would you recommend each, and can they be used together?

<details>
<summary>📋 Model Answer</summary>

**Key Differences** (3 marks)

| Aspect | ISO/IEC 27001 | NIST CSF |
|--------|-------------|---------|
| Origin | International (ISO/IEC) | US (NIST) |
| Type | Certifiable standard with specific requirements | Voluntary guidance framework |
| Audit | External certification by accredited body | Self-assessment (no certification) |
| Focus | Systematic ISMS with documented evidence | Outcomes-focused guidance |
| Recognition | Global, cross-sector | Strong US recognition, growing globally |
| Prescriptiveness | Mandatory requirements + control catalogue | Flexible; organisations choose how to achieve outcomes |

**Recommendations** (2 marks)

Recommend **ISO 27001** when: the organisation needs a certifiable credential to demonstrate security to customers/partners or regulators; operating in regulated industries (financial services, healthcare) where certification is expected; international operations where global recognition matters; a formal, auditable ISMS is needed for contractual reasons.

Recommend **NIST CSF** when: the organisation is based in the US or works with US federal government; a high-level strategic self-assessment framework is needed without the overhead of formal certification; starting a security programme and needing a roadmap; seeking a framework that maps to other standards.

**Using both together** (1 mark)
They are highly complementary and commonly used together. NIST CSF's five functions (now six with Govern in v2.0) provide a strategic organisational view; ISO 27001 provides the formal management system structure and certifiable evidence. Many organisations use NIST CSF to communicate security posture to leadership while pursuing ISO 27001 certification for external assurance. The frameworks can be mapped to each other to avoid duplicating effort.

</details>

---

### Q3 (6 marks)
A financial services firm's new regulation requires them to assess the security of their top 20 critical third-party suppliers. Describe a structured third-party risk management assessment process they should follow, identifying what information to gather and how to manage findings.

<details>
<summary>📋 Model Answer</summary>

**1. Tier and Prioritise Suppliers** (1 mark)
Before detailed assessment, classify suppliers by risk level based on: data sensitivity they can access (personal data, financial data, regulated data); depth of network integration (direct network access vs. no access); criticality to operations (what happens if they're unavailable?). This ensures the most thorough assessments go to the highest-risk suppliers.

**2. Document Review and Questionnaire** (2 marks)
For each supplier, request and review:
- Current certifications (ISO 27001, SOC 2 Type II, PCI DSS QSA report) — these provide third-party validation
- Security questionnaire responses (CAIQ — Consensus Assessment Initiative Questionnaire from CSA; or custom)
- Penetration test executive summaries (last 12 months)
- Incident history and breach notifications
- Business continuity and DR plans

Questionnaire topics: data handling and encryption, access controls and MFA, patching practices, incident response, personnel security (background checks), physical security.

**3. Technical Assessment (for highest-risk tier)** (1 mark)
For suppliers with direct network access or handling the most sensitive data: external attack surface scan, review of network connectivity/access lists, review of API security. Some organisations require suppliers to complete a web application penetration test and share results.

**4. Findings and Remediation Management** (1.5 marks)
Classify findings by severity. Agree remediation timelines with suppliers. For critical findings (e.g. no MFA on systems handling your data), set a mandatory remediation deadline — failure to remediate may warrant contract termination or temporary suspension of data sharing. Document accepted risks where remediation isn't immediately feasible.

**5. Contractual Safeguards** (0.5 marks)
Ensure contracts include: breach notification requirements (not just GDPR's 72-hour — require earlier notice); right to audit clauses; security standards requirements; data processing agreement (GDPR); liability provisions; incident response cooperation obligations.

</details>

---

## Section B – Essay Question

### Q4 (20 marks)
*"Compliance with regulatory frameworks is a necessary but insufficient condition for effective information security risk management."*

Drawing on at least three specific regulatory frameworks or standards, critically evaluate this statement. Your answer should address the purpose and limitations of compliance, the relationship between compliance and genuine risk reduction, the risk of "compliance theatre," and how organisations can build a security programme that achieves both.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**The Purpose of Compliance Frameworks (4 marks)**
Regulatory frameworks (GDPR, PCI DSS, NIS2, Cyber Essentials) serve important functions: they establish minimum standards that organisations may not implement voluntarily; they create legal accountability (fines, enforcement) that motivates action from organisations where security lacks business priority; they provide a common vocabulary and evidence structure that enables organisations to demonstrate due care; they protect consumers/citizens by mandating basic protections for sensitive data. PCI DSS specifically exists because card payment security was inadequate before its creation — the mandates drove widespread adoption of encryption and access controls for card data.

**Limitations of Compliance as a Security Strategy (5 marks)**
Compliance is inherently retrospective — frameworks are updated infrequently and lag behind the evolving threat landscape. ISO 27001's Annex A may not include controls relevant to recent threat vectors (prompt injection, supply chain attacks on build pipelines). Compliance is point-in-time — passing an annual audit demonstrates compliance at a snapshot; the security posture may deteriorate between audits. Compliance is minimum-standard — PCI DSS Requirement 8 mandates MFA for remote access to the CDE, but an organisation that meets this exactly while having weak passwords, no monitoring, and no staff training has passed the audit while remaining substantially vulnerable. Compliance is prescription-focused, not risk-focused — organisations implement specific listed controls rather than performing risk assessment to identify their unique highest risks.

**Compliance Theatre (3 marks)**
"Compliance theatre" describes organisations that optimise to pass audits rather than to be genuinely secure. Symptoms: policies exist but aren't read or followed; controls are implemented to satisfy audit criteria but are misconfigured in practice; penetration tests are scoped narrowly to pass rather than to find real vulnerabilities; security questionnaires are answered optimistically; staff are trained to "pass" training assessments rather than genuinely change behaviour. This is rational economic behaviour if regulatory penalties are lower than the cost of genuine security investment — a genuine problem in compliance incentive design.

**Achieving Both Compliance and Security (5 marks)**
Best practice integrates compliance into a risk-driven security programme: use compliance frameworks as the floor, not the ceiling — meet ISO 27001/PCI DSS requirements as a baseline, then conduct genuine risk assessment to identify threats that go beyond the framework's coverage. Map multiple frameworks to a single control set to reduce duplication: when ISO 27001, PCI DSS, and Cyber Essentials all require patch management, one well-implemented patching process with strong evidence satisfies all three. Use compliance as a diagnostic: a gap analysis against Cyber Essentials often reveals genuine security weaknesses that hadn't been addressed. Focus on continuous improvement: genuine security requires regular reassessment, adapting to new threats, and learning from incidents — this aligns with ISO 27001's PDCA cycle. Align security investment with business risk: use quantitative methods (FAIR, ALE) to demonstrate to leadership that security controls address real financial exposures, not just compliance checkboxes.

**Conclusion (3 marks)**
The statement is correct. Compliance is valuable — it ensures minimum standards, creates accountability, and provides evidence of due diligence. But compliance alone cannot produce genuine security because it is static, prescriptive, and minimum-standard. Effective security requires risk-driven, continuous management that uses compliance as a foundation. Organisations that treat compliance as the goal tend to be breached; those that treat it as a byproduct of genuine risk management tend to be more resilient.

</details>

---

## Section C – Multiple Choice

**1.** What does the "E" in COBIT stand for?
- A) Enterprise
- B) Environment
- **C) COBIT does not have a specific acronym — it evolved from "Control Objectives for IT"** ✓
- D) External

*(Note: COBIT was originally an acronym but is now a standalone brand name)*

**2.** In FAIR, what does ARO stand for?
- A) Assessed Risk Output
- **B) Annual Rate of Occurrence** ✓
- C) Annualised Risk Outcome
- D) Asset Risk Overview

**3.** Which type of audit provides ongoing assurance between annual ISO 27001 full audits?
- **A) Surveillance audit** ✓
- B) Penetration test
- C) Risk assessment
- D) Tabletop exercise

**4.** Cyber Essentials Plus differs from Cyber Essentials in that it:
- A) Covers more security domains
- B) Is required for all government contracts
- **C) Includes an externally verified technical assessment** ✓
- D) Is valid for 5 years instead of 1 year

**5.** A vendor requests access to your internal network for a critical integration. Under TPRM, the FIRST step should be:
- A) Conduct a penetration test of the vendor's systems
- **B) Classify the vendor's risk level and data access requirements** ✓
- C) Request the vendor's ISO 27001 certificate
- D) Sign a NDA with the vendor

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next: Digital Forensics →](../08-digital-forensics/notes.md)**
