# Optional Module 5: Cloud Security ☁️

> **Beginner note:** Cloud computing has changed how organisations store and process data. Instead of running servers in their own building, they rent computing power from companies like Amazon (AWS), Microsoft (Azure), and Google (GCP). Cloud security is about understanding what changes when your infrastructure is managed by someone else — and how to stay secure in that new model.

---

## Table of Contents
1. [What is Cloud Computing?](#1-what-is-cloud-computing)
2. [Cloud Service Models](#2-cloud-service-models)
3. [Cloud Deployment Models](#3-cloud-deployment-models)
4. [The Shared Responsibility Model](#4-the-shared-responsibility-model)
5. [Identity and Access Management (IAM) in the Cloud](#5-identity-and-access-management-iam-in-the-cloud)
6. [Data Security in the Cloud](#6-data-security-in-the-cloud)
7. [Network Security in the Cloud](#7-network-security-in-the-cloud)
8. [Cloud Security Threats](#8-cloud-security-threats)
9. [Cloud Security Posture Management (CSPM)](#9-cloud-security-posture-management-cspm)
10. [Compliance and Governance in the Cloud](#10-compliance-and-governance-in-the-cloud)
11. [Zero Trust in Cloud Environments](#11-zero-trust-in-cloud-environments)

---

## 1. What is Cloud Computing?

**Cloud computing** delivers computing services — servers, storage, databases, networking, software — over the internet ("the cloud") on a pay-as-you-go basis.

### NIST Definition of Cloud Computing
Five essential characteristics:
1. **On-demand self-service** — provision resources without human interaction from provider
2. **Broad network access** — available over the internet from any device
3. **Resource pooling** — provider's resources serve multiple customers (multi-tenancy)
4. **Rapid elasticity** — scale up or down quickly based on demand
5. **Measured service** — usage is monitored and billed accordingly

### Why Cloud Changes Security
Traditional security assumed a clear perimeter (your data centre = trusted; everything outside = untrusted). Cloud removes this:
- Data lives on infrastructure you don't own
- Security controls are split between you and the provider
- Resources can be provisioned by anyone with an account (shadow IT risk)
- The API surface replaces the physical perimeter
- Multi-tenancy means you share hardware with other customers (logical separation, not physical)

---

## 2. Cloud Service Models

### IaaS – Infrastructure as a Service
The cloud provider manages the physical hardware (servers, networking, storage). You manage everything above the hypervisor: operating systems, databases, applications.

**Examples:** AWS EC2, Azure Virtual Machines, Google Compute Engine

**You are responsible for:** OS patching, application security, network configuration, data encryption

**Security implication:** Maximum flexibility, but maximum responsibility. If you run a misconfigured server on IaaS, that's entirely your problem.

### PaaS – Platform as a Service
The cloud provider manages the infrastructure AND the operating system/runtime. You manage only your application code and data.

**Examples:** AWS Elastic Beanstalk, Azure App Service, Google App Engine, Heroku

**You are responsible for:** Application code, data, access management

**Security implication:** You can't control what OS is running, but you also don't need to patch it. Focus shifts to application security.

### SaaS – Software as a Service
The cloud provider manages everything — infrastructure, platform, and the application itself. You just use the software.

**Examples:** Microsoft 365, Google Workspace, Salesforce, Slack

**You are responsible for:** User account management, data entered into the service, access controls within the application

**Security implication:** Very limited control over technical security. Focus on: who has accounts, what data goes in, configuration of security settings within the app.

### FaaS / Serverless
Run code without managing servers — the platform scales automatically and charges per execution.

**Examples:** AWS Lambda, Azure Functions, Google Cloud Functions

**Security implication:** Short-lived execution environments limit persistent malware; but injection vulnerabilities and insecure dependencies still apply; event source injection is a concern.

---

## 3. Cloud Deployment Models

| Model | Who Has Access | Data Location | Use Case |
|-------|--------------|--------------|---------|
| **Public Cloud** | Multiple organisations (multi-tenant) | Provider's datacentres globally | Most SaaS and general workloads |
| **Private Cloud** | Single organisation | Dedicated infrastructure | High-security/compliance requirements |
| **Hybrid Cloud** | Mix | Both on-premises and public cloud | Compliance data on-premises; other workloads in cloud |
| **Multi-Cloud** | Single organisation across multiple providers | Multiple providers | Avoid vendor lock-in; resilience |
| **Community Cloud** | Group of related organisations | Shared infrastructure | Healthcare sector, government |

---

## 4. The Shared Responsibility Model

This is **the most fundamental concept in cloud security**. Security responsibilities are divided between the cloud provider and the customer — and the split depends on the service model.

```
                    CUSTOMER RESPONSIBILITY →
SaaS:   [Data] [Users] [Devices]
PaaS:   [Data] [Users] [Devices] [Applications]
IaaS:   [Data] [Users] [Devices] [Applications] [OS] [Network Config]

                    PROVIDER RESPONSIBILITY →
SaaS:   [Everything else: hardware, hypervisor, OS, network, application]
PaaS:   [Hardware, hypervisor, OS, runtime, network infrastructure]
IaaS:   [Hardware, hypervisor, physical network]
```

### Common Misconceptions
❌ "The cloud provider is responsible for our security" — **Wrong.** The provider secures the platform; the customer secures what they put on it.

❌ "All our data is automatically encrypted in the cloud" — **Wrong.** You must explicitly enable encryption and manage keys.

❌ "We can't be breached because we're using a top-tier provider" — **Wrong.** Most cloud breaches are caused by customer misconfiguration, not provider failures.

### Most Common Cloud Security Failures
1. **Misconfigured storage buckets** — S3/blob storage set to public instead of private
2. **Overly permissive IAM policies** — excessive permissions granted to users, roles, or services
3. **Exposed management interfaces** — SSH, RDP, database ports open to the internet
4. **Unencrypted sensitive data** — data stored or transmitted without encryption
5. **Missing logging and monitoring** — no visibility into what's happening in the cloud environment

---

## 5. Identity and Access Management (IAM) in the Cloud

IAM is arguably the most important security domain in cloud environments — it's the new perimeter.

### Cloud IAM Concepts

| Concept | AWS Term | Azure Term | Meaning |
|---------|----------|-----------|---------|
| **User** | IAM User | User | Individual human identity |
| **Role** | IAM Role | Managed Identity | Identity for services/applications |
| **Group** | IAM Group | Group | Collection of users with shared permissions |
| **Policy** | IAM Policy | Role Assignment | Document defining permissions |
| **Permissions** | Actions | Operations | What a principal can do |

### IAM Best Practices

**Principle of Least Privilege:**
Grant only the specific permissions needed for each task. Avoid using wildcard permissions (`*` in AWS).

```json
// BAD — overly permissive
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}

// GOOD — specific permissions
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::my-specific-bucket/*"
}
```

**Root/Administrator Account Protection:**
- Never use root/global admin for day-to-day tasks
- Enable MFA on root accounts
- Create separate administrator accounts for human use
- Root account credentials should be used only for initial setup and locked away

**Service Accounts and Roles:**
- Use cloud provider roles (IAM Roles in AWS, Managed Identities in Azure) instead of long-term API keys embedded in code
- Never hard-code API keys or credentials in source code — they will be discovered and exploited
- Rotate access keys regularly; ideally eliminate them by using roles

**Privileged Access Workstations (PAW):**
For cloud administrators, dedicated secure workstations for administrative tasks help prevent credential theft.

### Federation and SSO
Use your corporate identity provider (Active Directory, Okta, Azure AD) federated with cloud IAM — single identity, centralised management, immediate de-provisioning when employees leave.

---

## 6. Data Security in the Cloud

### Data Classification
Before applying security controls, you must know what data you have:
- What data is stored in the cloud?
- Is any of it regulated (GDPR personal data, PCI DSS cardholder data)?
- What's the sensitivity level?

### Encryption in the Cloud

**In Transit:** All data moving between your systems and the cloud, and within the cloud, should be encrypted with TLS 1.2+ (TLS 1.3 preferred).

**At Rest:** Cloud storage should always be encrypted. Most cloud providers offer:
- **Provider-managed encryption** — provider generates and manages keys (convenient but less control)
- **Customer-managed keys (CMK)** — you control the keys through a Key Management Service (KMS)
- **Customer-provided keys (BYOK/HYOK)** — you generate keys and either bring them to the provider or hold them yourself

The more control over keys, the more ability to truly control access to data.

**Key Management Services:**
- AWS: KMS (Key Management Service), CloudHSM
- Azure: Key Vault, Dedicated HSM
- GCP: Cloud KMS, Cloud HSM

### Data Loss Prevention (DLP)
Cloud-native DLP tools scan data for sensitive patterns (credit card numbers, NHS numbers, email addresses) and apply policies — alerting, blocking exfiltration, or encrypting.

### Secure Deletion
When terminating cloud resources, ensure data is properly deleted. Cloud providers use cryptographic erasure — deleting the encryption key makes data permanently inaccessible. Verify deletion policies with your provider.

### Object Storage Security (S3 / Blob / GCS)
Object storage misconfigurations (public access enabled) have been responsible for some of the largest data breaches:
- Disable public access at the account level unless explicitly needed
- Enable versioning and object lock for compliance
- Use bucket policies to restrict access to specific IAM principals
- Enable access logging
- Use pre-signed URLs for time-limited access rather than making buckets public

---

## 7. Network Security in the Cloud

### Virtual Private Cloud (VPC)
A logically isolated section of the cloud where you launch resources. The VPC provides network isolation — resources in different VPCs can't communicate by default.

**VPC Components:**
- **Subnets:** Subdivide the VPC (public subnet — internet accessible; private subnet — no direct internet access)
- **Security Groups:** Virtual firewalls attached to instances — control inbound/outbound traffic by port/protocol/source
- **Network ACLs:** Stateless firewalls at the subnet level — additional layer of control
- **Internet Gateway:** Allows public subnet resources to communicate with the internet
- **NAT Gateway:** Allows private subnet resources to initiate outbound connections to the internet without being directly accessible inbound

### Defence in Depth in Cloud Networks
```
Internet
  ↓
[WAF / CloudFront / DDoS Protection]
  ↓
[Internet Gateway]
  ↓ Public Subnet
[Load Balancer] ← Security Group: 80/443 from anywhere
  ↓ Private Subnet
[Application Servers] ← Security Group: 8080 from Load Balancer only
  ↓ Private Subnet
[Database] ← Security Group: 5432 from App Servers only
```

### Cloud WAF (Web Application Firewall)
Managed WAF services (AWS WAF, Azure WAF, Cloudflare) inspect HTTP/HTTPS traffic for web application attacks (OWASP Top 10) and apply rule sets.

### VPC Peering and Private Connectivity
- **VPC Peering:** Connects two VPCs privately without traffic going over the public internet
- **Private Link:** Access cloud services (S3, etc.) without internet exposure
- **VPN / Direct Connect:** Site-to-site connectivity between on-premises and cloud without internet exposure

---

## 8. Cloud Security Threats

### Top Cloud Security Threats (CSA Top 11 — Cloud Security Alliance)

1. **Insufficient Identity, Credential, Access, and Key Management** — Overly permissive IAM; stolen API keys; lack of MFA
2. **Insecure Interfaces and APIs** — Cloud resources managed via APIs; insecure APIs expose the entire environment
3. **Misconfiguration and Inadequate Change Control** — The #1 cause of cloud breaches; public S3 buckets; open security groups
4. **Lack of Cloud Security Architecture and Strategy** — Lifting and shifting on-premises insecure configurations to cloud
5. **Insecure Software Development** — Vulnerable code deployed as cloud services
6. **Unsecured Third-Party Resources** — Third-party marketplace solutions or code with vulnerabilities or backdoors
7. **System Vulnerabilities** — Unpatched cloud-hosted systems
8. **Accidental Cloud Data Disclosure** — Misconfigured sharing settings in SaaS (e.g. sharing a Google Doc with "anyone with the link")
9. **Serverless and Container Workload Misconfiguration** — Container escapes; misconfigured Kubernetes
10. **Limited Cloud Visibility / Observability** — Insufficient logging prevents detection and forensic investigation
11. **Abuse of Cloud Services** — Attackers using cloud resources for C2, crypto-mining, hosting phishing sites

### Specific Attack Patterns

**Cloud Credential Theft:**
Developers accidentally commit API keys to public GitHub repositories — attackers scan GitHub for these and immediately exploit them for cryptomining, data exfiltration, or launching attacks.

**EC2 Instance Metadata Service (IMDS) Attack:**
When an application running on an EC2 instance is vulnerable to SSRF, an attacker can make the application call `http://169.254.169.254/latest/meta-data/iam/security-credentials/` to retrieve the instance's IAM role credentials.

**Mitigation:** Use IMDSv2 (requires a session token, preventing SSRF exploitation); apply least privilege to instance roles.

---

## 9. Cloud Security Posture Management (CSPM)

**CSPM** tools continuously scan cloud environments for security misconfigurations and compliance violations.

**What they check:**
- Are storage buckets publicly accessible?
- Are security groups allowing unrestricted inbound access?
- Is MFA enabled for all users?
- Is logging (CloudTrail, Azure Monitor) enabled?
- Are resources compliant with security benchmarks (CIS AWS Foundations)?

**Tools:**
- Native: AWS Security Hub, Azure Security Center / Defender for Cloud, Google Security Command Center
- Third-party: Wiz, Prisma Cloud, Orca Security

### CIS Benchmarks
The **CIS (Center for Internet Security)** publishes hardening benchmarks for cloud environments (CIS AWS Foundations Benchmark, CIS Azure Security Benchmark). These provide specific configuration recommendations — excellent starting point for cloud security configuration.

---

## 10. Compliance and Governance in the Cloud

### Data Residency and Sovereignty
Some regulations require data to remain in specific geographic regions. Cloud providers offer region selection — you must configure this correctly and verify it.

- **GDPR:** Personal data can leave the EU/EEA only with adequate protection (Standard Contractual Clauses, adequacy decision)
- **UK Data Protection Act 2018:** Similar restrictions post-Brexit
- **Sector regulations:** NHS data may need to remain within the UK

### Cloud-Specific Compliance Frameworks
- **Cloud Security Alliance CCM (Cloud Controls Matrix):** Controls framework specifically for cloud security
- **SOC 2 Type II:** Attests to security, availability, and confidentiality of cloud services over time. Often required by enterprise customers of SaaS providers.
- **FedRAMP (US):** Government cloud authorisation programme
- **ISO 27017/27018:** Cloud-specific extensions to ISO 27001 (security controls for cloud services / PII in cloud)

### Right to Audit
Your right to audit your cloud provider's security is typically limited by contract. Cloud providers undergo third-party audits and share SOC reports, ISO 27001 certificates, and penetration test summaries — these are the primary assurance mechanisms for customers.

---

## 11. Zero Trust in Cloud Environments

Cloud environments are naturally aligned with Zero Trust principles because:
- There is no traditional network perimeter
- Users and services access resources from anywhere
- Every API call is a discrete access request that can be evaluated

### Cloud Zero Trust Architecture
- **Identity is the perimeter** — who you are, not where you are
- All resources accessed via identity-aware proxy (e.g. Google BeyondCorp, Cloudflare Access, Azure AD Application Proxy)
- Device compliance checked before granting access
- Microsegmentation via VPC design and security groups — services only communicate with what they need to
- All access logged; continuous behavioural analytics

---

## 📌 Summary

- Cloud computing offers IaaS, PaaS, and SaaS — your security responsibilities differ for each
- **Shared Responsibility Model** — the provider secures the platform; you secure what you put on it
- **IAM is the new perimeter** — misconfigured permissions are the leading cause of cloud breaches
- Encrypt all data at rest and in transit; use customer-managed keys for sensitive data
- Disable public access to storage by default; apply least privilege everywhere
- Use CSPM tools to continuously monitor for misconfigurations
- Cloud compliance requires understanding data residency requirements and available certifications

---

👉 **Next:** [Flashcards](flashcards.md) | [Exam Practice](exam-practice.md) | [AI & ML Security →](../06-ai-ml-security/notes.md)
