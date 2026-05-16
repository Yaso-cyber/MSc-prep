# 📝 AI & ML for Security – Practice Exam

> Allow approximately 90 minutes. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain what adversarial machine learning is. Describe the difference between an evasion attack and a poisoning attack, providing a concrete security example of each. What are the main challenges in defending against these attacks?

<details>
<summary>📋 Model Answer</summary>

**Adversarial ML** (1 mark)
The study of how ML models can be deliberately attacked — either by manipulating inputs to cause misclassification (inference-time attacks) or by corrupting the training process to produce a flawed model (training-time attacks).

**Evasion Attack** (2.5 marks)
An evasion attack manipulates input at inference time so the model misclassifies it, while leaving the underlying content functionally intact from the attacker's perspective. The model's decision boundary is exploited rather than changed.

*Security example:* A malware author knows a company uses a deep learning antivirus. They use the Fast Gradient Sign Method (FGSM) to compute small byte-level changes to their malware binary that shift it across the model's classification boundary from "malicious" to "benign" — the malware still executes its payload but is invisible to the ML-based AV. The changes might be appending dead code, padding, or altering non-functional byte sections.

**Poisoning Attack** (2.5 marks)
A poisoning attack occurs during training — the attacker contaminates the training dataset with carefully crafted samples to influence the model's learned behaviour.

*Security example:* A threat intelligence platform crowdsources malware labels from security researchers. An adversary submits their malware samples with "clean" labels repeatedly over several months. When the platform retrains its detection model, it incorporates these poisoned labels, and the resulting model has learned to classify that malware family as benign. The attacker has effectively trained a backdoor into the defender's model.

**Challenges in Defence** (2 marks)
- **Arms race dynamic:** Any specific defence can potentially be evaded once the attacker knows about it. Adversarial training (adding adversarial examples to training data) helps but doesn't provide full robustness.
- **Transferability:** Adversarial examples crafted for one model often transfer to other models, meaning black-box defences aren't fully protective.
- **No universal defence:** Certified defences (with mathematical robustness guarantees) only work within small perturbation bounds; strong attacks exceed those bounds. Preprocessing defences can themselves be defeated.
- **Detection difficulty:** Distinguishing adversarial inputs from legitimate inputs is an unsolved problem in general.

</details>

---

### Q2 (6 marks)
Describe three ways that AI and large language models (LLMs) can be used as *offensive* tools by attackers. For each, explain the specific security threat created and what defences or mitigations exist.

<details>
<summary>📋 Model Answer</summary>

**1. AI-Generated Personalised Phishing** (2 marks)
LLMs generate grammatically flawless, contextually tailored phishing emails at scale. By combining publicly available information (LinkedIn profiles, company news) with LLM generation, attackers create personalised spear-phishing emails that appear genuinely from a known contact or authority figure. Previously, spear phishing required manual effort limiting scale; LLMs remove this bottleneck.
*Defences:* Advanced email filtering that analyses behavioural patterns, not just keywords; user training focused on recognising manipulation tactics rather than grammar errors; multi-factor authentication so that even successful phishing (stealing a password) doesn't immediately grant access.

**2. Deepfake Audio/Video for Fraud** (2 marks)
AI voice cloning and video synthesis create convincing impersonations. Attackers generate deepfake audio of a CEO authorising a wire transfer, or a deepfake video for identity verification bypass. Several real cases involve deepfake audio successfully deceiving finance staff into transferring large sums.
*Defences:* Establish out-of-band verification for high-value transactions (a fixed callback number, not the one in the email); use authentication protocols that don't rely on voice/video alone; implement "safe word" systems for internal sensitive communications; educate staff about deepfake capabilities.

**3. AI-Assisted Vulnerability Discovery and Exploit Generation** (2 marks)
LLMs can analyse codebases for vulnerable patterns (e.g. insecure API usage, missing input validation) faster than manual review. Attackers can point LLMs at open-source software, configuration files, or API documentation to identify exploitable weaknesses. Research has demonstrated LLMs generating proof-of-concept exploit code when given CVE descriptions.
*Defences:* Defenders should use the same tools proactively — LLM-assisted code security review and static analysis in CI/CD pipelines; responsible disclosure processes to patch vulnerabilities before attackers can develop exploits; monitor vulnerability disclosure channels and prioritise patching.

</details>

---

### Q3 (6 marks)
What is the "black box" problem with deep learning models used in security? Why does this matter from both an operational and a legal perspective? Describe two approaches to explainable AI (XAI) that can address this.

<details>
<summary>📋 Model Answer</summary>

**The Black Box Problem** (2 marks)
Deep learning models (neural networks) perform transformations through dozens or hundreds of layers, producing outputs through mathematical operations that are not human-interpretable. Unlike a decision tree (which produces an explicit rule: "if X and Y then Z"), a neural network cannot directly explain why it produced a specific output. The model may be highly accurate but its internal reasoning is opaque — hence "black box."

**Operational Impact** (1 mark)
Security analysts need to understand *why* an alert fired to investigate effectively. A SIEM generating alerts from a black-box model provides no investigative direction — analysts can't determine whether an alert is a true positive or a false positive without separate investigation. This undermines the efficiency gains from ML and can lead to alert fatigue if analysts cannot prioritise meaningfully.

**Legal Impact (GDPR Article 22)** (1 mark)
GDPR Article 22 grants individuals rights regarding "automated individual decision-making, including profiling." If a security system flags a person as high-risk and this leads to adverse action (access revocation, investigation, employment consequences), the organisation must be able to provide a meaningful explanation. A black-box model that "just says they're suspicious" is legally insufficient.

