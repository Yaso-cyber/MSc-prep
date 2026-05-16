# Optional Module 13: Human Aspects of Information Security and Privacy 🧠

> **About this module:** Security fails when it ignores the humans who use, manage, and are affected by security systems. This module examines the cultural, societal, political, psychological, and ethical dimensions of information security and privacy. You will explore why people behave the way they do around security, how to design better security for real humans, and the broader social implications of surveillance and data collection.

---

## Table of Contents
1. [Why Human Factors Matter in Security](#1-why-human-factors-matter-in-security)
2. [Psychology of Security Decisions](#2-psychology-of-security-decisions)
3. [Usable Security](#3-usable-security)
4. [Social Engineering — The Human Attack Vector](#4-social-engineering--the-human-attack-vector)
5. [Security Awareness and Behaviour Change](#5-security-awareness-and-behaviour-change)
6. [Privacy — Concepts and Values](#6-privacy--concepts-and-values)
7. [Privacy by Design](#7-privacy-by-design)
8. [Surveillance, Power, and Society](#8-surveillance-power-and-society)
9. [Ethical Frameworks Applied to Security and Privacy](#9-ethical-frameworks-applied-to-security-and-society)
10. [Research Methods for Human-Centred Security](#10-research-methods-for-human-centred-security)

---

## 1. Why Human Factors Matter in Security

**"The user is not the enemy"** — Adams & Sasse (1999), one of the most cited papers in usable security.

### The Human as the Weakest Link (and Why That's Wrong)
The phrase "humans are the weakest link" is pervasive in security culture, but it misdiagnoses the problem. When users behave insecurely, it is often because:
- Security systems are designed without users in mind
- Security demands conflict with people's actual work goals
- Security mechanisms are unintuitive, time-consuming, or obscure
- The cost of security compliance falls on users; the benefit accrues elsewhere

### Statistics on Human-Related Security Failures
- ~95% of security breaches involve some element of human error (IBM Security 2022)
- 90% of successful cyberattacks begin with a phishing email (CISA 2023)
- Insider threats account for approximately 25% of data breaches
- Social engineering is consistently rated among the most effective attack methods

### Categories of Human-Related Failures
| Category | Example |
|----------|---------|
| **Unintentional mistakes** | Misaddressed email, misconfiguring a server |
| **Social engineering victims** | Clicking a phishing link, responding to a vishing call |
| **Policy non-compliance** | Sharing passwords, using personal devices for work data |
| **Workarounds** | Writing passwords on sticky notes because password policy is too complex |
| **Insider abuse** | Deliberate data theft or sabotage by employees |

---

## 2. Psychology of Security Decisions

### Dual Process Theory (Kahneman)
Psychologists distinguish two modes of thinking:
- **System 1 (fast):** Automatic, intuitive, emotional, low effort — used for routine decisions
- **System 2 (slow):** Deliberate, analytical, effortful — used for complex reasoning

Security decisions are often made under System 1 conditions (time pressure, overload, habitual behaviour). Security design must account for this — making the secure choice the easy, automatic one.

### Cognitive Biases in Security

| Bias | Description | Security Implication |
|------|------------|---------------------|
| **Optimism bias** | "It won't happen to me" | Underestimating personal risk; ignoring warnings |
| **Availability heuristic** | Judge probability by how easily examples come to mind | Recent breach in the news → overestimate that threat; unfamiliar threats ignored |
| **Anchoring** | Over-relying on first piece of information | Legacy security practices persist even when obsolete |
| **Habituation** | Repeated stimuli are progressively ignored | Security warnings lose effectiveness over time |
| **Authority bias** | Trust requests from perceived authority figures | Vishing success ("I'm calling from your bank's fraud team") |
| **Scarcity/urgency** | Sense of urgency overrides careful thinking | "Act now or your account will be suspended" phishing |

### Risk Perception
People's subjective risk assessment systematically deviates from objective probability:
- **Dread risk:** High fear of low-probability, high-harm events (terrorism) vs. underestimating high-probability, low-impact events (car accidents)
- **Unfamiliar risks** are perceived as larger than familiar risks
- **Voluntary vs. involuntary risk:** People accept much higher risks when they feel in control

**Security implication:** Users may fear spectacular but unlikely attacks while ignoring mundane but likely ones (password reuse, unpatched software).

### Threat Appraisal and Coping Appraisal (PMT — Protection Motivation Theory)
People's protective behaviours depend on:
- **Threat appraisal:** How severe is the threat? How likely is it to happen to me?
- **Coping appraisal:** Can I do something about it? Will doing it actually work? Can I do it (self-efficacy)?

For security behaviour change: both threat communication AND actionable, achievable guidance are necessary. Fear alone (without efficacy information) often leads to avoidance behaviour, not protective action.

---

## 3. Usable Security

**Usable security** is the discipline of designing security mechanisms that are both effective and usable by their intended population.

### Foundational Principles

**Security must not be traded off against usability in design** — if a mechanism is too hard to use, users will circumvent or abandon it.

**Principle of Least Astonishment:** Security mechanisms should behave as users expect — surprises cause errors.

### Password Usability
Classic example of usability failure:
- Complex rules (uppercase, number, symbol, min 12 chars, no dictionary words) → users write passwords down, reuse slight variations, store in spreadsheets
- **NIST SP 800-63b (2017)** reversed standard guidance:
  - Length over complexity (passphrases are more memorable and more secure)
  - No mandatory periodic expiry unless compromised
  - No complexity rules; instead, block known compromised passwords
  - Allow paste into password fields (enables password managers)

**Password Managers:** Dramatically improve security AND usability — users only need to remember one strong master password; manager generates and stores unique strong passwords for each site.

### Security Warning Design
Users routinely ignore or dismiss security warnings. Research shows:
- Warnings that appear too frequently lose effect (habituation)
- Generic warnings ("Are you sure?") are ineffective
- Specific, contextual warnings with clear consequences are more effective
- Warnings that interrupt the task at a natural breakpoint are more read
- SSL/TLS warning studies: in early research, large majorities clicked through even dire certificate warnings if proceeding was easy

### Authentication Usability
| Method | Usability | Security |
|--------|-----------|---------|
| Password | Good usability when simple; poor when complex | Depends entirely on user behaviour |
| SMS OTP | Moderate | Vulnerable to SIM swap; better than nothing |
| Authenticator app TOTP | Moderate (requires app) | Good |
| FIDO2/Passkeys | Excellent (biometric or PIN) | Excellent — phishing resistant |
| Hardware security key | Moderate (requires device) | Excellent |

### Nudge Theory in Security
Nudges subtly change the environment or default choices to guide users toward secure behaviour without mandating it:
- **Opt-out defaults:** Make MFA opt-out rather than opt-in; most users keep defaults
- **Social norms:** "95% of your colleagues use a password manager" — social proof
- **Commitment devices:** "Click here to confirm you've read the security policy"
- **Choice architecture:** Present secure options first or most prominently

---

## 4. Social Engineering — The Human Attack Vector

### Definition
**Social engineering** is the manipulation of people — rather than systems — to disclose information, take an action, or provide access. It exploits psychological principles rather than technical vulnerabilities.

### Cialdini's Principles of Influence (Applied to Social Engineering)
| Principle | Description | Attacker Application |
|-----------|------------|---------------------|
| **Reciprocity** | People return favours | "I helped with your IT issue last month — can you let me in quickly?" |
| **Commitment** | People act consistently with prior statements | Get small initial compliance → escalate request |
| **Social proof** | People follow the crowd | "All your colleagues have already clicked the update link" |
| **Authority** | People comply with authority figures | Impersonate CEO, IT department, bank, HMRC |
| **Liking** | People comply with those they like | Build rapport; impersonate known colleague |
| **Scarcity/urgency** | Fear of missing out; urgency overrides scrutiny | "Your account will be suspended in 24 hours if you don't verify now" |

### Types of Social Engineering Attacks
- **Phishing:** Mass email impersonating legitimate organisations
- **Spear phishing:** Targeted phishing using personal information about the victim
- **Whaling:** Targeting senior executives (CEO fraud)
- **Vishing:** Voice phishing — phone calls impersonating banks, HMRC, IT support
- **Smishing:** SMS-based phishing
- **Pretexting:** Creating a fabricated scenario to extract information ("I'm from the IT audit team...")
- **Baiting:** Leaving USB drives or other media for victims to find and plug in
- **Tailgating/Piggybacking:** Following an authorised person through a secure door

### Defending Against Social Engineering
- **Security awareness training** — but effectiveness is limited without reinforcement
- **Verification procedures** — always verify identity through independent channels
- **Callback procedures** — for sensitive requests (fund transfers, password resets), call back on a known-good number
- **Healthy scepticism culture** — make it "safe" to question unusual requests; reward reporting
- **Process controls** — four-eyes for wire transfers; no single-person authority for high-risk actions
- **Technical controls** — email authentication (SPF/DKIM/DMARC), caller ID verification

---

## 5. Security Awareness and Behaviour Change

### Does Security Awareness Training Work?
The evidence is mixed:
- Training increases security knowledge but often fails to produce lasting behaviour change
- Phishing simulation studies show click rates drop after training but recover over time without reinforcement
- "Compliance training" (tick-box) is largely ineffective
- Active, engaging, contextual training is more effective

### Behaviour Change Theories in Security

**Theory of Planned Behaviour (Ajzen)**
Behaviour is predicted by: intention → influenced by attitude (is this a good idea?), subjective norm (what do others do?), and perceived behavioural control (can I do this?).  
Security training should address all three, not just knowledge.

**COM-B Model**
Three factors needed for behaviour change:
- **Capability:** Physical and psychological ability to perform the behaviour
- **Opportunity:** Physical and social environment that enables or prompts the behaviour
- **Motivation:** Automatic (habits) and reflective (reasoning and planning) drives

### Effective Security Awareness Approaches
- **Simulated phishing:** Regular tests with immediate teachable moments for those who fail
- **Role-specific training:** IT team vs. finance vs. HR have different threat profiles
- **Micro-learning:** Short (5–10 min), frequent, varied — more effective than annual 2-hour courses
- **Gamification:** Competitive elements, points, leaderboards — increase engagement
- **Storytelling:** Case studies and realistic scenarios are more memorable than abstract rules
- **Just-in-time training:** Brief prompts at the moment of a risky action (e.g. before sending sensitive email)

### Measuring Security Culture
Beyond compliance metrics:
- Employee willingness to report incidents/suspicious activity
- Self-reported confidence in handling security situations
- Qualitative assessment of security discussion norms
- Incident report rates (higher = better reporting culture, not necessarily more incidents)

---

## 6. Privacy — Concepts and Values

### What is Privacy?
Privacy is a complex, contested concept with multiple dimensions:
- **Informational privacy:** Control over personal data and information
- **Physical privacy:** Freedom from surveillance and intrusion into physical spaces
- **Decisional privacy:** Autonomy to make personal choices without interference
- **Associational privacy:** Freedom to associate with others without surveillance

### Key Privacy Theories

**Privacy as Control (Westin, 1967)**
Privacy is the ability of individuals to control information about themselves — to decide when, how, and to what extent information is communicated to others.

**Privacy as Contextual Integrity (Nissenbaum, 2010)**
Information flows are appropriate when they match the norms of the context in which they were shared. Privacy violations occur when information is moved to contexts with incompatible norms.  
Example: Medical data shared with a doctor is appropriate; the same data shared with an employer violates contextual integrity.

**Privacy Paradox**
People express strong privacy preferences in surveys but reveal extensive personal information in practice (on social media, for discounts). Possible explanations: immediate benefits outweigh abstract future privacy risks; resignation (feeling data is collected regardless); cognitive bias.

### Privacy vs. Security Tension
A perennial policy debate:
- Governments argue some privacy must be sacrificed for national security (bulk surveillance, encryption backdoors)
- Privacy advocates argue this is a false trade-off (security systems can protect privacy; targeted surveillance is more effective than mass collection)
- UK's Investigatory Powers Act 2016 ("Snoopers' Charter") represents the surveillance side; challenged in courts on human rights grounds

---

## 7. Privacy by Design

**Privacy by Design (PbD)** — coined by Ann Cavoukian, former Ontario Privacy Commissioner — means privacy considerations are embedded into systems from the start rather than bolted on as an afterthought.

### The 7 Foundational Principles of Privacy by Design
1. **Proactive not reactive:** Prevent privacy violations before they occur; don't remediate after
2. **Privacy as the default setting:** Systems should automatically protect privacy; users shouldn't have to "opt in" to privacy
3. **Privacy embedded in design:** Integral to architecture, not an add-on
4. **Full functionality — positive-sum:** Privacy AND security; not a zero-sum trade-off
5. **End-to-end security:** Strong security throughout the full lifecycle
6. **Visibility and transparency:** Open to independent verification
7. **Respect for user privacy:** Keep it user-centric; strong privacy defaults, appropriate notice, user empowerment

### Privacy by Design in Practice
- **Data minimisation:** Collect only what you actually need
- **Anonymisation/pseudonymisation:** Use anonymised data where the full identity isn't needed
- **Aggregate analytics:** Analyse patterns without accessing individual records
- **Differential privacy:** Add calibrated noise to query results so individuals can't be identified from datasets
- **End-to-end encryption:** Even the service provider can't read content
- **Consent management:** Granular, meaningful consent; not forced bundled consent

### GDPR and Privacy by Design
Article 25 of GDPR mandates "data protection by design and by default" — making Privacy by Design a legal requirement for organisations processing EU/UK personal data.

---

## 8. Surveillance, Power, and Society

### The Panopticon and Digital Surveillance
Jeremy Bentham's **Panopticon** — a prison design where inmates cannot see whether they are being watched, causing them to behave as if always watched. Foucault's *Discipline and Punish* (1977) used it to analyse how surveillance creates self-regulation.

**Digital panopticon:** Pervasive surveillance by states and corporations (CCTV, web tracking, social media monitoring) may create similar self-censorship effects. Research shows people modify behaviour (Google search terms, speech) when they know they are monitored.

### State Surveillance
- **GCHQ/NSA Programmes (Snowden, 2013):** Revealed mass collection of communications metadata and content; PRISM programme; bulk interception of undersea cables
- **China's Social Credit System:** Government surveillance integrated with AI to score and reward/punish citizen behaviour
- **Pegasus spyware:** Commercial NSO Group spyware used by governments to target journalists, activists, and opposition politicians

### Corporate Surveillance (Surveillance Capitalism)
Shoshana Zuboff's "Surveillance Capitalism" (2019):
- Business model of companies like Google and Facebook based on extracting behavioural data from users to predict and influence behaviour for advertisers
- Users are the product, not the customer
- Implications for autonomy: subtle manipulation of information environment to influence behaviour without awareness

### Chilling Effects on Freedom
Documented effects of surveillance on behaviour:
- Reduced Wikipedia searches for sensitive topics after Snowden revelations
- Self-censorship in journalism and activism
- Disproportionate impact on minority communities (historical over-surveillance)

### Balancing Security and Civil Liberties
Key principles:
- **Proportionality:** Surveillance powers should be proportionate to the threat
- **Necessity:** Use the least intrusive method available
- **Oversight:** Independent judicial/parliamentary oversight of surveillance powers
- **Transparency:** Public accountability for how surveillance is used

---

## 9. Ethical Frameworks Applied to Security and Society

### Consequentialism (Utilitarianism)
Right action maximises overall good (welfare, happiness). Applied to security:
- Mass surveillance might be justified if it prevents enough harm
- But: how do you measure? Who defines "harm"? Historical injustices often had utilitarian justifications

### Deontological Ethics (Kant)
Right action follows moral duties and respects persons as ends, not means. Applied to security:
- Privacy is a right that cannot be overridden just because it would be useful
- Using people's data without consent treats them as means, not ends

### Virtue Ethics
Focus on character traits (honesty, prudence, justice). Applied to security:
- What would an honest, trustworthy security professional do?
- Professional codes of ethics are virtue-oriented

### Care Ethics
Focus on relationships and responsibilities to particular others. Applied to security:
- Responsibility to protect vulnerable users (elderly, children, low digital literacy)
- Victim-centred approach to cyber crime

### Tensions in Security Ethics
| Scenario | Ethical Tension |
|----------|----------------|
| Encryption backdoors | Privacy right vs. law enforcement need |
| Vulnerability disclosure | Public safety vs. vendor time to patch |
| Bug bounties | Commercialisation of security research vs. community good |
| AI surveillance | Security benefits vs. civil liberties, discrimination risk |
| Security research using live malware | Knowledge generation vs. risk of misuse |

---

## 10. Research Methods for Human-Centred Security

### Studying Human Behaviour in Security
Traditional security research focuses on technical systems. Human-centred security research focuses on how people interact with, circumvent, or are manipulated through security systems.

### Common Methods

**Lab Studies**
- Participants complete security tasks in a controlled environment
- Researcher observes, times, or records responses
- High control; limited ecological validity (artificial setting)
- Example: Which of these email designs are identified as phishing?

**Diary Studies**
- Participants record security-relevant events in their daily lives
- High ecological validity; relies on self-report accuracy
- Example: Log every time you deviated from your company's security policy and why

**Field Studies / Shadowing**
- Observe participants in their real work environment
- Understand actual security practices vs. stated ones
- Resource-intensive; raises consent/privacy issues for observation subjects

**Phishing Simulations**
- Send simulated phishing emails to employees without their prior knowledge
- Measure click rates and susceptibility by role, seniority, time of day, etc.
- Ethical debate: deception without consent; potential stress for employees who fail

**Surveys and Questionnaires**
- Large-scale data on attitudes, beliefs, and self-reported behaviour
- Susceptible to social desirability bias (people report what sounds good, not what they do)
- Must be validated; use existing validated scales where available

**Qualitative Interviews**
- Rich insight into reasoning, mental models, and context
- Not generalisable; resource-intensive
- Valuable for theory building

### Key Ethical Considerations
- Informed consent before participation
- Right to withdraw at any time without penalty
- Anonymisation of data
- IRB/REC approval before data collection
- Deception (e.g. phishing simulations) requires careful justification and debriefing

---

*Key reading: Adams, A. & Sasse, M.A. (1999) "Users Are Not the Enemy." CACM 42(12). Nissenbaum, H. (2010) Privacy in Context. Stanford UP. Cialdini, R. (2007) Influence: The Psychology of Persuasion. Zuboff, S. (2019) The Age of Surveillance Capitalism. Cavoukian, A. (2009) Privacy by Design — The 7 Foundational Principles.*
