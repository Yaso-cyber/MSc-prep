# 📝 Network Security – Practice Exam

> **Instructions:** Attempt each question before reading the model answer. These reflect the style of questions at Royal Holloway. Allow approximately 2 hours for the full paper.
> 
> **Marking guide:** Short answer = 5–10 marks | Essay = 15–25 marks

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain the purpose of the OSI model. For each of the following attacks, identify the OSI layer(s) most directly targeted and briefly explain why:
- (a) A SYN flood attack
- (b) A phishing email with a malicious link
- (c) A Wi-Fi deauthentication attack
- (d) Intercepting unencrypted HTTP form data

<details>
<summary>📋 Model Answer</summary>

**Purpose of OSI model:** The OSI (Open Systems Interconnection) model is a conceptual framework with 7 layers that standardises how different network functions are organised and how data flows from application to physical transmission. It helps engineers and security professionals understand, diagnose, and protect networks at each functional level. (2 marks)

**(a) SYN flood — Layer 4 (Transport)**
A SYN flood exploits the TCP three-way handshake at the Transport layer. By sending many SYN packets without completing the handshake, the attacker exhausts the server's half-open connection table, denying service to legitimate users. (2 marks)

**(b) Phishing email — Layer 7 (Application)**
Phishing targets the Application layer because it exploits user-facing protocols (email/SMTP, HTTP/HTTPS) and relies on human interaction with application-level content (clicking links, entering credentials). (2 marks)

**(c) Deauthentication attack — Layer 2 (Data Link)**
Wi-Fi deauthentication frames are management frames at the Data Link (MAC) layer. The attack sends forged 802.11 management frames to disconnect clients from access points. WPA2 doesn't authenticate management frames, which is why this works. (1 mark)

**(d) HTTP data interception — Layer 6 (Presentation) / Layer 7 (Application)**
Unencrypted HTTP data is visible as plain text at the Application and Presentation layers. Without TLS encryption (which would protect at Layer 6), the data is readable to any observer on the network path. (1 mark)

</details>

---

### Q2 (6 marks)
A company's network administrator discovers that internal users are being redirected to a fraudulent banking website even though they typed the correct domain name. Identify the most likely attack, explain how it works, and suggest two technical countermeasures.

<details>
<summary>📋 Model Answer</summary>

**Attack: DNS Cache Poisoning (or DNS Hijacking)** (1 mark)

**How it works:** DNS Cache Poisoning involves an attacker injecting false DNS records into a DNS resolver's cache. When a legitimate user queries a domain (e.g. mybank.com), the compromised DNS resolver returns the attacker's IP address instead of the real one. The user's browser connects to the malicious server, which may display a convincing fake website to steal credentials. The attack exploits the fact that traditional DNS has no authentication mechanism for responses. (2 marks)

**Countermeasures:**
1. **DNSSEC (DNS Security Extensions):** Adds cryptographic digital signatures to DNS records. Resolvers can verify that records haven't been tampered with by checking signatures against published public keys. (1.5 marks)
2. **DNS over HTTPS (DoH) or DNS over TLS (DoT):** Encrypts DNS queries and responses, preventing in-transit manipulation. Also hides DNS queries from network observers. (1.5 marks)

*Alternative acceptable answers: Regularly audit DNS server settings, monitor for unexpected DNS record changes, use reputable DNS providers with built-in security.*

</details>

---

### Q3 (8 marks)
Compare and contrast stateful firewalls and next-generation firewalls (NGFWs). Under what circumstances would you recommend each?

<details>
<summary>📋 Model Answer</summary>

**Stateful Firewall:**
- Tracks the **state of active connections** (new, established, related) and uses this context to make filtering decisions
- Operates at Layers 3 and 4 (Network and Transport)
- Understands that an inbound packet is a legitimate reply to an outbound request
- Cannot inspect application-layer content (Layer 7)
- Faster and simpler than NGFWs
- Cannot detect application-layer attacks (SQL injection, XSS, malware in HTTP)

**Next-Generation Firewall (NGFW):**
- Includes all stateful firewall capabilities PLUS:
  - **Deep Packet Inspection (DPI):** Inspects payload content
  - **Application awareness:** Identifies and controls applications regardless of port
  - **Integrated IPS:** Detects and blocks known attack patterns
  - **User identity:** Links traffic to specific users (not just IPs)
  - **SSL/TLS inspection:** Can decrypt and inspect encrypted traffic
- More resource-intensive and expensive
- Requires regular signature updates

