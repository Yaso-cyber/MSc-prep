# 🃏 Risk Management & GRC Flashcards

---

**Q1:** What does GRC stand for and what does each component address?
> **A:** **G**overnance (strategic direction and accountability — "are we making the right decisions?"), **R**isk (identifying, assessing, and managing what could go wrong), **C**ompliance (meeting legal, regulatory, and contractual obligations). Integrated GRC uses shared data and processes across all three to avoid duplication and conflicting priorities.

---

**Q2:** What is the difference between risk appetite, risk tolerance, and risk capacity?
> **A:** **Risk appetite** — the level of risk the organisation *chooses* to accept to achieve objectives (a strategic decision set by the board). **Risk tolerance** — acceptable variation around the risk appetite; the boundaries within which deviations are permissible. **Risk capacity** — the maximum risk the organisation *can* absorb before operations fail. An organisation might have capacity for £10M loss (capacity) but a board appetite of only £2M (appetite) with tolerance to £2.5M.

---

**Q3:** What is ALE and how is it calculated?
> **A:** **Annualised Loss Expectancy** — the expected annual financial cost of a specific risk. Calculated as: **ALE = SLE × ARO** where SLE (Single Loss Expectancy) = Asset Value × Exposure Factor (% of asset lost per incident), and ARO (Annual Rate of Occurrence) = expected frequency per year. Used to justify security controls: if a control costs less than the ALE reduction it provides, it's cost-effective.

---

**Q4:** What are the five control types by function?
> **A:** (1) **Preventive** — stop incidents before they occur (firewall, access control). (2) **Detective** — identify incidents that have occurred (IDS, logs, SIEM). (3) **Corrective** — fix problems after detection (patching, incident response). (4) **Deterrent** — discourage attackers (warning banners, CCTV). (5) **Compensating** — alternative when primary control isn't feasible (enhanced monitoring when patching isn't immediately possible).

---

**Q5:** What is the FAIR risk model?
> **A:** **Factor Analysis of Information Risk** — a quantitative model that expresses information risk in financial terms. It decomposes risk into: Threat Event Frequency (how often threats occur) × Vulnerability (probability of loss given a threat event) × Loss Magnitude (financial impact). FAIR is valued because it communicates risk in monetary terms that executives and boards understand, enabling cost-benefit analysis of security investment.

---

**Q6:** What is the difference between compliance and security?
> **A:** **Compliance** means meeting defined requirements (laws, regulations, standards) — it's binary (pass/fail), point-in-time, and based on prescribed controls. **Security** means actually protecting against threats — it's continuous, risk-based, and may require controls that go beyond any standard. You can be compliant but not secure (passed the checklist but have unaddressed risks); you can be secure but not compliant (excellent controls, wrong format). Best practice: compliance as the floor, risk management above it.

---

**Q7:** What are the five Cyber Essentials control themes?
> **A:** (1) **Firewalls** — boundary defence and host-based firewalls. (2) **Secure configuration** — harden systems, change defaults. (3) **User access control** — least privilege, account management. (4) **Malware protection** — anti-malware on relevant systems. (5) **Security update management (patching)** — apply patches promptly. Cyber Essentials is the UK government basic cybersecurity certification scheme; required for government suppliers.

---

**Q8:** What is a supply chain/third-party risk and what caused the SolarWinds attack?
> **A:** Third-party risk is the threat to your organisation from security weaknesses in vendors, suppliers, or partners who have access to your data or systems. In SolarWinds (2020), attackers compromised SolarWinds' software build pipeline, inserting malicious code into a legitimate software update (SUNBURST backdoor). The update was digitally signed by SolarWinds' legitimate certificate, making it appear authentic. This was distributed to 18,000+ customers. Lesson: even signed, "trusted" software updates from legitimate vendors can be malicious.

---

**Q9:** What is a Software Bill of Materials (SBOM) and why did Log4Shell make them important?
> **A:** An **SBOM** is a comprehensive inventory of all software components in a product — including direct and transitive (nested) dependencies. Log4Shell (CVE-2021-44228) in the Log4j library was critical because Log4j was embedded in thousands of Java applications as an indirect dependency — many organisations didn't even know they used it. Those with SBOMs identified exposure in hours; those without spent weeks. SBOMs are now increasingly mandated (US Executive Order 14028).

---

**Q10:** What is a major non-conformity in an ISO 27001 audit?
> **A:** A major non-conformity is the **absence or complete failure** of a required element of the ISMS, or a **systemic failure** across multiple instances of a requirement. Major non-conformities prevent certification — they must be remediated and verified before the certificate can be issued. Examples: no risk assessment has been conducted; no security policy exists; no procedures for handling security incidents.

---

**Q11:** What is TPRM and what are the key steps?
> **A:** **Third-Party Risk Management** — the process of managing security risks from external vendors and suppliers. Key steps: (1) Vendor inventory — know who all your vendors are; (2) Risk classification — how critical is this vendor's access/data? (3) Due diligence — review certifications (ISO 27001, SOC 2), security questionnaires; (4) Contractual requirements — security obligations, breach notification, right to audit, DPA for GDPR; (5) Ongoing monitoring — periodic reassessment, continuous monitoring tools; (6) Offboarding — access revoked, data returned/destroyed.

---

**Q12:** What is the NIST Risk Management Framework (RMF)?
> **A:** A seven-step process for managing risk in information systems: (1) Prepare, (2) Categorise (impact level), (3) Select (controls from SP 800-53), (4) Implement, (5) Assess (verify effectiveness), (6) Authorise (senior official accepts residual risk), (7) Monitor (continuous). Widely used in US federal agencies; the "Authorise" step is distinctive — a named senior official explicitly accepts the residual risk of operating the system.

---

**Q13:** Name the four ISACA certifications most relevant to a GRC career.
> **A:** (1) **CISM** (Certified Information Security Manager) — security management and governance. (2) **CISA** (Certified Information Systems Auditor) — IS audit and control. (3) **CRISC** (Certified in Risk and Information Systems Control) — enterprise IT risk. (4) **CGEIT** (Certified in Governance of Enterprise IT) — IT governance. CISM and CISA are the most widely recognised for GRC roles.

---

**Q14:** What is Mean Time to Detect (MTTD) and why does it matter?
> **A:** **MTTD** is the average time between a security incident occurring and the organisation detecting it. It matters because the longer an attacker is present, the more damage they can cause (data stolen, lateral movement, backdoors planted). The industry average dwell time (time before detection) was historically over 200 days — attackers leverage this extensively. Improving MTTD requires better logging, SIEM, and threat hunting. A companion metric, **MTTR (Mean Time to Respond)**, measures time from detection to resolution.

---

*Total: 14 flashcards*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
