# 🃏 Network Security Flashcards

> **How to use these:** Cover the answer, read the question, try to answer from memory, then reveal. Repeat any you got wrong until you get them all right.

---

## Section A: Fundamentals

**Q1:** What is the difference between a router and a switch?
> **A:** A **switch** connects devices *within* the same network (same LAN) and uses MAC addresses to direct traffic. A **router** connects *different* networks together (e.g. your home network to the internet) and uses IP addresses to forward packets.

---

**Q2:** What is an IP address and why does it matter for security?
> **A:** An IP address is a unique numerical label assigned to every device on a network. It matters for security because: firewalls use IP addresses to allow/block traffic; attackers target specific IPs; logs record IP addresses to trace incidents; and IP spoofing can be used to impersonate devices.

---

**Q3:** What is the difference between a public and a private IP address?
> **A:** **Private IPs** (e.g. 192.168.x.x, 10.x.x.x) are used inside local networks and are not routable on the internet. **Public IPs** are assigned by ISPs and are visible on the internet. NAT (Network Address Translation) maps private IPs to the public IP when communicating externally.

---

**Q4:** What is a MAC address and how does it differ from an IP address?
> **A:** A **MAC address** is a hardware identifier (e.g. `AA:BB:CC:DD:EE:FF`) burned into a network interface card. Unlike IP addresses (which can change and are network-layer), MAC addresses are used at the data-link layer (Layer 2) for communication within a local network. They don't change (though they can be spoofed with software).

---

**Q5:** How many layers does the OSI model have? Name them from bottom to top.
> **A:** 7 layers: Physical → Data Link → Network → Transport → Session → Presentation → Application. Memory trick: **"Please Do Not Throw Sausage Pizza Away"**

---

## Section B: TCP/IP

**Q6:** What are the three steps of a TCP three-way handshake?
> **A:** 1. **SYN** — Client sends a synchronise request. 2. **SYN-ACK** — Server acknowledges and sends its own synchronise. 3. **ACK** — Client acknowledges. Connection is now established.

---

**Q7:** How does a SYN flood attack work?
> **A:** An attacker sends many SYN packets but never completes the handshake (never sends the final ACK). The server allocates resources for each half-open connection, eventually exhausting its capacity and refusing legitimate connections. This is a type of DoS attack.

---

**Q8:** What is the key difference between TCP and UDP?
> **A:** TCP is **connection-oriented** and provides **reliable, ordered delivery** with error checking. UDP is **connectionless** with **no delivery guarantee** — it's faster but data may be lost or arrive out of order. Use TCP for accuracy (web, email); UDP for speed (video, gaming, DNS).

---

**Q9:** What port does HTTPS use? What about HTTP, SSH, and DNS?
> **A:** HTTPS = **443**, HTTP = **80**, SSH = **22**, DNS = **53**. Knowing common ports helps identify services running on a network and spot suspicious traffic on unexpected ports.

---

**Q10:** What is port scanning and what tool is commonly used for it?
> **A:** Port scanning probes a host's ports to find which are open and what services are running. The most common tool is **Nmap**. Attackers use it to find attack surfaces; defenders use it for network audits.

---

## Section C: Protocols and Their Weaknesses

**Q11:** What security problem does plain HTTP have?
> **A:** HTTP transmits data in **plain text**, meaning anyone on the network path can read it (including passwords, session cookies, form data). HTTPS solves this by encrypting traffic with TLS.

---

**Q12:** What is DNS and what is its security weakness?
> **A:** DNS translates domain names (e.g. google.com) into IP addresses. Its weakness is that traditional DNS has **no authentication** — responses can be forged (DNS cache poisoning), redirecting users to malicious sites. DNSSEC adds cryptographic signatures to mitigate this.

---

**Q13:** What is ARP poisoning and what attack does it enable?
> **A:** ARP poisoning involves sending fake ARP (Address Resolution Protocol) replies to associate the attacker's MAC address with another device's IP address. This enables a **man-in-the-middle attack** on the local network, where the attacker intercepts traffic between two hosts.

---

**Q14:** What is DHCP and what is a rogue DHCP server attack?
> **A:** DHCP automatically assigns IP addresses, subnet masks, default gateways, and DNS servers to devices joining a network. A **rogue DHCP server** is an unauthorised server that hands out fake configurations — pointing victims to attacker-controlled gateways/DNS servers, enabling traffic interception.

---

**Q15:** What is a replay attack and how is it prevented?
> **A:** A replay attack captures a legitimate authentication message and re-sends it later to gain access. Prevention: use **timestamps** (reject messages older than X seconds), **nonces** (random one-time values that must be present and fresh), and **session tokens** that expire after use.

---

## Section D: Attacks

