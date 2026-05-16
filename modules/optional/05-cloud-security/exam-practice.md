# 📝 Cloud Security – Practice Exam

> Allow approximately 90 minutes. Attempt questions before reading model answers.

---

## Section A – Short Answer Questions

### Q1 (8 marks)
Explain the Shared Responsibility Model in cloud computing. How does responsibility differ between IaaS, PaaS, and SaaS? Give one specific example of a security failure that would be entirely the customer's responsibility under each model.

<details>
<summary>📋 Model Answer</summary>

**Shared Responsibility Model** (2 marks)
The model defines the division of security obligations between the cloud provider and the customer. The provider is always responsible for the physical security of datacentres, the hypervisor layer, and the underlying global network infrastructure ("security *of* the cloud"). The customer is always responsible for their data and user access ("security *in* the cloud"). The boundary shifts based on how much of the stack the provider manages.

**IaaS** (2 marks)
Provider manages: physical hardware, hypervisor, physical networking.
Customer manages: operating system, runtime, middleware, applications, data, access management, network configuration.
*Customer failure example:* Failing to patch the Linux OS on an EC2 instance, leaving it vulnerable to a known remote code execution exploit. The provider is not responsible for patching your VMs.

**PaaS** (2 marks)
Provider manages: hardware, hypervisor, OS, runtime environment.
Customer manages: application code, data, access/identity management within the platform.
*Customer failure example:* A developer deploys an application with a SQL injection vulnerability on a PaaS platform. The platform runs securely but the customer's code is insecure — entirely the customer's responsibility.

**SaaS** (2 marks)
Provider manages: hardware, platform, application code, and infrastructure.
Customer manages: user accounts, data content, access controls within the application.
*Customer failure example:* A SaaS administrator sets a Google Workspace document to "Anyone with the link can view" exposing sensitive internal data. The application works as designed; the misconfiguration is entirely the customer's access control decision.

</details>

---

### Q2 (6 marks)
An organisation has deployed a web application on AWS. During a security review, you find:
- S3 buckets containing customer data have public read access enabled
- EC2 instances running the application have a security group allowing SSH (port 22) from `0.0.0.0/0`
- An IAM user used by the application has `AdministratorAccess` permissions
- CloudTrail logging is disabled

For each finding, explain the specific risk it creates and recommend a remediation.

<details>
<summary>📋 Model Answer</summary>

**Finding 1: Public S3 Bucket** (1.5 marks)
*Risk:* Any person on the internet can access and download customer data without authentication. Automated tools continuously scan for public S3 buckets — data would likely be discovered and exfiltrated quickly. Potential GDPR breach and significant reputational/financial damage.
*Remediation:* Enable the "Block Public Access" setting at both the bucket and account level. Review existing bucket policies to ensure no explicit public grants remain. Apply least-privilege IAM policies so only specific roles can access the bucket.

**Finding 2: SSH open to the internet** (1.5 marks)
*Risk:* Port 22 exposed to all IP addresses is targeted by automated brute-force tools within minutes of being exposed. A successful brute force or exploitation of an SSH vulnerability grants shell access to the instance.
*Remediation:* Restrict security group inbound rule for port 22 to only the specific IP address(es) of administrators (e.g. office IP, VPN endpoint). Better: remove SSH entirely from internet-facing instances and use AWS Systems Manager Session Manager for access (no ports needed, full audit trail).

**Finding 3: AdministratorAccess for application IAM user** (1.5 marks)
*Risk:* If the application is compromised (e.g. via SSRF, code execution, or credential theft), the attacker gains full AWS administrator access — can create users, access all S3 data, spin up resources, delete everything. Complete account takeover.
*Remediation:* Apply least privilege — create a specific IAM policy granting only the exact AWS actions the application needs (e.g. `s3:GetObject` on specific buckets, `sqs:SendMessage` on specific queues). Use an IAM Role rather than a user with long-term access keys; roles use temporary credentials and are more secure.

**Finding 4: CloudTrail disabled** (1.5 marks)
*Risk:* No audit log of AWS API calls. If a breach occurs, you cannot determine: what the attacker accessed, what resources were modified or deleted, which accounts were used, or when the breach started. Security investigations become impossible; compliance requirements (PCI DSS, SOC 2, ISO 27001) cannot be met.
*Remediation:* Enable CloudTrail across all regions (including global services). Store logs in a dedicated S3 bucket with Object Lock enabled (prevents deletion) and access restricted to a security logging account. Enable CloudWatch Alarms for suspicious activity (e.g. root account login, policy changes, disabling of CloudTrail itself).

</details>

---

### Q3 (6 marks)
Explain why IAM is considered "the new security perimeter" in cloud environments. Describe three specific IAM best practices and explain what risk each one mitigates.

<details>
<summary>📋 Model Answer</summary>

**IAM as the new perimeter** (2 marks)
In traditional on-premises environments, the network perimeter (firewalls, DMZ) was the primary security boundary — if traffic got through the firewall, it was largely trusted. Cloud environments eliminate this: resources are accessible via internet APIs, there's no physical network boundary between customers, and users access from any location. Security must be enforced at the **identity level** — every API call must be authenticated and authorised regardless of where it originates. Compromising an IAM credential can provide access to all resources that identity can reach, without touching any network control.

**Best Practice 1: Enforce MFA for all human accounts** (1.5 marks)
Mitigates credential theft attacks (phishing, password spraying, data breach reuse). Even if a password is stolen, the attacker cannot authenticate without the second factor. Critical for privileged accounts — compromise of an admin account without MFA is immediately catastrophic.

**Best Practice 2: Apply Least Privilege — specific policies, no wildcards** (1.5 marks)
Mitigates the blast radius of a compromised identity. If an application role has only `s3:GetObject` permission on one bucket, a compromised role can read that bucket — not the entire AWS account. Prevents attackers from pivoting from one compromised component to full account takeover. Use IAM Access Analyzer to identify unintended public/cross-account access.

