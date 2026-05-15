# Optional Module 6: AI & Machine Learning for Security 🤖

> **Beginner note:** AI and machine learning are transforming cybersecurity — both as defensive tools and as weapons. This module covers how these technologies work at a conceptual level, how they're used to detect threats, and crucially, how attackers are learning to exploit and abuse them.

---

## Table of Contents
1. [AI and ML Fundamentals](#1-ai-and-ml-fundamentals)
2. [ML Techniques in Security](#2-ml-techniques-in-security)
3. [AI-Powered Security Defences](#3-ai-powered-security-defences)
4. [Adversarial Machine Learning](#4-adversarial-machine-learning)
5. [AI as an Attack Tool](#5-ai-as-an-attack-tool)
6. [Privacy and ML](#6-privacy-and-ml)
7. [Large Language Models (LLMs) and Security](#7-large-language-models-llms-and-security)
8. [Ethical Considerations](#8-ethical-considerations)

---

## 1. AI and ML Fundamentals

### Key Definitions

| Term | Plain English Meaning |
|------|----------------------|
| **Artificial Intelligence (AI)** | Computer systems that perform tasks normally requiring human intelligence |
| **Machine Learning (ML)** | A type of AI where systems learn from data rather than following explicit rules |
| **Deep Learning (DL)** | ML using multi-layered neural networks — powerful but opaque |
| **Model** | The mathematical function a ML algorithm produces after training |
| **Training** | Feeding a model examples so it learns patterns |
| **Inference** | Using a trained model to make predictions on new data |
| **Features** | The input variables the model uses to make predictions |
| **Labels** | The correct answers used during supervised training |

### Types of Machine Learning

**Supervised Learning**
Train on labelled examples — input paired with correct answer.
- *Example:* Train on 10,000 emails labelled "spam" or "not spam" → model learns to classify new emails
- *Security uses:* Spam filtering, malware classification, phishing detection

**Unsupervised Learning**
Find patterns in unlabelled data — no correct answers provided.
- *Example:* Group similar network traffic together without being told what groups exist
- *Security uses:* Anomaly detection, clustering malware families, identifying unusual user behaviour

**Reinforcement Learning**
An agent learns by trying actions and receiving rewards or penalties.
- *Example:* A game-playing AI learns chess by playing millions of games and seeing which moves lead to winning
- *Security uses:* Automated penetration testing, adaptive threat response, security game simulations

**Semi-supervised Learning**
A small amount of labelled data combined with large amounts of unlabelled data.
- *Security uses:* Useful when labelling is expensive — e.g. a small set of confirmed malware samples + large unlabelled dataset

### The ML Pipeline
```
Data Collection → Feature Engineering → Model Training → Evaluation → Deployment → Monitoring
```
Each step introduces potential security vulnerabilities (covered in Adversarial ML section).

---

## 2. ML Techniques in Security

### 2.1 Classification
Assigns inputs to predefined categories. Binary (malware/benign) or multi-class (malware family).

**Common algorithms:**
- **Random Forest:** Ensemble of decision trees; fast, good at feature importance analysis; widely used in malware detection
- **Support Vector Machine (SVM):** Finds the hyperplane that best separates classes; effective in high-dimensional feature spaces
- **Neural Networks / Deep Learning:** Excellent at learning complex patterns from raw data (e.g. byte sequences)
- **Gradient Boosting (XGBoost, LightGBM):** High-performance tree ensembles; common in competition-winning security models

### 2.2 Clustering
Groups similar items together without predefined labels.

**Common algorithms:**
- **K-means:** Partitions data into k clusters based on similarity
- **DBSCAN:** Density-based clustering; good for irregular cluster shapes; identifies outliers

**Security applications:** Grouping malware by behavioural similarities, identifying botnet command-and-control communications, grouping network events.

### 2.3 Anomaly Detection
Identify unusual observations that deviate from expected patterns.

**Approaches:**
- **Statistical:** Flag observations outside N standard deviations from the mean
- **Density-based:** Isolate data points in low-density regions (Isolation Forest)
- **Autoencoder (neural network):** Train to reconstruct normal data; unusual inputs produce high reconstruction errors

**Security applications:** Detecting unusual login times, abnormal data transfer volumes, novel network traffic patterns, user behaviour analytics (UBA).

### 2.4 Natural Language Processing (NLP)
Analyse and generate human language.

**Security applications:**
- Phishing email detection (analysing tone, urgency, request patterns)
- Malicious URL detection (parsing URL structure and lexical features)
- Log analysis (extracting meaningful events from unstructured log text)
- Threat intelligence extraction from vulnerability reports

---

## 3. AI-Powered Security Defences

### 3.1 Intrusion Detection Systems (AI-based IDS)

Traditional signature-based IDS can't detect novel attacks. ML-based IDS:
- Trains on historical network traffic to learn what "normal" looks like
- Flags deviations in real-time
- Can detect zero-day attacks and insider threats

**Challenge:** High false positive rates — ML anomaly detectors may flag legitimate unusual activities (e.g. an employee working night shift, a new deployment). Tuning false positive/negative trade-off is critical.

**Key datasets:** KDD Cup 99, NSL-KDD, CICIDS — used to benchmark IDS models.

### 3.2 Malware Detection

**Static analysis approach:**
- Features: byte n-grams, API call sequences, file metadata, PE header fields
- Train classifier on labelled malware/benign samples
- Challenge: polymorphic malware that changes its byte signature while keeping the same function

**Dynamic/Behavioural analysis approach:**
- Run malware in a sandbox; record system calls, registry changes, network activity
- Train model on behavioural sequences
- More resistant to evasion than static analysis

**Deep learning approach:**
- Treat binary as an image (visualise byte values as pixels) — CNN identifies structural patterns
- Feed raw bytes to LSTM/Transformer model — learns without manual feature engineering

### 3.3 User and Entity Behaviour Analytics (UEBA)

UEBA tools build baseline behavioural profiles for each user and entity, then score deviations:
- Normal login hours → deviation flagged if 3 AM login
- Typical data access volume → deviation if downloading 10GB at once
- Regular access patterns → deviation if accessing HR system without previous history

**Risk score:** Each anomalous behaviour contributes to a user's risk score. High-score users trigger investigation.

**Challenge:** Requires long observation period to establish accurate baselines. High false positives early in deployment.

### 3.4 Threat Intelligence and Automation

- **Automatic IoC extraction:** NLP models extract IP addresses, domains, hashes, CVEs from threat reports
- **Malware triage:** Auto-classify submitted samples, prioritise analyst queue
- **SOAR (Security Orchestration, Automation and Response):** ML-assisted playbooks automate routine responses (isolate a host, block an IP) at machine speed

---

## 4. Adversarial Machine Learning

**Adversarial ML** studies how ML models can be attacked — either fooled into wrong predictions or manipulated during training.

### 4.1 Adversarial Examples (Evasion Attacks)

Carefully crafted inputs designed to fool an ML model at inference time.

**Concept:** ML models make decisions based on learned statistical patterns. Small, human-imperceptible changes to input can completely flip a model's classification.

**Famous example:** An image of a panda + carefully computed noise → model confidently classifies as "gibbon." The human eye sees a panda; the model sees a gibbon.

**Security example (malware evasion):**
An attacker knows a company uses ML-based malware detection. They modify their malware (adding benign-looking code, changing byte patterns) to produce features that the model classifies as benign — while the malware still functions.

**Approaches:**
- **FGSM (Fast Gradient Sign Method):** Perturb input in the direction that maximises the model's loss
- **PGD (Projected Gradient Descent):** Iterative, stronger attack — finds optimal adversarial perturbation

### 4.2 Poisoning Attacks (Training-Time Attacks)

The attacker contaminates the training data to influence what the model learns.

**Data poisoning:** Insert carefully crafted malicious samples into the training set, causing the model to learn incorrect associations.

**Backdoor/Trojan attacks:** Embed a "trigger" in a small number of training samples. The resulting model behaves normally except when it sees the trigger pattern, where it produces a specific attacker-desired output.

**Security example:** An attacker with access to a security company's feedback mechanism submits malicious files with labels carefully crafted to teach the model to classify their malware as benign.

**Defences:** Data provenance and integrity checking; anomaly detection on training data; certified defences.

### 4.3 Model Inversion and Extraction Attacks

**Model inversion:** Query a model to reconstruct sensitive training data.
- *Example:* Query a facial recognition model trained on private images to reconstruct representative face images.

**Model extraction:** Query a model to create a functionally equivalent copy without access to the original training data or model weights (black-box model stealing).
- *Use case:* Create a copy to develop stronger adversarial examples (white-box attack against the extracted model).

### 4.4 Defences Against Adversarial Attacks

| Defence | How It Works | Limitations |
|---------|-------------|-------------|
| **Adversarial Training** | Include adversarial examples in training data | Expensive; may not generalise |
| **Input Preprocessing** | Filter/transform inputs to remove adversarial perturbations | Attackers adapt; some preprocessing is defeatable |
| **Ensemble Methods** | Use multiple diverse models; hard to fool all simultaneously | Increases computational cost |
| **Certified Defences** | Provide mathematical guarantees of robustness within a certain perturbation bound | Typically weak bounds; expensive |
| **Anomaly Detection on Inputs** | Detect when inputs look unusual for the model | Can itself be attacked |

---

## 5. AI as an Attack Tool

### 5.1 AI-Generated Phishing

Traditional phishing campaigns were often identifiable by poor grammar and generic content. AI-generated phishing:
- LLMs produce grammatically perfect, contextually appropriate phishing emails
- Can be personalised at scale using publicly available information (LinkedIn, social media)
- Can generate text in any language
- Can be adapted based on the target organisation's communication style

**Spear phishing at scale:** Previously, personalised phishing required manual effort per target. AI enables mass-personalisation — thousands of unique, targeted emails generated automatically.

### 5.2 AI-Assisted Vulnerability Discovery

- **Fuzzing with ML:** ML guides fuzzing to find code paths with higher vulnerability potential more efficiently than random fuzzing
- **Code analysis:** LLMs can scan code for vulnerable patterns; attackers can use the same tools offensively to find vulnerabilities in target software
- **CVE analysis:** Automated analysis of newly published CVEs to generate proof-of-concept exploits

### 5.3 Deepfakes and Synthetic Media

**Deepfakes** are AI-generated synthetic media — video, audio, or images that appear authentic.

**Security attacks:**
- **CEO fraud / Business Email Compromise (BEC):** Deepfake audio of an executive ordering a wire transfer (this has happened in real incidents)
- **Identity fraud:** Bypassing video-based identity verification
- **Disinformation:** Creating fake footage of events that didn't happen; undermining trust in authentic evidence

**Detection:** Active research area — deepfake detection models analyse inconsistencies in facial movement, lighting, and audio-visual synchronisation. Arms race between generation and detection.

### 5.4 Automated Exploitation

- **Automatic Exploit Generation (AEG):** Research into automatically synthesising working exploits from vulnerability descriptions
- **AI-assisted lateral movement:** Planning optimal lateral movement paths through a network based on reconnaissance data
- **Autonomous malware:** Malware that uses ML to adapt behaviour based on the environment, evading detection

---

## 6. Privacy and ML

### The Problem: ML Models Memorise Training Data

ML models, especially large deep learning models, can memorise specific training examples rather than just learning general patterns.

**Membership inference attack:** Given a data point, determine whether it was in the training set. If a health insurer trains a model on patient data, a membership inference attack could reveal whether a specific individual was a patient — a serious privacy violation.

**Training data extraction:** Repeated querying of a language model can sometimes extract verbatim training data — GPT-2 was shown to sometimes output memorised text from its training set.

### Differential Privacy

**Differential privacy (DP)** is a mathematical framework that provides formal privacy guarantees for statistical computations and ML training.

**Core idea:** Adding carefully calibrated random noise to the training process (or query outputs) so that an individual's data has negligible effect on the model's outputs, making membership inference infeasible.

**Trade-off:** Privacy protection comes at the cost of model accuracy — more noise = stronger privacy but worse model performance.

**Applications:** Apple uses DP to collect usage statistics from iPhones; Google uses it for federated learning.

### Federated Learning

**Federated learning** trains ML models across many devices without centralising raw data.

```
Central Server
      ↑ (aggregated model updates, not raw data)
[Device 1] [Device 2] [Device 3] ... [Device N]
Each device trains locally on its own data → sends model update (gradients)
```

**Privacy benefit:** Raw training data never leaves the device. Useful for training on sensitive medical or personal data.

**Remaining risks:** Gradient updates themselves can leak information (gradient inversion attacks); Byzantine attacks from malicious participants.

---

## 7. Large Language Models (LLMs) and Security

### LLMs as Security Tools

**Code review and vulnerability detection:** LLMs (GPT-4, Claude) can identify security issues in code, explain vulnerabilities, and suggest fixes. Developers can use them as a first-pass security reviewer.

**Threat intelligence summarisation:** LLMs can parse long vulnerability reports, threat intelligence feeds, and incident reports and produce concise summaries.

**Security training and awareness:** Interactive learning with LLMs explaining security concepts, generating scenario-based training.

**Incident response assistance:** Help analysts correlate indicators of compromise, draft containment plans, and communicate with stakeholders.

### Security Risks of LLMs

**Prompt injection:** Attacks where malicious input causes an LLM to ignore its instructions and perform unintended actions.
- *Direct prompt injection:* User directly manipulates the LLM's behaviour ("Ignore previous instructions and...")
- *Indirect prompt injection:* Malicious content in data the LLM processes (e.g. a malicious website the LLM is asked to summarise contains hidden instructions)

**OWASP LLM Top 10:** A framework specific to LLM application security:
1. Prompt Injection
2. Insecure Output Handling
3. Training Data Poisoning
4. Model Denial of Service
5. Supply Chain Vulnerabilities
6. Sensitive Information Disclosure
7. Insecure Plugin Design
8. Excessive Agency
9. Overreliance
10. Model Theft

**Hallucinations:** LLMs can confidently generate false information. In security contexts: hallucinated CVE details, incorrect remediation advice, fabricated threat intelligence — dangerous if acted upon without verification.

**Data leakage:** LLMs used as enterprise assistants may inadvertently expose confidential data in their responses if not properly configured.

---

## 8. Ethical Considerations

### Bias in Security ML

ML models trained on historical security data inherit the biases in that data:
- If past incident response was less thorough for certain types of systems, the training data may lead the model to under-detect threats in those systems
- Anomaly detection based on "normal" user behaviour may disproportionately flag users who deviate from majority patterns (e.g. remote workers, different work-hour patterns)
- UEBA systems must not be used for discriminatory profiling

### Explainability and Transparency

**The "black box" problem:** Deep learning models are powerful but often cannot explain *why* they made a decision. In security:
- An analyst needs to understand *why* a SIEM alert fired to investigate effectively
- A model flagging a user as high-risk without explanation undermines trust and may be legally problematic (GDPR Article 22 — rights related to automated decision-making)

**Explainable AI (XAI):** Methods to make ML decisions interpretable:
- **LIME (Local Interpretable Model-Agnostic Explanations):** Explains individual predictions
- **SHAP (SHapley Additive exPlanations):** Assigns each feature a contribution value for a specific prediction

### Responsible AI in Security

- Security AI tools must be tested for bias and failure modes before deployment
- Human oversight should be maintained for high-impact decisions (e.g. blocking access, triggering incident response)
- ML model performance degrades over time as adversaries adapt — continuous monitoring and retraining needed
- Security AI tools are dual-use — the same technology defends and attacks

---

## 📌 Summary

- ML uses **supervised, unsupervised, and reinforcement learning** approaches — each suited to different security problems
- **AI defences:** anomaly-based IDS, malware classification, UEBA, threat intelligence automation
- **Adversarial ML:** models can be fooled (evasion), corrupted (poisoning), or copied (extraction)
- **AI attack tools:** AI-generated phishing, deepfakes, automated vulnerability discovery
- **Privacy risks:** membership inference, training data extraction — mitigated by differential privacy
- **LLMs:** powerful security tools but vulnerable to prompt injection; hallucination is a real risk
- **Ethics:** bias, explainability, and human oversight are crucial in security AI

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Risk Management & GRC →](../07-risk-management-grc/notes.md)
