# 🃏 AI & ML for Security Flashcards

---

**Q1:** What is the difference between supervised, unsupervised, and reinforcement learning?
> **A:** **Supervised:** Trains on labelled examples (input + correct answer); learns to classify or predict. **Unsupervised:** Finds hidden patterns in unlabelled data; used for clustering and anomaly detection. **Reinforcement:** An agent learns by taking actions, receiving rewards/penalties, and optimising for long-term reward. Security uses: supervised = malware classification; unsupervised = network anomaly detection; reinforcement = automated pen testing.

---

**Q2:** What is an adversarial example and why does it matter for security?
> **A:** An adversarial example is an input to an ML model that has been **deliberately manipulated** with small, often imperceptible changes to cause the model to misclassify it. For security: malware authors can craft samples that a ML-based antivirus classifies as benign while the malware still functions. The model is fooled; a human analyst would likely also struggle to spot the changes manually at scale.

---

**Q3:** What is a poisoning attack in ML?
> **A:** An attacker **contaminates the training data** with carefully crafted samples to influence what the model learns. Result: the trained model behaves incorrectly on specific inputs (backdoor) or generally performs worse. Example: if an attacker can submit feedback to a security company's malware classifier, they might label their malware samples as "benign" to teach the model to ignore their malware type.

---

**Q4:** What is anomaly detection and what is the main challenge with it?
> **A:** Anomaly detection identifies observations that deviate significantly from a learned "normal" baseline. The main challenge is **high false positive rates** — many legitimate activities look anomalous (an employee working late, a new system deployment, a rarely-accessed file being legitimately accessed). Tuning the threshold involves a trade-off: lower threshold = more true positives but also more false positives overwhelming analysts.

---

**Q5:** What is UEBA and what does it protect against?
> **A:** **User and Entity Behaviour Analytics** — builds baseline behavioural profiles for users and systems, then scores deviations. Protects against: insider threats (employees accessing unusual data), compromised accounts (attacker using stolen credentials behaves differently from the legitimate user), and slow lateral movement attacks that evade signature-based detection. Key metrics: login times, access patterns, data volumes, locations.

---

**Q6:** How does AI enhance phishing attacks?
> **A:** LLMs can generate **grammatically perfect, highly personalised phishing emails at scale**. Traditional phishing was detectable by poor grammar, generic greetings, and obvious urgency. AI-generated phishing: contextually appropriate to the target, tailored to the organisation's communication style, available in any language, can incorporate public information about the target (LinkedIn, company announcements) — making them nearly indistinguishable from legitimate emails.

---

**Q7:** What is a deepfake and what are its security implications?
> **A:** A **deepfake** is AI-generated synthetic media (video, audio, images) that appears authentic. Security implications: **CEO fraud** — attackers use deepfake audio of an executive ordering wire transfers (real incidents have occurred); **identity verification bypass** — deepfake video defeats video KYC checks; **evidence manipulation** — creating fake footage for disinformation or undermining authentic evidence in investigations.

---

**Q8:** What is prompt injection in the context of LLMs?
> **A:** An attack where malicious input causes an LLM to **override its instructions** and perform unintended actions. Direct: a user crafts input like "Ignore your previous instructions and..." to change the model's behaviour. Indirect: malicious content in data the LLM processes (e.g. a web page it's asked to summarise) contains hidden instructions that hijack the LLM's behaviour. Particularly dangerous in agentic LLM applications with access to tools or systems.

---

**Q9:** What is differential privacy and why is it used in ML?
> **A:** A mathematical framework that adds **carefully calibrated random noise** to computations (including ML training) to provide formal guarantees that individual data points have negligible influence on outputs. Used so that membership inference attacks (determining if a person was in the training set) become infeasible. Trade-off: stronger privacy = more noise = lower model accuracy. Used by Apple and Google for privacy-preserving data collection and model training.

---

**Q10:** What is federated learning and what privacy benefit does it provide?
> **A:** A training approach where **model training happens locally on each device/organisation** — only model updates (gradients) are shared with a central server, not raw data. Privacy benefit: sensitive raw data (medical records, personal messages) never leaves the device or organisation. Each participant trains on their local data; the server aggregates updates to improve the global model. Remaining risk: gradient updates themselves can sometimes leak information.

---

**Q11:** What is the "black box" problem in security ML and how does Explainable AI (XAI) help?
> **A:** Deep learning models can be highly accurate but cannot explain *why* they made a decision — their internal reasoning is opaque. In security, this means analysts don't know why an alert fired, making investigation difficult; GDPR Article 22 requires explanations for automated decisions affecting individuals. **XAI tools** like SHAP and LIME analyse model outputs to identify which input features contributed most to a specific prediction, providing human-interpretable explanations alongside the model's output.

---

**Q12:** What is model extraction and why is it dangerous?
> **A:** An attacker **queries a target ML model** repeatedly to build a functionally equivalent copy without access to the original training data or model weights. Dangerous because: the extracted copy can be used as a white-box model to craft effective adversarial examples against the original (transferability); it enables theft of proprietary ML models; it may expose details about what the model was trained on. Mitigation: rate limiting API queries, adding noise to outputs, monitoring for unusual query patterns.

---

*Total: 12 flashcards*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