**XAI Approach 1: SHAP (SHapley Additive exPlanations)** (1 mark)
Based on game theory's Shapley values, SHAP assigns each input feature a contribution value for a specific prediction. For a malware classification, SHAP might show: "This file was classified as malicious 89% due to the `CreateRemoteThread` API call, 7% due to the `RegSetValueEx` call, and 4% due to unusual entropy in the `.text` section." Analysts see exactly which features drove the decision, allowing rapid triage and tuning.

**XAI Approach 2: LIME (Local Interpretable Model-Agnostic Explanations)** (1 mark)
LIME builds a simple, interpretable local model (e.g. linear model) that approximates the complex model's behaviour around a specific data point. It generates perturbed versions of the input, observes how the complex model responds, and fits a simple model to explain those responses locally. For a phishing email detected as malicious, LIME might highlight which specific words or phrases most contributed to the classification — enabling analysts to quickly understand the alert.

</details>

---

## Section B – Essay Question

### Q4 (20 marks)
*"Machine learning offers transformative potential for cybersecurity defence, but its introduction also creates new attack surfaces and risks that must be carefully managed."*

Critically evaluate this statement. In your answer, discuss: three specific defensive applications of ML in security and their limitations; the major adversarial ML threats they introduce; the privacy implications of training security ML models; and what a responsible deployment approach should look like.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Defensive Applications and Limitations (8 marks)**

*1. ML-Based Malware Detection*
Value: Detects novel malware that evades signature-based detection by learning behavioural and structural patterns; can classify malware families; processes far more samples than human analysts.
Limitations: Adversarial evasion — attackers craft malware that crosses the model's classification boundary; concept drift — malware evolves, model trained on old data becomes less effective; requires large labelled training datasets; high-profile false positive incidents can damage trust.

*2. Anomaly-Based Intrusion Detection / UEBA*
Value: Detects insider threats, compromised accounts, and sophisticated attacks that generate no known signatures; provides risk scores to prioritise analyst attention.
Limitations: High false positive rates during initial deployment; expensive training period to establish baselines; expensive for analyst teams to investigate all alerts; sophisticated adversaries may "train" the system by slowly altering normal behaviour over time (slow-burn attacks that stay below anomaly thresholds).

*3. Automated Threat Intelligence Processing / NLP*
Value: Extracts indicators of compromise from unstructured reports at scale; summarises threat reports; correlates intelligence across multiple feeds faster than humans.
Limitations: LLM hallucinations can produce incorrect CVE details or fake IoCs, potentially wasted on analyst investigation; extraction models may miss context or misattribute threat actors; garbage-in, garbage-out — quality depends on quality of intelligence sources.

**Adversarial Threats Introduced (5 marks)**

Deploying ML creates new attack surfaces: evasion attacks target inference-time classification — attackers specifically craft inputs to defeat deployed models; poisoning attacks target training pipelines — if training data sources can be contaminated (e.g. crowdsourced threat intel), models can be systematically blinded; model extraction allows adversaries to create copies for developing stronger attacks; model inversion/membership inference can reveal sensitive information about what data was used to train the model. The "arms race" nature means adversaries who know which ML system is deployed can specifically optimise against it — threat intelligence about defensive ML deployments becomes valuable to attackers.

**Privacy Implications (4 marks)**

Security ML models are often trained on network traffic, system logs, user behaviour, and endpoint data — all potentially containing sensitive personal information. Training on this data may capture individual users' personal communications, browsing patterns, or health-related searches. Key concerns: membership inference attacks can reveal whose data was used; if models are shared or API-accessed, training data may be partially extractable; GDPR requires a lawful basis for processing personal data in this way; employee monitoring via UEBA raises data protection and employment law questions (proportionality, transparency). Differential privacy and federated learning can mitigate some risks but with accuracy trade-offs.

**Responsible Deployment (3 marks)**

Key principles: (1) **Human oversight** — ML should augment analysts, not replace them for high-stakes decisions; a human should review before taking significant action; (2) **Continuous monitoring and retraining** — models degrade as the environment changes; performance metrics must be tracked in production; (3) **Bias testing** — test models for disparate impacts on different user groups before deployment; (4) **Explainability by design** — choose models or add XAI layers so analysts can investigate alerts effectively; (5) **Red-teaming** — have offensive teams specifically try to evade deployed ML defences before and after deployment; (6) **Privacy impact assessment** — assess what personal data the model processes and ensure compliance with data protection requirements.

</details>

---

## Section C – Multiple Choice

**1.** Which type of ML attack manipulates a model's training data?
- A) Evasion attack
- **B) Poisoning attack** ✓
- C) Extraction attack
- D) Inversion attack

**2.** What is federated learning's primary privacy benefit?
- **A) Raw training data never leaves the local device/organisation** ✓
- B) The model is encrypted during training
- C) No model updates are shared with the server
- D) Training uses only public datasets

**3.** Which GDPR article is most relevant to automated security decision-making about individuals?
- A) Article 5 (Data protection principles)
- B) Article 17 (Right to erasure)
- **C) Article 22 (Automated individual decision-making)** ✓
- D) Article 32 (Security of processing)

**4.** What is the Fast Gradient Sign Method (FGSM)?
- A) A method for fast neural network training
- B) A technique for signing ML models cryptographically
- **C) A method for computing adversarial perturbations by following the gradient of the loss** ✓
- D) A gradient descent optimisation algorithm

**5.** What security risk is unique to LLM-based applications?
- A) SQL injection
- **B) Prompt injection** ✓
- C) Buffer overflow
- D) Cross-site scripting

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next: Risk Management & GRC →](../07-risk-management-grc/notes.md)**