**Q16:** What is the difference between a DoS and a DDoS attack?
> **A:** A **DoS (Denial of Service)** attack comes from a single machine. A **DDoS (Distributed DoS)** attack comes from many machines (often a botnet of thousands/millions of compromised devices), making it much harder to block since traffic comes from many sources simultaneously.

---

**Q17:** What are the three categories of DDoS attacks?
> **A:** 1. **Volumetric** — overwhelm bandwidth with sheer traffic volume (e.g. UDP flood). 2. **Protocol** — exploit protocol weaknesses (e.g. SYN flood). 3. **Application layer** — target web applications with seemingly legitimate requests (e.g. HTTP GET flood).

---

**Q18:** What is a man-in-the-middle attack?
> **A:** An attack where the attacker secretly inserts themselves between two communicating parties, intercepting and potentially altering messages. Neither party realises they're not communicating directly. Enabled by ARP poisoning, rogue Wi-Fi, SSL stripping, etc.

---

**Q19:** What is IP spoofing?
> **A:** Sending network packets with a **forged source IP address**, making them appear to come from a different host. Used in DDoS amplification attacks (victim's IP is used as the spoofed source, so amplified responses flood the victim) and to bypass IP-based access controls.

---

**Q20:** What is an evil twin attack?
> **A:** An attacker sets up a fake Wi-Fi access point with the same SSID (name) as a legitimate hotspot. Users connect to the fake AP, and all their traffic passes through the attacker, enabling interception, credential theft, and injection of malicious content.

---

## Section E: Defences

**Q21:** What is a firewall and what are the main types?
> **A:** A firewall filters network traffic based on rules. Types: **Packet filter** (checks headers only), **Stateful** (tracks connection state), **Application/WAF** (understands application protocols), **Next-Gen Firewall/NGFW** (combines all + IPS + user identity). Modern networks typically use NGFWs.

---

**Q22:** What is the "default deny" principle in firewall rules?
> **A:** Also called "deny all, permit by exception" — the default rule blocks all traffic, and you explicitly add rules to allow only what's needed. This is more secure than "default allow" (which permits everything and blocks specific bad things) because it limits the attack surface.

---

**Q23:** What is a DMZ in network security?
> **A:** A **Demilitarised Zone** — a network segment sitting between the internal trusted network and the untrusted internet. Internet-facing servers (web, email) are placed here, so if they're compromised, the attacker doesn't immediately gain access to the internal network.

---

**Q24:** What is the difference between an IDS and an IPS?
> **A:** An **IDS (Intrusion Detection System)** monitors traffic and **alerts** administrators about suspicious activity — it's passive. An **IPS (Intrusion Prevention System)** monitors and can **automatically block** attacks — it's active. IPS sits inline in the traffic flow; IDS sits out-of-band.

---

**Q25:** What is the difference between signature-based and anomaly-based intrusion detection?
> **A:** **Signature-based** matches traffic against known attack patterns — highly accurate for known attacks but blind to new ones (zero-days). **Anomaly-based** establishes a "normal" baseline and alerts on deviations — can detect unknown attacks but generates more false positives.

---

**Q26:** What is a VPN and how does it protect you?
> **A:** A **Virtual Private Network** creates an encrypted tunnel between your device and a VPN server, protecting traffic from eavesdropping and hiding your real IP address from visited sites. Useful on public Wi-Fi and for connecting remote workers to corporate networks securely.

---

**Q27:** What Wi-Fi security protocol should you use, and which should you avoid?
> **A:** Use **WPA3** (most secure, uses SAE handshake). If unavailable, **WPA2 with AES** is acceptable. Avoid **WEP** (completely broken — can be cracked in minutes) and **WPA with TKIP** (also weak). **PPTP** VPN is similarly broken and should never be used.

---

## Section F: Advanced Concepts

**Q28:** What is Zero Trust networking?
> **A:** A security model based on "never trust, always verify." No user or device is trusted by default, even if inside the corporate network. Every access request must be authenticated, authorised, and continuously validated. Key principles: verify explicitly, use least privilege, assume breach.

---

**Q29:** What is network segmentation and why is it valuable?
> **A:** Dividing a network into smaller, isolated zones (segments) so that if one is compromised, attackers can't freely move to others. Implemented using VLANs, firewalls, and subnets. Limits the "blast radius" of a breach — a core Zero Trust principle.

---

**Q30:** What is SIEM and what role does it play in network security?
> **A:** **Security Information and Event Management** — a system that aggregates and correlates logs and alerts from many sources (firewalls, IDS, servers, endpoints) in real-time. Helps security teams spot patterns across the network that individual tools might miss, enabling faster incident detection and response.

---

*Total: 30 flashcards | Recommended: Review weekly until all answers feel automatic*

👉 **Next:** [Exam Practice](exam-practice.md) | [Back to Notes](notes.md)