**Recommendations:**
- **Stateful firewall:** Appropriate for simple environments with limited budget, where traffic is well-understood and primarily needs basic port/IP filtering. Suitable as a secondary inner firewall where performance is critical.
- **NGFW:** Recommended for internet-facing perimeters, organisations handling sensitive data, environments with diverse applications, or where regulatory compliance requires application-layer inspection. Best practice for most modern enterprise deployments. (8 marks total — allocate 2 marks per clear comparison point and 2 marks for recommendations)

</details>

---

### Q4 (6 marks)
Explain the concept of a man-in-the-middle (MitM) attack. Describe two technically distinct methods an attacker could use to carry out a MitM attack on a corporate network and one specific defence for each method.

<details>
<summary>📋 Model Answer</summary>

**MitM Attack:** An attack where the adversary secretly positions themselves between two communicating parties, intercepting, reading, and potentially modifying messages in transit. Neither party is aware they're not communicating directly. (1 mark)

**Method 1: ARP Poisoning**
On a local Ethernet network, ARP maps IP addresses to MAC addresses. An attacker sends unsolicited (gratuitous) ARP replies claiming their MAC address corresponds to the router's IP. Victim machines update their ARP cache and send traffic intended for the router to the attacker instead.
- **Defence:** **Dynamic ARP Inspection (DAI)** on managed switches — the switch validates ARP packets against a trusted DHCP snooping binding table, dropping packets with incorrect mappings. (2.5 marks)

**Method 2: Rogue Wi-Fi Access Point (Evil Twin)**
An attacker sets up a Wi-Fi access point with the same SSID as a legitimate hotspot. Clients connect to the attacker's AP, with all traffic flowing through the attacker's device.
- **Defence:** **802.1X / WPA2-Enterprise authentication** — clients must present valid credentials before the network authenticates the AP, making it harder to impersonate. Alternatively, using a VPN for all traffic means even if connected to a rogue AP, traffic is encrypted. (2.5 marks)

</details>

---

## Section B – Essay Questions

### Q5 (20 marks)
*"Traditional perimeter-based network security is no longer sufficient in modern enterprise environments."*

Critically evaluate this statement. In your answer, discuss the limitations of perimeter security, explain the Zero Trust model as an alternative, and assess whether Zero Trust fully addresses those limitations. Use specific technical examples to support your arguments.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Introduction (2 marks)**
Define perimeter security: the traditional approach of creating a hard outer boundary (firewalls, DMZ) between a trusted internal network and an untrusted external network. Once inside the perimeter, users/devices were largely trusted.

**Limitations of Perimeter Security (6 marks)**
- **Dissolving perimeter:** Cloud computing, SaaS, remote working, BYOD, and mobile devices mean there is no longer a clear "inside" vs "outside." Employees access resources from anywhere, on any device.
- **Insider threats:** Perimeter models implicitly trust authenticated internal users. Malicious or compromised insiders have wide lateral movement freedom once inside.
- **Lateral movement:** Once an attacker breaches the perimeter (e.g. via phishing or VPN credential theft), they can move freely within the internal network to escalate privileges or reach sensitive data.
- **VPN weaknesses:** Traditional VPNs grant broad network access rather than least-privilege application access. Compromised VPN credentials give attackers extensive internal access.
- **APT (Advanced Persistent Threats):** Long-dwell-time attackers breach the perimeter, then conduct reconnaissance and move laterally over weeks or months before being detected.

**Zero Trust Model (6 marks)**
- Core principle: "Never trust, always verify" — no implicit trust based on network location
- **Verify explicitly:** Every access request authenticated and authorised using all available signals (user identity, device health, location, behaviour)
- **Least privilege access:** Grant minimum access needed for each task; use just-in-time and just-enough access
- **Assume breach:** Design as if attackers are already inside; use microsegmentation, monitor all traffic, minimise blast radius
- Technical implementations: MFA, device posture checks, microsegmentation, identity-aware proxies, ZTNA (Zero Trust Network Access), continuous monitoring and analytics

**Critical Assessment (4 marks)**
- ZT does address key perimeter limitations: lateral movement is constrained by microsegmentation; insider threats require authentication at each step; remote access is granted per-application not per-network
- However, ZT is complex and expensive to implement fully; legacy systems may not support the required authentication mechanisms; over-reliance on identity provider creates single point of failure; performance overhead from continuous verification
- ZT is best seen as a **complementary approach** rather than a complete replacement — perimeter controls still provide valuable layers of defence in a defence-in-depth strategy

**Conclusion (2 marks)**
The statement has significant merit. Perimeter security alone is insufficient for modern environments, and Zero Trust principles address its core weaknesses. However, a mature security posture combines both approaches, with ZT principles applied to high-value resources and perimeter controls maintained as an additional layer.

