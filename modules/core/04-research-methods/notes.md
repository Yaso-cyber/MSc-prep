# Core Module 4: Research Methods in Cyber Security 📖

> **About this module:** This module gives you the tools to complete an excellent MSc project. It covers how to use academic literature, qualitative and quantitative research methods, and how to structure and write a dissertation. These skills will be valuable throughout your career, not just for the MSc.

---

## Table of Contents
1. [What is Research?](#1-what-is-research)
2. [Literature Review](#2-literature-review)
3. [Research Design](#3-research-design)
4. [Qualitative Research Methods](#4-qualitative-research-methods)
5. [Quantitative Research Methods](#5-quantitative-research-methods)
6. [Mixed Methods Research](#6-mixed-methods-research)
7. [Research Ethics](#7-research-ethics)
8. [Writing the Dissertation](#8-writing-the-dissertation)
9. [Project Management for the Dissertation](#9-project-management-for-the-dissertation)
10. [Common Pitfalls and How to Avoid Them](#10-common-pitfalls-and-how-to-avoid-them)

---

## 1. What is Research?

**Research** is a systematic process of enquiry aimed at generating new knowledge, testing existing theories, or solving practical problems.

### Types of Research
| Type | Goal | Example in Cyber Security |
|------|------|--------------------------|
| **Fundamental/Basic** | Generate new theoretical knowledge | Proving a new cryptographic protocol is secure |
| **Applied** | Solve a specific practical problem | Developing a better malware detection algorithm |
| **Evaluative** | Assess effectiveness of something existing | Comparing EDR products against a test suite |
| **Exploratory** | Understand a new phenomenon | Studying how users actually behave under phishing simulation |
| **Descriptive** | Document what exists | Analysing patterns in a dataset of ransomware incidents |

### The Research Process
1. Identify the research problem/question
2. Review existing literature
3. Choose a research methodology
4. Collect data
5. Analyse data
6. Draw conclusions and discuss findings
7. Write up and present

---

## 2. Literature Review

A **literature review** surveys existing academic and professional work relevant to your research question. It is not a simple summary — it is a critical analysis that situates your work within the existing body of knowledge.

### Purpose of a Literature Review
- Establish what is already known about your topic
- Identify gaps in knowledge that your research addresses
- Provide a theoretical foundation for your work
- Demonstrate academic rigour and awareness

### How to Search for Literature

**Academic Databases for Cyber Security**
- **Google Scholar** — broad, free, links to many sources
- **IEEE Xplore** — essential for technical/engineering papers
- **ACM Digital Library** — key for computing science research
- **ScienceDirect** — general science including security topics
- **arXiv (cs.CR)** — preprints, often ahead of formal publication
- **SSRN** — social sciences and law (useful for governance/legal topics)
- **RHUL Library Catalogue** — access to journals via your student login

**Search Strategy**
- Use Boolean operators: `AND`, `OR`, `NOT`
  - Example: "phishing" AND "machine learning" NOT "spam"
- Use quotation marks for exact phrases: `"zero trust architecture"`
- Use truncation: `authenticat*` finds authentication, authenticating, authenticator
- Check reference lists of key papers for additional sources (forward/backward citation chaining)

### Evaluating Sources
Apply the **CRAAP Test**:
| Criterion | Question to Ask |
|-----------|---------------|
| **Currency** | How recent is it? Is it still relevant? (Fast-moving field — papers >5 years old may be outdated) |
| **Relevance** | Does it actually address your research question? |
| **Authority** | Who wrote it? Are they an expert? Is the journal/conference respected? |
| **Accuracy** | Is it peer-reviewed? Are claims supported with evidence? |
| **Purpose** | Is it objective, or is there an agenda (vendor marketing, advocacy)? |

**Peer-reviewed conferences** to know in cyber security:
- IEEE Security & Privacy (S&P) — top-tier
- USENIX Security — top-tier
- ACM CCS — top-tier
- NDSS — highly respected
- Black Hat / DEF CON — practitioner-focused, not always peer-reviewed

### Structure of a Literature Review
1. **Introduction** — scope of the review, how sources were selected
2. **Thematic sections** — group sources by theme, not chronologically
3. **Critical comparison** — where do sources agree? Where do they conflict?
4. **Gap identification** — what hasn't been studied? What does your work contribute?
5. **Conclusion** — summarise the state of knowledge and link to your research question

---

## 3. Research Design

**Research design** is the overall strategy for answering your research question. It determines your methodology, data sources, and analysis approach.

### Key Questions in Research Design
- What is my research question? (Be specific)
- What type of knowledge am I seeking? (Descriptive, explanatory, predictive)
- What data do I need? (Existing datasets, new surveys, experiments, case studies)
- How will I collect that data? (Methodology)
- How will I analyse it? (Qualitative coding, statistical analysis, etc.)
- What are the limitations? (Sampling bias, limited generalisability, ethical constraints)

### Research Paradigms
| Paradigm | Assumption | Methods |
|----------|-----------|--------|
| **Positivism** | Reality is objective; can be measured | Quantitative, experimental, statistical |
| **Interpretivism** | Reality is socially constructed; context matters | Qualitative, interviews, ethnography |
| **Pragmatism** | Use whatever works to answer the question | Mixed methods |

Most cyber security research sits in positivism (technical measurements) or pragmatism (mixed approaches for sociotechnical problems).

---

## 4. Qualitative Research Methods

**Qualitative research** focuses on understanding meanings, experiences, and contexts rather than measuring quantities.

### When to Use Qualitative Methods
- Exploring human behaviour around security (why do users ignore warnings?)
- Understanding organisational processes (how does incident response work in practice?)
- Policy and governance research
- Case studies of specific incidents or organisations

### Key Qualitative Methods

**Interviews**
- **Structured:** Fixed questions, same order for all participants (easier to compare)
- **Semi-structured:** Core questions with freedom to probe interesting answers (most common in research)
- **Unstructured:** Conversational; useful for exploratory early-stage research
- Consider: participant consent, anonymisation, recording permissions

**Focus Groups**
- Group discussion to gather collective perspectives
- Useful for studying how security awareness works in teams
- Risk: dominant voices can suppress minority opinions (groupthink)

**Observation / Ethnography**
- Watching how people actually behave (vs. how they say they behave)
- Valuable for usable security research
- Time-intensive; access can be difficult to obtain

**Document Analysis / Content Analysis**
- Analysing policies, incident reports, news articles, social media
- Systematic coding of themes
- Useful for studying regulatory compliance or media framing of incidents

### Qualitative Analysis: Thematic Analysis
1. Familiarise yourself with the data
2. Generate initial codes (label segments of data)
3. Search for themes (cluster related codes)
4. Review and refine themes
5. Define and name themes
6. Write up with illustrative quotes

---

## 5. Quantitative Research Methods

**Quantitative research** collects and analyses numerical data, often to test hypotheses or identify patterns.

### When to Use Quantitative Methods
- Measuring the effectiveness of a security control
- Statistical analysis of attack data or breach reports
- Performance benchmarking of security tools
- Survey-based studies with large samples

### Key Quantitative Methods

**Surveys**
- Standardised questionnaires with Likert scales, multiple choice, or numerical responses
- Useful for studying user attitudes, organisational security practices
- Design matters: leading questions, ambiguous wording, response bias are common problems

**Experiments**
- Controlled comparison of two or more conditions
- Example: A/B test of two different security warning messages and which gets better compliance
- Internal validity: did your intervention actually cause the effect?
- External validity: do results generalise beyond the experiment?

**Statistical Analysis of Existing Datasets**
- CVE databases, breach notification datasets, malware samples
- Tools: Python (pandas, scipy, matplotlib), R, SPSS
- Descriptive statistics (mean, median, standard deviation)
- Inferential statistics (t-tests, chi-squared, regression) to test hypotheses

**Machine Learning as Research Method**
- Training a model on a security dataset (malware detection, anomaly detection)
- Must explain methodology, training/test split, performance metrics (precision, recall, F1)
- Reproducibility is important: share datasets and code where possible

### Key Statistical Concepts for Cyber Research
| Concept | Meaning |
|---------|--------|
| **Null hypothesis (H₀)** | The default assumption (e.g. "the new control has no effect") |
| **p-value** | Probability of observing results at least as extreme as yours if H₀ is true; p < 0.05 is conventional threshold |
| **Confidence interval** | Range within which the true value likely falls, with stated probability (e.g. 95% CI) |
| **Type I error** | False positive — rejecting H₀ when it's actually true |
| **Type II error** | False negative — failing to reject H₀ when it's actually false |

---

## 6. Mixed Methods Research

**Mixed methods** combines qualitative and quantitative approaches to gain a fuller understanding of a research problem.

### Rationale for Mixed Methods in Cyber Security
Many security problems are sociotechnical — they involve both measurable technical components and human/organisational factors that require qualitative exploration.

**Example:** Studying why employees fall for phishing:
- **Quantitative:** Analyse click rates from simulated phishing campaigns
- **Qualitative:** Interview employees who clicked to understand their reasoning

### Mixed Methods Designs
- **Sequential Explanatory:** Quantitative first → qualitative to explain findings
- **Sequential Exploratory:** Qualitative first → quantitative to generalise findings
- **Concurrent Triangulation:** Both at the same time; compare/triangulate findings

---

## 7. Research Ethics

Research ethics is critically important, particularly in cyber security where research can involve sensitive data, vulnerable participants, or potentially harmful techniques.

### Core Ethical Principles (Belmont Report)
- **Respect for persons** — informed consent; protect those with reduced autonomy
- **Beneficence** — maximise benefit, minimise harm
- **Justice** — fair selection of participants; don't exploit vulnerable populations

### Ethical Considerations in Cyber Security Research
| Issue | Consideration |
|-------|--------------|
| **Human participants** | Informed consent; right to withdraw; anonymisation; data protection (GDPR) |
| **Sensitive data** | Breach reports, vulnerability data, malware — secure storage and handling |
| **Offensive research** | Building attack tools or proof-of-concept exploits must be done responsibly |
| **Scanning/testing** | Never conduct active network scanning or penetration testing without explicit authorisation |
| **Dataset bias** | Many security datasets over-represent certain attack types or geographies |

### Institutional Approval
Research involving human participants requires ethical approval from your institution's Research Ethics Committee (REC) before data collection begins. At RHUL, this is mandatory for surveys and interviews.

---

## 8. Writing the Dissertation

The MSc dissertation at RHUL is 10,000–20,000 words, submitted in September. It can be:
- **Academic research:** A novel contribution to knowledge in an information security area
- **Practical/applied:** Document your ability to deal with a practical security problem (e.g. a security assessment with analysis and recommendations)

### Dissertation Structure

| Chapter | Purpose | Approximate Length |
|---------|---------|-------------------|
| Abstract | Summary of entire project | 300–500 words |
| Introduction | Context, motivation, research questions, overview | 1,000–2,000 words |
| Literature Review | Survey and critique of existing work | 3,000–5,000 words |
| Methodology | How you conducted the research | 1,500–2,500 words |
| Results/Findings | What you found | 2,000–4,000 words |
| Discussion | What it means; linking back to literature | 2,000–3,000 words |
| Conclusion | Summary, contributions, limitations, future work | 500–1,000 words |
| References | All cited sources in consistent format | — |
| Appendices | Raw data, interview transcripts, code | — |

### Academic Writing Style
- **Third person and passive voice** in formal writing: "The experiment was conducted..." not "I conducted the experiment..."
- **Hedged language:** "The findings suggest..." rather than "This proves..."
- **Precise language:** Define technical terms; use consistently
- **Evidence-based claims:** Every assertion should be supported by a citation or your own data
- **Signposting:** Tell the reader where you're going and where you've been: "This chapter argues... Section 3.2 then examines..."

### Referencing
Use a consistent citation style — RHUL typically requires Harvard or IEEE:
- **Harvard:** Author (Year). Title. Publisher. (in-text: Author, Year)
- **IEEE:** [1] Author, "Title," *Journal*, vol., pp., year. (in-text: [1])

Use reference management software: **Zotero** (free), **Mendeley**, or **EndNote**.

---

## 9. Project Management for the Dissertation

The dissertation runs over several months. Managing time effectively is critical.

### Typical Dissertation Timeline (for September submission)

| Month | Milestone |
|-------|---------|
| June | Agree topic and supervisor; initial literature search |
| July | Complete literature review; finalise research question and methodology; get ethics approval if needed |
| August | Data collection and analysis |
| Late August | Write up findings and discussion |
| Early September | Complete introduction, conclusion, abstract, proofread |
| September | Submit |

### Tips for Success
- **Meet your supervisor regularly** — at least fortnightly; come prepared with progress and questions
- **Write as you go** — don't leave writing to the end; draft sections as you complete them
- **Keep notes on all sources** from the start — retroactively building a reference list is painful
- **Back up your work** — use OneDrive/Google Drive + a local backup; losing your dissertation is devastating
- **Manage scope** — it is better to do a focused, well-executed study than a broad, shallow one

---

## 10. Common Pitfalls and How to Avoid Them

| Pitfall | How to Avoid It |
|---------|----------------|
| **Research question too broad** | "How can AI improve cybersecurity?" → narrow to specific application/context |
| **Description without analysis** | Summarising what others said without critically evaluating or comparing |
| **Insufficient primary sources** | Over-relying on textbooks; use peer-reviewed journal/conference papers |
| **Plagiarism** | Always cite; use Turnitin draft before submission |
| **Methodology mismatch** | Ensure your methods can actually answer your research question |
| **Ethics approval too late** | Apply early; it can take weeks and no data collection before approval |
| **Ignoring limitations** | Every study has limitations; acknowledging them demonstrates academic maturity |
| **Weak conclusion** | Don't just summarise; discuss contributions, practical implications, future work |

---

*Key reading: Oates, B.J. (2006) Researching Information Systems and Computing. SAGE. | Creswell, J.W. (2014) Research Design: Qualitative, Quantitative, and Mixed Methods Approaches. SAGE.*
