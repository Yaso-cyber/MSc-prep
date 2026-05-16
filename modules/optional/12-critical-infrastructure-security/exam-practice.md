# Exam Practice: Cybersecurity to Critical Infrastructure Security

---

## Section A — Short Answer Questions

**Q1.** Explain how attack trees can be used to analyse the security of a critical infrastructure system. What information can be added to attack tree nodes to make the analysis more useful?

> **Model Answer:** An attack tree represents all known paths by which an attacker could achieve a goal (the root node) by decomposing it into sub-goals (internal nodes) and elementary attacks (leaf nodes). AND nodes require all children to succeed; OR nodes require any one. To analyse infrastructure security, the analyst models all possible attack paths to a critical outcome (e.g. "disrupt power supply to city") then evaluates which paths are most likely, feasible, and costly to defend. Nodes can be annotated with: attacker cost (money, time, skill required); probability of success; detectability (how likely the attack is to be noticed); countermeasure cost (how much it costs the defender to block this path). This enables defenders to prioritise high-probability, low-cost attack paths and allocate defensive resources where they have the greatest impact.

---

**Q2.** Describe the key differences between IT and OT security requirements. Why does a "patch everything immediately" approach fail in OT environments?

> **Model Answer:** IT prioritises confidentiality and integrity; OT prioritises availability and real-time operation (millisecond responses). IT systems tolerate brief downtime for patching; OT systems may require 24/7 continuous operation (a power station cannot reboot its turbine controller). IT systems have short lifecycles (3–5 years); OT systems run for 15–30+ years, often on end-of-life hardware and software that vendors no longer support. "Patch everything immediately" fails in OT because: (1) patches may not exist for legacy systems; (2) patching OT requires testing in a staging environment (a patch might break the control logic); (3) downtime windows are rare and require operational planning; (4) unexpected reboots can leave physical processes in dangerous states. Alternative approaches: network segmentation to reduce exposure; compensating controls (IDS/firewall rules tuned to known-good traffic patterns); managed decline (plan to replace EOL systems).

---

**Q3.** Explain how the Stuxnet malware successfully attacked an air-gapped industrial control system. What made it technically unprecedented?

> **Model Answer:** Stuxnet crossed the air gap via infected USB drives — operators or contractors inserted these into computers that were physically isolated from the internet. Stuxnet then exploited four previously unknown Windows zero-day vulnerabilities to propagate and escalate privileges. It specifically targeted Siemens Step 7 engineering software and Siemens S7-315/417 PLCs. Rather than destroying files, it modified PLC ladder logic to spin IR-1 centrifuges at damaging speeds and simultaneously installed a rootkit on the Siemens software to show operators false "normal" readings — deceiving operators while causing physical destruction. Technically unprecedented: (1) use of four simultaneous zero-days; (2) specifically targeted a physical process (centrifuge rotation); (3) used sensor spoofing to hide the attack; (4) demonstrated that cyber attacks can cause permanent physical destruction of industrial equipment.

---

## Section B — Essay Questions

**Q4.** "Scale-free network topology makes the internet simultaneously resilient to random failures and catastrophically vulnerable to targeted attacks." Critically evaluate this statement with reference to both the theoretical framework and its implications for protecting critical national infrastructure.

> **Guidance:** Explain scale-free networks (power law degree distribution, Barabási–Albert model), the theoretical robustness to random failures (most nodes have low degree), and the critical vulnerability to hub attack (percolation threshold drops dramatically under targeted attack). Apply to the internet (IXPs as hubs) and power grids (major transmission substations). Discuss the empirical evidence: major internet exchange points (DE-CIX, LINX, AMS-IX) handle huge fractions of European traffic — their disruption would be catastrophic. Power grid cascading failures (2003 Northeast blackout). Critically evaluate: (1) Are real-world CNI networks truly scale-free? Evidence suggests approximate power law but not perfect; (2) defenders can protect high-degree nodes specifically because they are known; (3) adversaries targeting hub nodes is detectable (requires sustained effort/intelligence gathering); (4) redundancy and diversity in high-centrality nodes mitigate but don't eliminate risk. Conclude: the theoretical framework is powerful but real networks are more complex; it provides a useful prioritisation framework for defenders.

---

**Q5.** Analyse the 2015 and 2016 Ukraine power grid attacks. What do they reveal about the evolving sophistication of state-sponsored attacks on critical infrastructure, and what defensive lessons should operators of electrical infrastructure draw?

> **Guidance:** 2015: BlackEnergy malware, spear phishing, IT network compromise, lateral movement to OT, credential theft, manual manipulation of SCADA, firmware wiping to prevent recovery. 2016 Industroyer: sophisticated modular malware specifically built to speak IEC 61850, IEC 101/104, and DNP3 autonomously — no human operator needed. Shows evolution: 2015 used humans with access; 2016 malware acted independently and targeted protocol-specific weaknesses. Defensive lessons: (1) IT/OT network segmentation with DMZ — prevent lateral movement from IT to OT; (2) Multi-factor authentication for remote access and SCADA login; (3) OT-specific network monitoring to detect anomalous protocol traffic; (4) Firmware integrity monitoring; (5) Out-of-band communication channels for operator coordination during attack (attackers disabled telephone lines in 2015); (6) Manual override capability — operators must be able to run substations manually if SCADA is compromised; (7) Red teaming of OT systems; (8) Incident response planning specific to grid restoration scenarios.

---

**Q6.** To what extent does the interdependency between critical infrastructure sectors create risks that cannot be fully managed by individual sector operators acting alone? What national-level governance mechanisms exist to address this?

> **Guidance:** Interdependency example: power grid depends on communications (SCADA links); communications network depends on power; water treatment depends on power; healthcare depends on power, communications, water, and transport. A cascading failure: power outage → SCADA loses comms → automated protective relays operate incorrectly → wider grid failure (2003 blackout). Individual operators cannot: (1) see the full interdependency picture; (2) coordinate real-time with operators in other sectors; (3) invest proportionately given they only bear part of the cross-sector risk. UK national mechanisms: CPNI cross-sector advice and coordination; NCSC threat intelligence sharing; NIS Regulations with sector Competent Authorities; Cabinet Office Briefing Rooms (COBR) for major incidents; Exercise Cyber Wave and other cross-sector exercises; information-sharing groups (CiSP — Cyber Security Information Sharing Partnership). Critically evaluate: voluntary information sharing is limited; governance is fragmented across multiple regulators; there's no single cross-sector CNI security authority with enforcement powers — NCSC advises but cannot compel. Consider whether the NIS2-inspired UK reforms might address this.
