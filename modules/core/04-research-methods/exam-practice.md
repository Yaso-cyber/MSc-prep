# Exam Practice: Research Methods in Cyber Security

---

## Section A — Short Answer Questions

**Q1.** What is the purpose of a literature review, and how does it differ from a simple summary of sources?

> **Model Answer:** A literature review surveys and critically analyses existing academic and professional work relevant to a research question. Unlike a simple summary (which merely describes what each source says), a literature review critically evaluates sources, identifies contradictions and agreements between them, situates the current research within the existing body of knowledge, and — most importantly — identifies gaps that the research aims to address. It is organised thematically rather than by listing papers one by one, and it builds toward justifying the research question.

---

**Q2.** Explain the difference between qualitative and quantitative research, and give an example of where each would be appropriate in a cyber security context.

> **Model Answer:** Quantitative research collects numerical data and uses statistical analysis to test hypotheses or measure effects (e.g. measuring the accuracy of a machine learning malware classifier across 10,000 samples). Qualitative research focuses on understanding meanings, experiences, and contexts through non-numerical data such as interviews, observations, or documents (e.g. interviewing security managers to understand why organisations fail to patch systems despite knowing the risk). The choice depends on the research question: quantitative for measurable phenomena; qualitative for understanding human behaviour and context.

---

**Q3.** Why is research ethics particularly important in cyber security research, and what process must researchers follow before collecting data from human participants?

> **Model Answer:** Cyber security research often involves sensitive data (breach reports, vulnerability details, personal data), vulnerable populations (e.g. victims of cybercrime), or potentially harmful methods (offensive security techniques). Ethical safeguards prevent harm to participants and society. Before collecting data from human participants, researchers must obtain approval from their institution's Research Ethics Committee (REC), ensuring: informed consent is obtained from participants; participants can withdraw without penalty; data is anonymised and securely stored; the research benefits outweigh any risks; GDPR compliance is addressed.

---

## Section B — Essay Questions

**Q4.** Compare and contrast qualitative and quantitative approaches to studying human behaviour in information security. Under what circumstances might a mixed methods design be most appropriate?

> **Guidance:** Quantitative: surveys with Likert scales, statistical analysis (e.g. measuring phishing click rates across demographics), objective but may miss "why." Qualitative: interviews, observation (e.g. understanding why employees share passwords), rich insight but small samples, not generalisable. Mixed methods appropriate when: (1) a quantitative finding needs explaining (sequential explanatory); (2) an exploratory qualitative finding needs testing at scale (sequential exploratory); (3) human behaviour in security is inherently both measurable and meaning-laden. Cite the limitation of each approach and how mixing compensates.

---

**Q5.** Critically evaluate the challenges of conducting rigorous research in cyber security compared to other scientific disciplines.

> **Guidance:** Key challenges: (1) Data scarcity — organisations are reluctant to share breach data; many datasets are biased or unrepresentative; (2) Rapidly changing threat landscape — findings can become outdated quickly; (3) Ethical constraints — cannot test attacks on live systems without authorisation; (4) Dual-use nature — research on attack techniques can be misused; (5) Reproducibility — hard to share malware samples or proprietary datasets; (6) Ground truth — hard to know what "real" attacks look like since most go unreported. Contrast with physics/chemistry where experiments can be repeated under controlled conditions. Discuss how the community addresses these (responsible disclosure norms, anonymised dataset sharing, use of honeypots and testbeds).

---

**Q6.** You are planning a dissertation investigating whether employee security awareness training reduces the likelihood of successful phishing attacks in an organisation. Outline your research design, including research question, methodology, data collection methods, and key ethical considerations.

> **Guidance:** Research question: "Does a structured security awareness training programme statistically reduce phishing simulation click rates in a corporate environment?" Methodology: Quantitative experiment with pre/post measurements. Method: Baseline phishing simulation → deliver training → follow-up phishing simulation → compare click rates (t-test or chi-squared). Alternatively: quasi-experimental with control group. Ethical considerations: Employees may not know they are being tested (deceptive design — requires ethics approval); anonymise individual results; ensure management cannot use results punitively; GDPR compliance for data storage; informed consent at aggregate level. Limitations: Hawthorne effect; results may not generalise beyond the specific organisation.
