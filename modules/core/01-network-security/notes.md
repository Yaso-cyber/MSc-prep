# Module 1: Network Security 🌐

> **Beginner note:** Think of a network like a postal system. Data (letters) travels between computers (houses) through roads (cables and wireless signals). Network security is about making sure only the right letters reach the right houses, and that nobody opens them along the way.

---

## Table of Contents
1. [How Networks Work](#1-how-networks-work)
2. [The OSI Model](#2-the-osi-model)
3. [TCP/IP – The Internet's Language](#3-tcpip--the-internets-language)
4. [Common Network Protocols](#4-common-network-protocols)
5. [Network Attacks](#5-network-attacks)
6. [Firewalls](#6-firewalls)
7. [Intrusion Detection & Prevention Systems (IDS/IPS)](#7-intrusion-detection--prevention-systems-idsips)
8. [Virtual Private Networks (VPNs)](#8-virtual-private-networks-vpns)
9. [Wireless Network Security](#9-wireless-network-security)
10. [DNS Security](#10-dns-security)
11. [Network Security Monitoring](#11-network-security-monitoring)
12. [Zero Trust Networking](#12-zero-trust-networking)

---

## 1. How Networks Work

### What is a Network?
A **network** is two or more computers connected together so they can share information. The internet is just the world's biggest network.

### Key Components

| Component | What It Does | Real-World Analogy |
|-----------|-------------|-------------------|
| **Router** | Directs traffic between networks | A post office sorting room |
| **Switch** | Connects devices within the same network | An internal mailbox system in an office |
| **Hub** | Broadcasts data to all connected devices (outdated) | A loudspeaker announcement |
| **Firewall** | Filters allowed/blocked traffic | A security guard at the door |
| **Network Interface Card (NIC)** | The hardware that connects a device to the network | Your home letterbox |

### IP Addresses
Every device on a network has an **IP address** — a unique number that identifies it, like a home address.

- **IPv4:** Written as four numbers, e.g. `192.168.1.1` (about 4 billion possible addresses — running out!)
- **IPv6:** Longer format, e.g. `2001:0db8:85a3::8a2e:0370:7334` (virtually unlimited addresses)

### Public vs. Private IP Addresses
- **Private IPs** (e.g. `192.168.x.x`) — used inside your home or office network; not visible on the internet
- **Public IPs** — assigned by your internet provider; visible to the outside world

### MAC Addresses
A **MAC (Media Access Control) address** is a hardware identifier baked into your network card. Unlike IP addresses, MAC addresses don't change and are used for communication within a local network.

Format: `AA:BB:CC:DD:EE:FF` (six pairs of hexadecimal numbers)

---

## 2. The OSI Model

The **OSI (Open Systems Interconnection) Model** is a conceptual framework that describes how data travels from one computer to another across a network. It has **7 layers**, each with a specific job.

> **Analogy:** Imagine sending a parcel. You (the sender) put the item in a box, label it, hand it to a courier, who drives it to a sorting office, which puts it on a plane, which delivers it to another sorting office, and finally to the recipient. Each step is like an OSI layer.

| Layer | Number | Name | What It Does | Example |
|-------|--------|------|-------------|---------|
| Top | 7 | **Application** | Interface for user applications | HTTP, FTP, DNS, Email |
| | 6 | **Presentation** | Data formatting, encryption, compression | SSL/TLS, JPEG |
| | 5 | **Session** | Managing connections between applications | Login sessions |
| | 4 | **Transport** | Reliable delivery, error checking | TCP, UDP |
| | 3 | **Network** | Routing between different networks | IP, ICMP, routers |
| | 2 | **Data Link** | Communication within a local network | Ethernet, Wi-Fi, MAC addresses |
| Bottom | 1 | **Physical** | Actual transmission of bits (0s and 1s) | Cables, radio waves, fibre |

### Why This Matters for Security
Attacks can target any OSI layer. Understanding layers helps you:
- Know *where* an attack is happening
- Choose the *right defence* for each layer
- Understand how security tools (firewalls, IDS) work

**Example:** A DDoS attack typically targets Layer 3 (Network) or Layer 4 (Transport). A phishing attack targets Layer 7 (Application).

---

## 3. TCP/IP – The Internet's Language

**TCP/IP** is the actual protocol suite the internet uses. It maps roughly to the OSI model.

### TCP vs. UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented (handshake first) | Connectionless (just sends data) |
| Reliability | Guaranteed delivery, re-sends lost packets | No guarantee — fire and forget |
| Speed | Slower (overhead from checking) | Faster |
| Order | Data arrives in order | Data may arrive out of order |
| Use cases | Web browsing, email, file transfer | Video streaming, online gaming, DNS |

### The TCP Three-Way Handshake
Before TCP data transfer, both sides agree to communicate:

```
Client                    Server
  |--- SYN ----------------->|   "Can we talk?"
  |<-- SYN-ACK --------------|   "Yes, I hear you."
  |--- ACK ----------------->|   "Great, let's go!"
  |   [Data transfer begins] |
```

**SYN** = Synchronise | **ACK** = Acknowledge

> **Security relevance:** SYN flood attacks exploit this handshake by sending thousands of SYN packets without completing the handshake, exhausting server resources.

### Port Numbers
Ports are like apartment numbers in a building — the IP address gets you to the building, the port gets you to the right flat.

| Port | Protocol | What It's Used For |
|------|----------|-------------------|
| 21 | FTP | File transfers |
| 22 | SSH | Secure remote login |
| 25 | SMTP | Sending email |
| 53 | DNS | Domain name lookups |
| 80 | HTTP | Unencrypted web browsing |
| 443 | HTTPS | Encrypted web browsing |
| 3389 | RDP | Remote desktop (Windows) |

---

## 4. Common Network Protocols

### HTTP and HTTPS
- **HTTP** (HyperText Transfer Protocol): The language web browsers use to request pages. All traffic is sent in **plain text** — anyone watching can read it.
- **HTTPS**: HTTP with **TLS encryption** added. Traffic is encrypted, so eavesdroppers see scrambled data. You see 🔒 in your browser.

> **Always use HTTPS.** HTTP is like sending a postcard — the postman can read it. HTTPS is like a sealed envelope.

### DNS – The Internet's Phone Book
**DNS (Domain Name System)** translates human-readable domain names into IP addresses.

When you type `google.com`:
1. Your device asks a **DNS resolver** (usually your ISP's): "What's the IP for google.com?"
2. The resolver checks its cache, or asks authoritative DNS servers
3. Returns `142.250.74.110` (example)
4. Your browser connects to that IP

**DNS Security Issues:**
- **DNS Spoofing/Poisoning:** Attacker inserts fake DNS records, redirecting users to malicious sites
- **DNS Hijacking:** Attacker changes DNS settings to redirect all traffic
- **DNSSEC:** A set of extensions that add digital signatures to DNS records to prevent spoofing

### DHCP
**Dynamic Host Configuration Protocol** — automatically assigns IP addresses to devices joining a network.

**DHCP Attack:** A **rogue DHCP server** can hand out fake gateway/DNS addresses, sending victims' traffic through an attacker's machine.

### ARP – Address Resolution Protocol
Translates IP addresses into MAC addresses within a local network.

**ARP Poisoning:** An attacker sends fake ARP replies, associating their MAC address with another device's IP. This enables **man-in-the-middle attacks** on local networks.

---

## 5. Network Attacks

### 5.1 Denial of Service (DoS) and Distributed DoS (DDoS)

**Goal:** Overwhelm a target so it can't serve legitimate users.

**DoS** — attack from one machine  
**DDoS** — attack from thousands (or millions) of machines, often a **botnet**

**Types of DDoS:**

| Type | How It Works | Layer |
|------|-------------|-------|
| **Volumetric** | Floods bandwidth with massive traffic (e.g. UDP flood) | L3/L4 |
| **Protocol** | Exploits weaknesses in protocols (e.g. SYN flood, Ping of Death) | L3/L4 |
| **Application** | Targets web apps with seemingly legitimate requests (e.g. HTTP flood) | L7 |

**Defences:** Traffic filtering, rate limiting, CDN with DDoS protection (Cloudflare), anycast routing, ISP-level scrubbing.

### 5.2 Man-in-the-Middle (MitM) Attacks

The attacker secretly intercepts and potentially alters communication between two parties who think they're talking directly.

```
Alice <---[attacker reads/changes everything]---> Bob
```

**Methods:**
- ARP poisoning (local network)
- Rogue Wi-Fi access points
- SSL stripping (downgrading HTTPS to HTTP)
- BGP hijacking (redirecting internet routes)

**Defences:** TLS/HTTPS, certificate pinning, HSTS, DNSSEC, VPNs.

### 5.3 Packet Sniffing / Eavesdropping

Capturing network traffic to read data. Tools like **Wireshark** do this legitimately for analysis; attackers use it maliciously on unencrypted traffic.

**Defences:** Encrypt all traffic (HTTPS, TLS, VPN), use switched networks (switches limit broadcast to relevant ports, unlike hubs).

### 5.4 Port Scanning

Attackers probe a target's ports to find open services that might be vulnerable. **Nmap** is the most common tool.

```
nmap -sV 192.168.1.1   # scan and identify services
```

**Defences:** Close unused ports, use firewalls, IDS/IPS to detect scans.

### 5.5 IP Spoofing

Sending packets with a forged source IP address to impersonate another host or hide the attacker's location.

**Used in:** DDoS amplification attacks, bypassing IP-based authentication.

**Defences:** Ingress/egress filtering (BCP38), don't rely on IP addresses alone for authentication.

### 5.6 Replay Attacks

Capturing valid data (e.g. authentication tokens) and re-transmitting it later to gain unauthorised access.

**Defences:** Timestamps, nonces (random one-time values), session tokens that expire.

---

## 6. Firewalls

A **firewall** inspects network traffic and blocks or allows it based on rules.

> **Analogy:** A firewall is like a bouncer at a club — it checks each person (packet) against a list of rules before letting them in.

### Types of Firewalls

| Type | How It Works | Pros | Cons |
|------|-------------|------|------|
| **Packet Filter** | Checks IP/port headers only | Fast, simple | Can't see inside packets |
| **Stateful Firewall** | Tracks connection state | Understands context | Can be fooled by crafted packets |
| **Application Firewall (WAF)** | Understands application protocols (HTTP, etc.) | Stops app-layer attacks | Slower, more complex |
| **Next-Gen Firewall (NGFW)** | Combines stateful + app awareness + IPS + user identity | Very powerful | Expensive |

### Firewall Rules
Rules are evaluated top-to-bottom. First matching rule wins.

```
Rule 1: ALLOW TCP from any to 443   → Allow HTTPS
Rule 2: ALLOW TCP from any to 80    → Allow HTTP
Rule 3: ALLOW TCP from 10.0.0.0/24 to 22  → Allow SSH from internal only
Rule 4: DENY all                    → Block everything else (default deny)
```

**Default Deny** (allowlist approach) is the most secure — block everything, then explicitly allow what's needed.

### DMZ (Demilitarised Zone)
A network segment that sits between the internal (trusted) network and the internet (untrusted). Web servers, email servers, and other internet-facing services are placed in the DMZ.

```
Internet → [Outer Firewall] → DMZ (web server, email) → [Inner Firewall] → Internal Network
```

---

## 7. Intrusion Detection & Prevention Systems (IDS/IPS)

### IDS (Intrusion Detection System)
Monitors traffic for suspicious activity and **alerts** security staff. It doesn't block — it just watches.

> Like a smoke alarm — it tells you there's a fire but doesn't put it out.

### IPS (Intrusion Prevention System)
Monitors traffic and can **automatically block** detected attacks in real-time.

> Like a sprinkler system — detects fire AND acts on it.

### Detection Methods

| Method | How It Works | Pros | Cons |
|--------|-------------|------|------|
| **Signature-based** | Matches traffic against known attack patterns | Accurate for known attacks | Misses new (zero-day) attacks |
| **Anomaly-based** | Detects deviations from a "normal" baseline | Can detect new attacks | Higher false positives |
| **Heuristic** | Uses rules of thumb to identify suspicious behaviour | Flexible | Complex to tune |

### Network IDS (NIDS) vs. Host IDS (HIDS)
- **NIDS:** Monitors network traffic at a network level (e.g. Snort, Suricata)
- **HIDS:** Monitors individual hosts — file changes, log entries, process activity (e.g. OSSEC, Wazuh)

---

## 8. Virtual Private Networks (VPNs)

A **VPN** creates an encrypted "tunnel" between your device and a VPN server, so your traffic is protected from eavesdropping and your real IP is hidden.

### How a VPN Works
```
Your Device → [encrypted tunnel] → VPN Server → Internet
```
- Traffic between you and the VPN server is encrypted
- Websites see the VPN server's IP, not yours
- Your ISP can see you're connected to a VPN but not what you're doing

### VPN Protocols

| Protocol | Security | Speed | Common Use |
|----------|---------|-------|-----------|
| **OpenVPN** | High | Medium | Corporate VPNs |
| **WireGuard** | High | Fast | Modern VPNs |
| **IPSec** | High | Medium | Site-to-site VPNs |
| **L2TP/IPSec** | Medium | Medium | Legacy VPNs |
| **PPTP** | Weak (broken) | Fast | Avoid! |

### Site-to-Site VPN vs. Remote Access VPN
- **Site-to-Site:** Connects two office networks permanently (e.g. London office to New York office)
- **Remote Access:** Individual users connect from home/travel to the corporate network

### VPN Limitations
- VPNs don't make you anonymous — the VPN provider can see your traffic
- Can be slow depending on server location and protocol
- "Split tunnelling" can leave some traffic unprotected

---

## 9. Wireless Network Security

### Wi-Fi Security Protocols (Evolution)

| Protocol | Year | Security | Status |
|----------|------|---------|--------|
| **WEP** | 1997 | Very weak (broken) | Never use |
| **WPA** | 2003 | Weak (TKIP can be cracked) | Avoid |
| **WPA2** | 2004 | Good (AES encryption) | Still widely used |
| **WPA3** | 2018 | Strong (SAE handshake) | Best choice |

### Common Wi-Fi Attacks

**Evil Twin Attack**
An attacker creates a fake Wi-Fi hotspot with the same name as a legitimate one. Users connect to the fake AP, and the attacker captures their traffic.

**Deauthentication Attack**
Sends forged Wi-Fi disconnect (deauthentication) frames to kick users off a network. Can force clients to reconnect, potentially to an evil twin.

**WPA2 Handshake Capture**
An attacker captures the WPA2 authentication handshake and attempts to crack the Wi-Fi password offline using a dictionary or brute-force attack.

**Defences:**
- Use WPA3 where possible
- Use a VPN on public Wi-Fi
- Verify you're connected to the correct SSID
- Use HTTPS for all traffic (HTTPS Everywhere/HSTS)

---

## 10. DNS Security

DNS is critical — compromise DNS and you control where users go on the internet.

### DNS Attacks

| Attack | How It Works |
|--------|-------------|
| **DNS Cache Poisoning** | Inject false DNS records into a resolver's cache |
| **DNS Hijacking** | Change DNS settings (on router or device) to attacker-controlled server |
| **DNS Tunnelling** | Encode data within DNS queries/responses to exfiltrate data or bypass firewalls |
| **NXDOMAIN Attack** | Flood DNS with requests for non-existent domains to exhaust resources |

### DNSSEC
**DNS Security Extensions** add cryptographic signatures to DNS records, allowing resolvers to verify they haven't been tampered with.

- DNS record publishers sign records with a private key
- Resolvers verify with the public key
- Prevents cache poisoning but not all DNS attacks
- Not universally deployed (still patchy adoption)

### DoH and DoT
- **DNS over HTTPS (DoH):** Encrypts DNS queries within HTTPS traffic — harder to intercept or block
- **DNS over TLS (DoT):** Encrypts DNS over a dedicated TLS channel

---

## 11. Network Security Monitoring

**NSM (Network Security Monitoring)** is the ongoing collection and analysis of network data to detect and respond to threats.

### Key Components

- **Packet capture (PCAP):** Raw capture of all network traffic for analysis
- **NetFlow/IPFIX:** Summarised traffic statistics (who talked to whom, when, how much) — less storage than full PCAP
- **Logs:** Firewall logs, DNS logs, DHCP logs, web proxy logs
- **SIEM:** Security Information and Event Management — aggregates and correlates logs from many sources

### Network Baseline
Establish what "normal" traffic looks like so anomalies stand out:
- Normal hours of activity
- Typical data volumes
- Expected external connections
- Standard protocols in use

---

## 12. Zero Trust Networking

**Traditional model:** "Trust but verify" — once inside the network perimeter, you're trusted.

**Zero Trust model:** "Never trust, always verify" — no device or user is trusted by default, even inside the network.

### Zero Trust Principles
1. **Verify explicitly** — always authenticate and authorise based on all available data
2. **Least privilege access** — give minimum permissions needed for the task
3. **Assume breach** — design as if attackers are already inside; limit blast radius

### Why Zero Trust?
Traditional perimeter security assumed that threats were external. But:
- Employees can be insider threats
- Credentials get stolen
- VPNs and remote work eroded the perimeter

Zero Trust is especially important for cloud environments where there's no traditional perimeter.

### Implementation
- **Multi-factor authentication (MFA)**
- **Microsegmentation** — divide networks into small zones
- **Device health checks** before granting access
- **Continuous monitoring** of all sessions

---

## 📌 Key Terms to Remember

| Term | Definition |
|------|-----------|
| **Subnet** | A smaller network carved out of a larger one |
| **VLAN** | Virtual LAN — logical separation of a network at Layer 2 |
| **NAT** | Network Address Translation — maps private IPs to a public IP |
| **Proxy** | Acts as an intermediary between clients and servers |
| **Latency** | Delay in data transmission |
| **Bandwidth** | Maximum data transfer capacity of a network link |
| **Packet** | A unit of data transmitted across a network |
| **Throughput** | Actual data transfer rate achieved |
| **TTL** | Time to Live — limits how long a packet lives in the network |
| **BGP** | Border Gateway Protocol — how routers on the internet exchange routing information |

---

## 🔁 Summary

- Networks use the **TCP/IP** model; the **OSI model** helps us understand what's happening at each layer
- **TCP** is reliable and connection-oriented; **UDP** is fast and connectionless
- Key protocols: **HTTP/HTTPS, DNS, DHCP, ARP** — each has specific security vulnerabilities
- Major attacks: **DDoS, MitM, sniffing, ARP poisoning, DNS attacks**
- Key defences: **Firewalls, IDS/IPS, VPNs, TLS/HTTPS, WPA3, DNSSEC**
- **Zero Trust** is the modern approach — never assume any device or user is safe

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [Module 2: Cryptography](../02-cryptography/notes.md)