**Best Practice 3: Use Roles instead of Long-Term Access Keys** (1 mark)
Mitigates credential theft from code repositories, application compromise, and key exposure. IAM Roles provide temporary, automatically-rotated credentials — no persistent secret to steal. Long-term access keys (AWS_ACCESS_KEY_ID/AWS_SECRET_ACCESS_KEY) embedded in code are routinely discovered on GitHub and exploited within minutes.

</details>

---

## Section B – Essay Question

### Q4 (20 marks)
A financial services company is migrating its core banking application from an on-premises datacentre to AWS (IaaS). The application processes customer transaction data and must comply with PCI DSS and UK GDPR.

Design a cloud security architecture for this migration. Your answer should address: the Shared Responsibility Model implications; IAM design; network architecture; data protection; logging and monitoring; and at least two compliance-specific requirements.

<details>
<summary>📋 Model Answer (Key Points)</summary>

**Shared Responsibility Model Implications (3 marks)**
In IaaS, AWS manages physical security, hypervisor, and physical networking. The bank is responsible for: OS patching and hardening; application security; network configuration (VPC, security groups); data encryption; access management; logging; and compliance. This is a significant security burden compared to SaaS — the bank's security team must treat cloud instances with the same rigor as on-premises servers.

**IAM Design (4 marks)**
- Separate AWS accounts for production/development/security (AWS Organizations) — blast radius containment; production credentials never in developer hands
- No root account usage in day-to-day operations; MFA on root; root credentials secured in physical safe
- Federate with corporate identity provider (Azure AD/Okta) via AWS SSO — single identity, immediate de-provisioning when staff leave
- Application workloads use IAM Roles with least-privilege policies — no hard-coded keys
- Privileged Access Management: separate break-glass admin accounts with additional MFA; all privileged access recorded; time-limited access
- Regular IAM Access Advisor reviews to remove unused permissions

**Network Architecture (4 marks)**
- Multi-AZ deployment for resilience (multiple Availability Zones within a region)
- Choose UK region (eu-west-2 London) for data residency compliance
- VPC with public subnets (load balancers only), private subnets (application servers), isolated private subnets (database servers)
- No direct internet access to application/database servers — NAT Gateway for outbound only
- Security groups: principle of least privilege — each tier only accepts traffic from the tier above
- AWS WAF in front of load balancer — OWASP rule set for banking application protection
- VPC Flow Logs enabled for all subnets — network forensics capability
- AWS Shield Standard for DDoS protection; consider Shield Advanced for financial services SLA

**Data Protection (4 marks)**
- All data encrypted at rest using AES-256: EBS volumes, RDS databases, S3 backups
- Customer-Managed Keys (CMK) via AWS KMS — bank controls and retains control over encryption keys; can revoke access
- TLS 1.3 enforced for all data in transit — certificate managed by ACM (AWS Certificate Manager)
- Database: RDS with encryption enabled, automated backups encrypted, cross-region backup for DR
- Tokenisation of card numbers (PANs) — store tokens, not actual card numbers, in the main application database
- DLP monitoring on S3 (Amazon Macie) to detect if card data or personal data ends up in unexpected locations

**Logging and Monitoring (3 marks)**
- CloudTrail enabled across all regions: all API calls recorded in tamper-evident central security account (Object Lock)
- VPC Flow Logs to S3 and CloudWatch
- Application logs to CloudWatch Logs with metric alarms for security events (failed logins, unusual transaction volumes)
- AWS Security Hub: aggregates findings from GuardDuty, Macie, Inspector, Config
- Amazon GuardDuty: ML-based threat detection for AWS accounts (cryptomining, credential exfiltration, unusual API calls)
- SIEM integration for security team correlation and alerting

**Compliance Requirements (2 marks)**
- **PCI DSS:** Apply CIS AWS Foundations Benchmark; quarterly vulnerability scans; annual penetration test; restrict cardholder data environment (CDE) to specific VPC/subnets; no cardholder data in logs; firewall rules documented and reviewed quarterly; AWS compliance reports via AWS Artifact
- **UK GDPR:** Data in eu-west-2 (UK) region only; DPO engaged; DPIA completed for migration; Processor agreement with AWS (Data Processing Agreement); breach notification procedure including AWS incident notification; right to erasure procedure for customer data deletion

</details>

---

## Section C – Multiple Choice

**1.** Which cloud service model gives the customer the least control over the underlying infrastructure?
- A) IaaS
- B) PaaS
- **C) SaaS** ✓
- D) FaaS

**2.** What is the primary cause of most cloud security breaches?
- A) Cloud provider infrastructure failures
- B) Nation-state attacks on cloud datacentres
- **C) Customer misconfiguration** ✓
- D) Zero-day vulnerabilities in cloud services

**3.** In AWS, which resource is used to control inbound/outbound traffic at the instance level?
- A) Network ACL
- **B) Security Group** ✓
- C) Internet Gateway
- D) Route Table

**4.** What is the main benefit of using an IAM Role instead of an IAM User with access keys for an EC2 application?
- A) Roles allow more permissions than users
- B) Roles do not require MFA
- **C) Roles use temporary, automatically-rotated credentials with no persistent secret** ✓
- D) Roles can be used cross-account without any configuration

**5.** CSPM stands for:
- A) Cloud Service Provider Management
- **B) Cloud Security Posture Management** ✓
- C) Cloud System Protection Monitoring
- D) Continuous Security Posture Measurement

---

👉 **[Back to Notes](notes.md)** | **[Flashcards](flashcards.md)** | **[Next: AI & ML Security →](../06-ai-ml-security/notes.md)**
