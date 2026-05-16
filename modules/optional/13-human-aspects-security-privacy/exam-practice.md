# Exam Practice: Human Aspects of Information Security and Privacy

---

## Section A — Short Answer Questions

**Q1.** Explain why users engage in insecure workarounds such as writing passwords on sticky notes, and what this reveals about the relationship between security and usability.

> **Model Answer:** Users who write down passwords typically do so because password policies (complexity requirements, frequent mandatory changes, no reuse) make it cognitively impossible to remember distinct passwords for many systems. The workaround is entirely rational from the user's perspective: it solves their immediate problem (needing to log in) at a cost (sticky note visible to colleagues) that feels smaller than the cognitive burden of complex passwords. This reveals that poorly designed security creates an adversarial relationship between systems and users — users aren't "the enemy" but rational agents optimising within the constraints imposed on them. The solution is better design (password managers, FIDO2/passkeys, sensible policies per NIST 800-63b), not blaming users for predictable responses to impossible requirements.

---

**Q2.** Describe how Cialdini's principles of influence are exploited in a sophisticated spear phishing attack targeting a finance department employee.

> **Model Answer:** A well-crafted spear phishing attack might use: Authority (email appears to come from the CEO or CFO, or impersonates HMRC/FCA); Urgency/Scarcity ("This payment must be processed today before the market closes or we lose the contract"); Social proof ("Our other finance teams have already processed similar requests"); Liking (the attacker may have researched LinkedIn to reference real colleagues and use first-name familiarity); Commitment (smaller requests first — "Can you confirm our bank details?" before the larger "Please transfer £50,000"). Together these bypass the target's deliberate analytical thinking (System 2) and trigger fast, emotional, habitual responses (System 1). This is why technical controls (SPF/DKIM email authentication, four-eyes verification for large transfers) are necessary as process-level safeguards.

---

**Q3.** What is Nissenbaum's theory of Contextual Integrity and how does it provide a more nuanced account of privacy than "control over personal information"?

> **Model Answer:** The "control" model of privacy (Westin) says privacy is violated when someone loses control over their information. This fails to explain why information flows between people with consent can still feel like privacy violations. Contextual Integrity says privacy norms are defined by the social context in which information is shared, not by the information itself. Medical information shared with a doctor flows appropriately to a specialist or pharmacist (same medical context) but not to an employer (different context with incompatible norms). This explains: why sharing someone's home address with a new employer feels wrong even if the employer "needed" it; why repurposing social media data for background checks feels intrusive even though the posts were "public." It's the mismatch of context norms, not just the loss of control, that constitutes the privacy violation.

---

## Section B — Essay Questions

**Q4.** "Security awareness training is largely ineffective and organisations should focus their investment on technical controls instead." Critically evaluate this view.

> **Guidance:** Evidence for ineffectiveness: studies show training produces short-term click rate reduction in phishing simulations but rates recover; compliance-based tick-box training doesn't change behaviour; knowledge ≠ behaviour. Evidence for effectiveness: well-designed, continuous, role-specific training does produce measurable improvement; Threat Sharing (CiSP) shows behaviour change is possible; gamified/simulation-based approaches show promise. Counter: the question is false dichotomy — both technical AND human controls are needed. Technical controls can prevent many attacks but can't eliminate all social engineering (even sophisticated employees click links; MFA still requires human to approve push notification). Discuss: security culture (norms, attitudes) matters more than one-off training; leadership models security behaviour; psychological safety to report mistakes. Reference PMT, COM-B, nudge theory. Conclude: investment priorities should depend on threat model and context, but dismissing human factors entirely misunderstands where most breaches begin.

---

**Q5.** Discuss the tension between state surveillance for national security purposes and citizens' right to privacy. To what extent can legal frameworks resolve this tension?

> **Guidance:** Arguments for surveillance: terrorism, child exploitation, organised crime require intelligence capabilities; democratic societies have a responsibility to protect citizens. Arguments against: mass surveillance ineffective (too much data; Snowden revelations showed GCHQ/NSA bulk collection didn't demonstrably prevent attacks); chilling effects on free expression, journalism, activism; disproportionate impact on minorities; power asymmetry (state knows everything about citizens; citizens know little about state). Legal frameworks: UK IPA 2016 — authorises bulk collection, equipment interference, with oversight by Investigatory Powers Commissioner; ECHR Article 8 (private life); challenge in Big Brother Watch v UK (ECHR found UK surveillance breached ECHR). EU: GDPR; ECJ invalidated Privacy Shield citing NSA surveillance. Can law resolve it? Partially: requirements for warrants, oversight, proportionality tests, sunset clauses. Limits: law requires enforcement; intelligence agencies operate in opacity; democratic accountability is imperfect; technology evolves faster than legislation. Reference Snowden, Pegasus, Foucault panopticon, chilling effects research.

---

**Q6.** Drawing on relevant psychological theories, explain why fear-based cybersecurity communications often fail and outline an evidence-based approach to designing more effective security behaviour change interventions.

> **Guidance:** Fear appeals: Protection Motivation Theory (Rogers) — fear alone activates threat appraisal but without coping efficacy information, people engage in maladaptive responses (denial, fatalism, avoidance) rather than protective action. Extended Parallel Process Model: high fear + low efficacy = danger control (deny/avoid); high fear + high efficacy = fear control (take protective action). Historical evidence: "scared straight" programmes, HIV fear campaigns — often ineffective or backfired. Design for effective intervention: (1) Address both threat AND efficacy — not just "you'll be hacked" but "here's the specific action you can take in 2 minutes"; (2) Use COM-B/Capability-Opportunity-Motivation — ensure people have the skill, the environment makes it easy, and they are appropriately motivated; (3) Specificity over vagueness — "use a password manager and here's how" over "use strong passwords"; (4) Social norms — "most of your peers do X" activates descriptive norms; (5) Nudge/default setting — make MFA the default (opt-out); (6) Remove barriers — if MFA is hard to set up, people won't; frictionless implementation matters; (7) Continuous reinforcement — behaviour decays without it; micro-learning quarterly beats annual lecture.
