# Flashcards: Cybersecurity to Critical Infrastructure Security

---

**Q1: What does CNI stand for and name three UK CNI sectors?**
A: Critical National Infrastructure. Any three of: Energy, Transport, Water, Communications, Health, Finance, Food, Government, Emergency Services, Space, Civil Nuclear, Defence, Chemicals.

---

**Q2: What is the IT/OT convergence problem for CNI security?**
A: IT systems (general-purpose computers, internet-facing) are increasingly connected to OT systems (industrial control systems designed for reliability, not security). This expands the attack surface — attackers can reach OT through IT networks — but OT systems often can't tolerate the patching, reboots, and security tools normal in IT.

---

**Q3: What is an attack tree?**
A: A hierarchical model of how an attacker might achieve a goal. The root is the attacker's objective; internal AND/OR nodes represent sub-goals; leaf nodes represent elementary attacks. AND nodes require all children; OR nodes require any one child. Used for systematic threat analysis and defence prioritisation.

---

**Q4: What makes scale-free networks both robust and fragile?**
A: Robust: Most nodes have low degree, so random removal rarely hits the highly connected hubs — the network stays connected. Fragile: A small number of hub nodes have very high connectivity — targeted removal of these hubs quickly fragments the network. The internet and power grids exhibit this property.

---

**Q5: What is a False Data Injection (FDI) attack?**
A: An attacker manipulates sensor readings sent to a control system so it makes incorrect decisions. For example, injecting false pressure readings in a pipeline could cause the control system to over-pressurize it while apparently operating normally.

---

**Q6: What is Stuxnet and why is it historically significant?**
A: Stuxnet (2010) was a joint US-Israeli cyberweapon targeting Iran's Natanz uranium enrichment facility. It infected Siemens PLCs and spun centrifuges at damaging speeds while reporting normal operation to operators. Significant as the first publicly confirmed cyberweapon causing physical destruction, demonstrating ICS attacks are real and viable.

---

**Q7: What protocol vulnerabilities did the 2016 Ukraine power grid attack exploit?**
A: The Industroyer/Crashoverride malware included modules that could directly issue commands using IEC 61850, IEC 101/104, and DNP3 protocols — all of which lacked strong authentication in deployed configurations, allowing the malware to send forged trip commands to circuit breakers autonomously.

---

**Q8: What is the Purdue Model and why is it used in ICS security?**
A: A hierarchical model (Level 0 = physical process up to Level 5 = internet) that separates ICS components into layers with strict data flow controls between them. It provides a framework for network segmentation — limiting an attacker who compromises the business network from reaching PLCs at Level 1.

---

**Q9: Why are Modbus and early DNP3 considered insecure protocols?**
A: Neither original protocol includes authentication or encryption. Any device on the network can send valid Modbus function codes or DNP3 commands to PLCs and RTUs — including commands to open valves, trip breakers, or change setpoints. They were designed for closed serial networks, not internet-connected environments.

---

**Q10: What happened in the Colonial Pipeline attack and why was it significant?**
A: DarkSide ransomware group used leaked VPN credentials (no MFA) to access Colonial Pipeline's IT network and deploy ransomware. Colonial proactively shut down OT operations. The 6-day shutdown caused fuel shortages on the US East Coast. Significant because the OT wasn't directly attacked — an IT attack triggered operational shutdown through management's precautionary decision.

---

**Q11: What is NotPetya and how did it cause global damage?**
A: NotPetya (2017) was Russian GRU malware disguised as ransomware, initially delivered via a trojanised Ukrainian accounting software update. It spread via EternalBlue and credential harvesting to cause ~$10 billion in global damage, hitting Maersk, FedEx, Merck, and others. Notable because it escaped its intended Ukrainian target zone.

---

**Q12: What does the UK NIS Regulations 2018 require of Operators of Essential Services?**
A: Implement appropriate and proportionate security measures for their network and information systems; take measures to prevent and minimise the impact of incidents; report significant incidents to the relevant sector regulator (Competent Authority).

---

**Q13: What is a Byzantine fault?**
A: A failure mode where a component sends incorrect, inconsistent, or contradictory data to different parts of the system — rather than simply stopping. Byzantine faults can be caused by hardware error, software bugs, or deliberate attack. BFT (Byzantine Fault Tolerance) requires 3f+1 nodes to tolerate f Byzantine faulty nodes.

---

**Q14: What is betweenness centrality and why does it matter for CNI security?**
A: A graph metric measuring how frequently a node lies on the shortest path between other nodes. Nodes with high betweenness centrality are critical "bridges" in the network — their removal disproportionately fragments connectivity. In CNI, such nodes (key substations, internet exchange points) should be prioritised for protection.

---

**Q15: What is the role of CPNI and NCSC in UK CNI protection?**
A: CPNI (Centre for the Protection of National Infrastructure) provides security advice, guidance, and consultancy to CNI sectors on both physical and cyber threats. NCSC (National Cyber Security Centre, part of GCHQ) provides cyber threat intelligence, incident response, Active Cyber Defence services, and guidance specifically for cyber security of CNI.
