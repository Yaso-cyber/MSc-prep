# Exam Practice: Cyber Crime

---

## Section A — Short Answer Questions

**Q1.** Explain the three tiers of the Computer Misuse Act 1990. Why was Section 3A added in 2006?

> **Model Answer:** Section 1 (basic unauthorised access — 12 months max) targets any access to a computer system without permission. Section 2 adds intent to commit a further offence to Section 1 access (e.g. accessing bank systems with intent to commit fraud — 5 years max). Section 3 addresses unauthorised modification of data or programs, including installing malware or encrypting files (ransomware) without consent — 10 years max. Section 3A was added by the Police and Justice Act 2006 to criminalise the creation, distribution, and possession of tools designed for computer misuse (hacking tools, phishing kits, exploit code). This closed a gap where developers of criminal tools evaded prosecution because they hadn't committed the underlying access offence themselves.

---

**Q2.** What is "double extortion" ransomware and how does it change the calculus for victim organisations?

> **Model Answer:** Double extortion is a ransomware tactic where attackers both encrypt the victim's data AND exfiltrate it before encryption, then threaten to publish the stolen data on leak sites if the ransom is not paid. This fundamentally changes the victim's decision because: (1) restoring from backups no longer removes the threat — the attacker can still publish data; (2) regulated organisations face the threat of GDPR enforcement action if personal data is published; (3) customers, partners, and regulators may be notified regardless, increasing reputational damage. It creates leverage over organisations that might otherwise refuse to pay by restoring from backups.

---

**Q3.** Describe the jurisdictional challenges in investigating and prosecuting cyber crime, and explain what the Budapest Convention does to address them.

> **Model Answer:** Cyber crime is inherently transnational — attacks originate in one country, pass through servers in several others, and target victims in yet another. Problems include: different legal definitions of cybercrime across jurisdictions; lack of mutual obligation to assist foreign investigations; speed of cyber attacks vs slowness of Mutual Legal Assistance Treaty (MLAT) processes; safe havens in non-cooperating states (Russia, China are not signatories to the Budapest Convention). The Budapest Convention harmonises national computer crime legislation, establishes mutual assistance obligations between signatories, enables expedited preservation requests (so evidence isn't deleted while MLAT processes run), and creates a 24/7 contact point network for urgent cross-border requests. Limitations: only 66 signatories; major state sponsors of cybercrime are absent.

---

## Section B — Essay Questions

**Q4.** Critically evaluate the adequacy of the Computer Misuse Act 1990 in addressing the cyber crime landscape of the 2020s.

> **Guidance:** Acknowledge the CMA's pioneering role but identify limitations: (1) Originally written for a pre-internet world — has been amended three times but critics argue it still lags behind; (2) Jurisdictional issues — CMA applies where accused or computer is in UK, but sophisticated attackers operate from non-extradition jurisdictions; (3) Section 3ZA (serious damage) in practice rarely used — proving the standard of "serious damage" and attribution is difficult; (4) "Authorisation" concept struggles with complex cloud environments and APIs; (5) The CMA does not address state-sponsored cyber attacks directly — prosecution is practically impossible; (6) Contrast with US CFAA (Computer Fraud and Abuse Act), also criticised but differently; (7) Reform proposals: Law Commission recommended updates in 2023. Evaluate whether technical law reform can keep pace with criminal innovation.

---

**Q5.** The WannaCry ransomware attack on the NHS in 2017 exposed serious weaknesses in the UK's approach to cybersecurity in critical national infrastructure. Discuss the technical, organisational, and policy lessons learned.

> **Guidance:** Technical: EternalBlue exploited MS17-010, patched 2 months before attack — patch management failure; NHS's aged Windows XP/7 estate; lack of network segmentation; Technical lessons: patching culture, segmentation, offline backups, EDR deployment. Organisational: Insufficient security leadership at trust level; underfunded IT; lack of Business Continuity Planning; Careless clicking patterns. Policy: The NCSC was only recently established (2016) and hadn't yet reached all NHS trusts; subsequent NHS Cyber Plan; DSPT (Data Security and Protection Toolkit) mandatory for NHS; government investment in NHS cybersecurity. Attribution to North Korea's Lazarus Group — but what are the international law implications? Can UK respond in kind? What deterrence exists? Discuss NIS Regulations (2018) as a post-WannaCry policy response.

---

**Q6.** "The growth of AI-enabled cyber crime poses fundamentally new challenges that existing legal frameworks are ill-equipped to address." Do you agree?

> **Guidance:** AI-enabled threats: deepfake fraud (CFO impersonation audio — £20M fraud in 2024); AI-generated phishing at scale; AI-assisted malware development; voice cloning for vishing; AI-generated CSAM. Legal gaps: existing fraud law covers the act (fraud by false representation) regardless of how convincing the deception — AI doesn't create a new offence type. However: attribution becomes harder (who is criminally liable for AI-generated content?); scale of harm is fundamentally different (what used to require human effort can now be automated); detection is harder; the AI Act (EU) and UK AI Safety Institute provide some framework but not criminal law per se. Argue both sides: laws are technology-neutral (crime is the crime regardless of tool) vs. AI creates qualitatively new challenges requiring new legislation (liability for AI developers, new defences/duties of care).
