# Optional Module 12: Cybersecurity to Critical Infrastructure Security 🏭

> **About this module:** This module examines cyber security for Critical National Infrastructure (CNI) — the systems and services that societies depend on: energy, water, transport, healthcare, and communications. You will study fault and attack models (including attack trees), analyse large-scale network robustness, examine real-world attacks by state actors, and understand security challenges in industrial control systems protocols.

---

## Table of Contents
1. [Critical National Infrastructure — Overview](#1-critical-national-infrastructure--overview)
2. [Threat Landscape for CNI](#2-threat-landscape-for-cni)
3. [Attack Trees and Attack Modelling](#3-attack-trees-and-attack-modelling)
4. [Fault and Attack Models for Cyber-Physical Systems](#4-fault-and-attack-models-for-cyber-physical-systems)
5. [Network Robustness and Graph Theory](#5-network-robustness-and-graph-theory)
6. [Industrial Control Systems (ICS) and SCADA](#6-industrial-control-systems-ics-and-scada)
7. [ICS/SCADA Protocols and Their Vulnerabilities](#7-icsscada-protocols-and-their-vulnerabilities)
8. [Case Studies — State Actor Attacks on CNI](#8-case-studies--state-actor-attacks-on-cni)
9. [Regulatory and Governance Framework for CNI Security](#9-regulatory-and-governance-framework-for-cni-security)
10. [Securing Critical Infrastructure](#10-securing-critical-infrastructure)

---

## 1. Critical National Infrastructure — Overview

**Critical National Infrastructure (CNI)** refers to assets, systems, and networks that are essential for the functioning of society and the economy. Their disruption or destruction would have severe impacts on national security, public health, safety, or economic stability.

### UK CNI Sectors (CPNI Definition)
The UK's Centre for the Protection of National Infrastructure (CPNI) defines 13 CNI sectors:

| Sector | Examples |
|--------|---------|
| Energy | Power generation, electricity grid, oil and gas pipelines |
| Transport | Rail, aviation, road, maritime |
| Water | Water supply, sewage treatment |
| Communications | Internet infrastructure, telecoms, broadcasting |
| Health | NHS, pharmaceutical supply chains |
| Finance | Banking, payment systems, financial markets |
| Food | Agriculture, food production and distribution |
| Government | Central and local government systems |
| Emergency Services | Police, fire, ambulance |
| Space | Satellite systems, GPS |
| Civil Nuclear | Nuclear power stations |
| Defence | Military systems and supply chains |
| Chemicals | Chemical production and storage |

### Why CNI is a Priority Target
- **Societal impact:** Attacks can affect millions of civilians simultaneously
- **High-value intelligence:** CNI systems contain sensitive operational data
- **Coercive leverage:** Threatening or disrupting CNI gives adversaries political leverage
- **Cascading failures:** CNI sectors are interdependent — power failure affects water, healthcare, communications

### The IT/OT Convergence Problem
- **IT (Information Technology):** General-purpose computers, networks, internet-facing systems
- **OT (Operational Technology):** Industrial control systems, PLCs, sensors — designed for reliability, not security
- **Convergence:** Modern CNI increasingly connects OT to IT for monitoring, remote management, and efficiency — greatly expanding the attack surface

---

## 2. Threat Landscape for CNI

### State Actor Threats (APTs)
Advanced Persistent Threats (APTs) sponsored by nation-states are the primary sophisticated threat to CNI.

**Key State Actor Groups:**
| Actor | Attributed Country | Known CNI Targets |
|-------|-------------------|-------------------|
| Sandworm | Russia (GRU) | Ukrainian power grid, NotPetya, UK CNI |
| Lazarus Group | North Korea | Financial systems, energy |
| APT40 | China (MSS) | Maritime, aviation, energy |
| Volt Typhoon | China | US CNI pre-positioning |
| APT33/Shamoon operators | Iran | Saudi Aramco, Gulf energy sector |

### Criminal and Ransomware Threats
- Ransomware groups increasingly target CNI (Colonial Pipeline, 2021)
- Often motivated by financial gain but can cause national security impacts
- RaaS (Ransomware-as-a-Service) lowers barriers to attacking CNI

### Hacktivist Threats
- Ideologically motivated; disrupt rather than destroy
- Anonymous-affiliated groups have targeted energy and government sites
- Generally lower sophistication than state actors

### Insider Threats
- Employees with legitimate access are particularly dangerous in CNI
- Disgruntled employees or those recruited by foreign intelligence
- Example: Maroochy Water Services attack (2000) — former contractor hacked sewage system

---

## 3. Attack Trees and Attack Modelling

### What is an Attack Tree?
An **attack tree** is a structured, hierarchical way of representing how an attacker might achieve a goal. Introduced by Bruce Schneier (1999).

### Structure
- **Root node:** The attacker's goal (e.g. "Disrupt electricity supply to city")
- **Internal nodes:** Sub-goals that contribute to the parent goal
- **Leaf nodes:** Elementary attacks or conditions (e.g. "Compromise SCADA workstation")
- **AND nodes:** All child conditions must be satisfied
- **OR nodes:** Any one child condition suffices

### Example Attack Tree — Disrupting a Power Grid
```
Goal: Cause blackout in city
├── OR: Destroy physical infrastructure
│   ├── Bomb substation
│   └── Sabotage transformer
└── OR: Compromise SCADA control system
    ├── AND: Access SCADA network
    │   ├── OR: Compromise IT network
    │   │   ├── Phishing → foothold → pivot to OT
    │   │   └── Supply chain compromise
    │   └── OR: Direct OT access
    │       ├── Exploit internet-exposed SCADA
    │       └── Physical intrusion → connect device
    └── Execute malicious ICS commands
        ├── Open circuit breakers remotely
        └── Inject false sensor data to cause equipment damage
```

### Attack Tree Analysis
Attack trees can be annotated with:
- **Cost** to attacker (financial, expertise, time required)
- **Probability** of success
- **Detectability**
- **Countermeasure cost** to defender

This allows systematic evaluation of which attack paths are most likely and which defences give the best return.

### Attack Graphs
An evolution of attack trees that models the **network state** and how multiple vulnerabilities chain together:
- Nodes represent system states
- Edges represent exploits/actions that transition between states
- Useful for modelling multi-step attacks through a network
- Tools: MulVAL, TVA (Topological Vulnerability Analysis)

### STRIDE Threat Model (Applied to ICS)
STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege) can be applied to ICS components to identify threats to each element of the system.

---

## 4. Fault and Attack Models for Cyber-Physical Systems

### Cyber-Physical Systems (CPS)
Systems where computation and physical processes are tightly coupled. The digital (cyber) side monitors and controls physical infrastructure.

**Examples:** Power grid (SCADA controls physical switches), autonomous vehicles, water treatment plants, medical devices, aircraft fly-by-wire systems.

### Fault Models

**Crash Faults**
- A component stops functioning entirely
- Easiest to detect (absence of expected data/responses)

**Byzantine Faults**
- A component behaves arbitrarily — sends incorrect, inconsistent, or contradictory data to different parts of the system
- Can be caused by bugs, hardware failure, or deliberate attack
- Much harder to detect and tolerate
- **Byzantine Fault Tolerance (BFT):** Requires 3f+1 nodes to tolerate f Byzantine faulty nodes

**Fail-Stop Faults**
- Component stops after detecting an error (conservative fail-safe behaviour)
- Desirable in safety-critical systems (nuclear, aviation)

### Attack Models for CPS

**False Data Injection (FDI) Attacks**
- Attacker manipulates sensor readings to deceive the control system
- The control system makes decisions based on false data, potentially causing physical damage
- Example: Inject false temperature readings to disable cooling → overheat equipment

**Replay Attacks**
- Capture legitimate sensor readings; replay them to the controller while actually manipulating the physical process
- System appears normal while being attacked
- Stuxnet used this — replayed normal centrifuge data to operators while spinning centrifuges at damaging speeds

**Time-Delay Attacks**
- Introduce delays in sensor data or control commands
- Can destabilise closed-loop control systems that depend on timing

**Covert Attacks**
- Attack designed to remain undetected by the existing anomaly detection system
- Attacker may have a model of the physics and stay within "normal" bounds while slowly degrading the system

### Resilience Concepts
- **Redundancy:** Multiple sensors/actuators so failure of one doesn't compromise the whole system
- **Diversity:** Use different hardware/software from different suppliers so a single vulnerability can't affect all redundant components
- **Physical isolation:** Air-gapped networks; the physical process continues safely even if cyber is compromised
- **Fail-safe design:** Default to a safe state when control is lost (e.g. power plant SCRAM shuts down the reactor on control failure)

---

## 5. Network Robustness and Graph Theory

### Why Graph Theory Matters for CNI
Power grids, the internet, transport networks, and supply chains can all be modelled as graphs. Graph theory provides tools for analysing their resilience to failures and attacks.

### Key Graph Properties

**Degree:** Number of connections a node has  
**Path length:** Number of edges between two nodes  
**Clustering coefficient:** How connected a node's neighbours are to each other  
**Betweenness centrality:** How often a node lies on the shortest path between other nodes — high betweenness nodes are critical "bridges"  

### Random vs. Scale-Free Networks

**Random (Erdős–Rényi) Networks**
- Each edge exists with equal probability
- Degree distribution follows a Poisson distribution (most nodes have similar degree)
- Robust against random failures (removing random nodes has limited effect on connectivity)
- Vulnerable to targeted attacks on high-degree nodes (but there are few very high-degree nodes)

**Scale-Free Networks (Barabási–Albert Model)**
- Degree distribution follows a power law: P(k) ∝ k^(-γ)
- A few "hub" nodes have very high degree; most nodes have few connections
- Resilient to random failures (most nodes are low-degree; removing them doesn't harm connectivity)
- **Highly vulnerable to targeted attacks on hub nodes**
- The internet, power grids, and transportation networks exhibit scale-free properties

**Implication for CNI Security:** Targeted attacks on hub nodes (major internet exchange points, key substations, busiest airports) are far more effective at disrupting CNI than random attacks. Defenders must prioritise protecting high-centrality nodes.

### Percolation Theory
Quantifies when a network becomes disconnected under random or targeted removal of nodes:
- **Critical threshold (p_c):** The fraction of nodes that must be removed to fragment the network
- Scale-free networks have high critical threshold for random failures (very robust)
- But much lower effective threshold under targeted attack

### Interdependent Networks
CNI sectors are interdependent — power grids need communications to operate; communications networks need power. This creates **cascading failures**:
- Failure of nodes in one network can cause failures in dependent networks
- Cascading can amplify a relatively minor initial failure into a catastrophic outage
- 2003 Northeast US/Canada blackout: initial line trip → overload cascade → 55 million people without power

---

## 6. Industrial Control Systems (ICS) and SCADA

### ICS Overview
**Industrial Control Systems (ICS)** monitor and control industrial processes. Security failures can have physical consequences — equipment damage, environmental contamination, or loss of life.

### Key Components

**SCADA (Supervisory Control and Data Acquisition)**
- Wide-area monitoring and control system
- Central SCADA server collects data from Remote Terminal Units (RTUs) over long-distance links
- Operators view data on HMI (Human Machine Interface) screens and issue control commands
- Used in: electricity grids, oil pipelines, water treatment

**DCS (Distributed Control System)**
- Used within a single site (factory, plant)
- Controllers distributed throughout the process
- More real-time than SCADA; tighter feedback loops

**PLC (Programmable Logic Controller)**
- Ruggedised industrial computer that directly controls physical processes
- Ladder logic or function block programming
- Direct interface to actuators (valves, motors, circuit breakers) and sensors

**RTU (Remote Terminal Unit)**
- Field device that interfaces sensors and actuators to the SCADA network
- Often deployed in remote locations (substations, pipeline pump stations)

**HMI (Human Machine Interface)**
- Operator workstation showing process data; allows manual override commands
- Often Windows-based — a common entry point for malware

### ICS vs. IT: Key Differences

| Characteristic | IT Systems | ICS/OT Systems |
|---------------|-----------|----------------|
| Primary goal | Confidentiality | Availability and integrity |
| Update frequency | Regular patches | Rarely (fear of disruption); some never patched |
| Lifetime | 3–5 years | 15–30+ years |
| Operating environment | Office, data centre | Harsh industrial (heat, dust, vibration) |
| Real-time requirements | Low | High (millisecond responses) |
| Downtime tolerance | High | Very low (stopping a process has safety implications) |
| Vendor support | Active | Often legacy/end-of-life |

---

## 7. ICS/SCADA Protocols and Their Vulnerabilities

### Modbus
- Original serial protocol (1979); widely used in PLCs
- **No authentication, no encryption** — any device on the Modbus network can send commands
- Modern TCP/IP version (Modbus TCP) inherits these weaknesses over IP networks
- Attack: any network-connected device can send arbitrary function codes to PLCs

### DNP3 (Distributed Network Protocol 3)
- Designed for SCADA communications in utilities (electricity, water)
- Originally serial; now runs over TCP/IP (DNP3 Secure Authentication added later)
- Original versions: **no authentication**; remote commands could be spoofed
- DNP3 SA adds HMAC-based authentication — but not widely deployed

### IEC 61850
- Modern standard for substation automation in power grids
- Supports high-speed peer-to-peer messaging (GOOSE — Generic Object Oriented Substation Events)
- GOOSE messages: no authentication in base standard → attackers who gain network access can send forged trip commands to circuit breakers
- IEC 62351 adds security extensions (authentication, encryption) — adoption is slow

### OPC (OLE for Process Control)
- Middleware standard for communication between Windows-based HMI software and PLCs/RTUs
- OPC Classic uses DCOM (Windows networking) — notoriously complex to secure, often requires opening broad firewall rules
- OPC UA (Unified Architecture): modern replacement with security built in (TLS, authentication, authorisation)

### Common ICS Vulnerability Patterns
- **Internet exposure:** Shodan searches routinely find SCADA interfaces directly internet-accessible
- **Flat networks:** OT and IT on the same network with no segmentation
- **Legacy systems:** Windows XP/7 on HMI workstations; no updates possible
- **Vendor remote access:** Modems or VPNs for vendor maintenance left permanently connected
- **Default credentials:** Never changed from factory defaults

---

## 8. Case Studies — State Actor Attacks on CNI

### Stuxnet (2010) — Iran Nuclear Programme
The most sophisticated publicly known cyberweapon before or since.

**Target:** Natanz uranium enrichment facility (Iran)  
**Attacker:** Joint US-Israeli operation (Operation Olympic Games)  
**Method:**
1. Delivered via infected USB drives (to cross the air gap)
2. Exploited four Windows zero-days to spread and gain admin rights
3. Targeted Siemens S7-315 and S7-417 PLCs running Siemens Step 7 software
4. Modified PLC code to spin centrifuges at damaging speeds while reporting normal operation to operators
5. Also installed a rootkit on the Siemens engineering software to hide malicious ladder logic

**Impact:** Destroyed approximately 1,000 centrifuges; delayed Iran's nuclear programme by 1–2 years  
**Significance:** First publicly confirmed cyberweapon causing physical destruction; demonstrated ICS attacks are no longer theoretical

### Ukraine Power Grid Attacks (2015 and 2016)
**2015 (BlackEnergy/Sandworm):**
- Spear phishing → foothold on corporate IT → lateral movement to OT
- Operators' credentials stolen; remote access used to open circuit breakers
- 230,000 customers lost power for 1–6 hours in western Ukraine
- Also wiped firmware on serial-to-Ethernet converters to prevent remote recovery

**2016 (Industroyer/Crashoverride):**
- More sophisticated — dedicated malware with modules for IEC 101/104, IEC 61850, and DNP3 protocols
- Could directly issue commands to substations without human operators
- Caused 1-hour blackout in Kiev (possibly a test or demonstration rather than full attack)

**Significance:** First time malware specifically designed to attack power grid protocols; demonstrated capability to operate ICS protocols autonomously

### Colonial Pipeline (2021) — USA
**Target:** Major US fuel pipeline supplying 45% of East Coast fuel  
**Attacker:** DarkSide ransomware group (Russia-based)  
**Method:** Compromised via leaked VPN credentials (no MFA) → ransomware deployment on IT network  
**Impact:** Colonial shut down the OT pipeline operations proactively (to prevent spread); 6-day shutdown caused fuel shortages along East Coast; ~$4.4M ransom paid  
**Note:** The OT system itself wasn't directly attacked — the IT billing/business systems were. Colonial shut OT down out of caution.  
**Significance:** Even IT-only ransomware can cause CNI disruption through operational decisions; highlighted VPN security and MFA importance

### NotPetya (2017) — Masquerading as Ransomware
**Deployed via:** Trojanised Ukrainian accounting software update (M.E.Doc)  
**Spread:** EternalBlue + Mimikatz credential harvesting → rapid propagation across enterprise networks  
**Target:** Primarily Ukraine, but spread globally including Maersk, Merck, FedEx, Mondelez  
**Impact:** ~$10 billion in damages worldwide; Maersk lost 45,000 PCs and 4,000 servers; entire global shipping operations disrupted  
**Attributed to:** Russian GRU (Sandworm)  
**Significance:** Largest economic cyberattack in history; demonstrated how cyber weapons can escape intended targets; raised questions about state liability for collateral damage

---

## 9. Regulatory and Governance Framework for CNI Security

### UK Framework

**CPNI (Centre for the Protection of National Infrastructure)**
- Government authority providing security advice to CNI sectors
- Produces good practice guides, threat assessments, and protective security consultancy

**NCSC (National Cyber Security Centre)**
- Part of GCHQ; primary authority on CNI cyber security
- Provides threat intelligence, incident response, and guidance
- Active Cyber Defence programme (ACD) for government and CNI

**NIS Regulations 2018 (Network and Information Systems)**
- UK implementation of EU NIS Directive
- Requires Operators of Essential Services (OES) in energy, water, transport, health, digital infrastructure to:
  - Implement appropriate and proportionate security measures
  - Report significant incidents to sector regulators
  - Demonstrate security compliance
- Updated by NIS2 Directive (EU) 2022 — UK considering similar updates

**Sector-Specific Regulators**
- Ofgem (energy), Ofwat (water), CAA (aviation), ORR (rail), FCA (finance) — all have CNI security responsibilities

### International Framework

**EU NIS2 Directive (2022):** Expanded scope and stricter requirements vs. original NIS  
**IEC 62443:** International standard for industrial automation and control system security  
**NIST SP 800-82:** Guide to ICS Security  
**NERC CIP (North America):** Mandatory cybersecurity standards for bulk electric system  

---

## 10. Securing Critical Infrastructure

### Defence-in-Depth for ICS
No single control is sufficient; security must be layered:

1. **Perimeter:** Firewall between IT and OT networks; DMZ for data historians
2. **Network segmentation:** Separate PLCs/RTUs from engineering workstations from HMIs
3. **Access control:** MFA for all remote access; least privilege for operator accounts
4. **Monitoring:** OT-specific IDS (Claroty, Dragos, Nozomi Networks); anomaly detection
5. **Patch management:** Where patching is impossible, compensating controls (IDS rules, network segmentation)
6. **Physical security:** Physical access controls to substations, control rooms, relay cabinets
7. **Incident response:** OT-specific playbooks; maintain operational continuity during response

### The Purdue Model (ISA-99)
A hierarchical model for ICS network architecture:
- **Level 0:** Physical process (sensors, actuators)
- **Level 1:** PLCs, RTUs, intelligent field devices
- **Level 2:** SCADA, DCS, HMI
- **Level 3:** Site operations (historian, maintenance)
- **DMZ (between Level 3 and 4)**
- **Level 4:** Business/enterprise network
- **Level 5:** Internet / external connections

Strict data flow rules between levels with firewalls at each boundary reduce attack paths.

### Zero Trust for OT
Traditional perimeter-based security assumes the internal network is trusted. Zero Trust applies to OT:
- Every device and user must authenticate and be authorised for each action
- Microsegmentation: PLC-to-PLC communication must be explicitly permitted
- Continuous monitoring of OT traffic for anomalies

### Supply Chain Security
- CNI hardware and software supply chains are an attack vector
- Firmware tampering, malicious components, or backdoored software updates
- Mitigations: Hardware bill of materials (HBOM); software supply chain assurance; trusted vendor programmes; code signing for firmware updates

---

*Key reading: Stallings, W. (2015) Foundations of Modern Networking. Anderson, R. (2020) Security Engineering Ch. 21. ICS-CERT Advisories. Langner, R. (2011) "Stuxnet: Dissecting a Cyberweapon." Barabási, A.L. (2016) Network Science (free online).*