</details>

---

### Q6 (15 marks)
A small financial services company with 200 employees is designing a new network from scratch. They have the following requirements:
- A public-facing website
- Internal employee systems (finance, HR, email)
- A remote access solution for home workers
- Strong protection against both external and internal threats

Design a secure network architecture for this company. Justify each component of your design by explaining the threat it addresses.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Architecture Components (12 marks — 2 marks each for component + justification)**

1. **DMZ with web server**
   - Public website hosted in a DMZ, isolated from internal network by two firewalls (outer facing internet, inner facing internal LAN)
   - Justification: If the web server is compromised, attackers cannot directly pivot into internal systems. Contains blast radius of a web server breach.

2. **Next-Generation Firewall at perimeter**
   - NGFW between internet and DMZ with DPI, application-awareness, integrated IPS
   - Justification: Defends against volumetric DDoS, application-layer attacks (SQLi, XSS), and known malware signatures. Filters by application, not just ports.

3. **Internal firewall between DMZ and LAN**
   - Stateful firewall controlling traffic from DMZ to internal network (strict: only necessary flows)
   - Justification: Prevents compromised DMZ servers from reaching internal systems. Two-firewall DMZ is best practice for financial services.

4. **Network Segmentation/VLANs**
   - Separate VLANs for: Finance systems, HR, general users, IT management, Wi-Fi
   - Justification: Limits lateral movement if one segment is compromised. Finance/HR have highest data sensitivity and need isolation.

5. **IDS/IPS internally**
   - Network IDS monitoring internal segments, particularly East-West traffic (lateral movement)
   - Justification: Attackers inside the perimeter (via stolen credentials or insider threat) still generate detectable anomalous behaviour patterns.

6. **Secure Remote Access (VPN + MFA)**
   - ZTNA or site-to-VPN with WireGuard/IPSec, enforcing MFA, device health check, least-privilege application access
   - Justification: Home workers are high risk — BYOD devices may be compromised. MFA prevents credential stuffing attacks. ZTNA grants per-app access rather than broad network access.

7. **SIEM / Security Monitoring**
   - Aggregate logs from firewall, IDS, endpoints, DNS, DHCP for correlation and alerting
   - Justification: Detection of multi-stage attacks requires correlation across systems. Compliance requirements for financial services typically mandate audit logging.

**Conclusion (3 marks)**
This architecture implements defence-in-depth — multiple overlapping layers so that failure of any single control doesn't expose the whole network. It addresses external threats (perimeter NGFW, DMZ), insider threats (VLANs, internal IDS), and remote access risks (ZTNA/VPN + MFA). Appropriate for a regulated financial environment.

</details>

---

## Section C – Multiple Choice (Quick Test)

**1.** Which protocol provides reliable, ordered data delivery?
- A) UDP  
- B) ICMP  
- **C) TCP** ✓  
- D) ARP

**2.** A SYN flood attack targets which layer of the OSI model?
- A) Layer 7 (Application)  
- B) Layer 2 (Data Link)  
- **C) Layer 4 (Transport)** ✓  
- D) Layer 3 (Network)

**3.** What does DNSSEC protect against?
- A) DNS DDoS amplification attacks  
- **B) DNS cache poisoning and record tampering** ✓  
- C) DNS tunnelling  
- D) Unauthorised zone transfers

**4.** Which Wi-Fi security standard should be avoided completely?
- A) WPA3  
- B) WPA2 with AES  
- **C) WEP** ✓  
- D) WPA2-Enterprise

**5.** What is the primary purpose of a DMZ?
- A) To speed up web server performance  
- **B) To isolate internet-facing servers from the internal network** ✓  
- C) To provide DNS services  
- D) To terminate VPN connections

**6.** Zero Trust is best described as:
- A) Using only open-source security tools  
- B) Blocking all external traffic by default  
- **C) Never implicitly trusting any user or device regardless of network location** ✓  
- D) Deploying multiple firewalls at the perimeter

**7.** ARP poisoning enables which type of attack?
- A) SQL injection  
- **B) Man-in-the-middle** ✓  
- C) DDoS  
- D) Brute force

**8.** What does NAT stand for and what does it do?
- A) Network Analysis Tool — monitors traffic  
- **B) Network Address Translation — maps private IPs to a public IP** ✓  
- C) Null Addressing Technique — hides IP addresses  
- D) Network Access Table — stores MAC-to-IP mappings

---

*Score: 8/8 = Excellent | 6–7 = Good, review weak areas | Below 6 = Re-read the notes*

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next Module: Cryptography →](../02-cryptography/notes.md)**
