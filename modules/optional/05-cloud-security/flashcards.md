# 🃏 Cloud Security Flashcards

---

**Q1:** What are the five essential characteristics of cloud computing (NIST definition)?
> **A:** (1) On-demand self-service, (2) Broad network access, (3) Resource pooling (multi-tenancy), (4) Rapid elasticity (scale up/down quickly), (5) Measured service (pay per use). These distinguish cloud from traditional hosted services.

---

**Q2:** What is the Shared Responsibility Model and why is it critical to understand?
> **A:** The Shared Responsibility Model defines which security tasks are the cloud provider's responsibility and which are the customer's. The split depends on the service model: the provider always secures the physical hardware/datacentre; the customer is always responsible for data and user access management. Misunderstanding this model leads to security gaps — organisations assuming the provider covers something that is actually their responsibility.

---

**Q3:** In a SaaS deployment, what is the customer responsible for?
> **A:** In SaaS, the provider manages everything from hardware to the application. The customer is responsible for: **user account management** (who has access, strong passwords, MFA), **data** entered into the service (what you put in), **access configuration** within the application (sharing settings, permissions), and **device security** used to access the service.

---

**Q4:** What is a VPC and why is it important for cloud security?
> **A:** A **Virtual Private Cloud** is a logically isolated network environment within the public cloud. It provides network isolation so your resources don't communicate with other customers' resources by default. Security components include subnets (public/private), security groups (instance-level firewalls), network ACLs (subnet-level), and gateways. VPC design is fundamental to cloud network security — it implements network segmentation principles in cloud environments.

---

**Q5:** What is IAM least privilege in cloud environments and how is it commonly violated?
> **A:** Least privilege in cloud IAM means granting only the specific API permissions needed for each user, service, or role — nothing more. Commonly violated by: using wildcard permissions (`Action: "*"`, `Resource: "*"`), assigning AdministratorAccess to all developers, using root/global admin accounts for daily tasks, or giving services broad permissions for convenience. The fix: write specific IAM policies; regularly review and remove excess permissions (IAM access advisor tools help).

---

**Q6:** What is a misconfigured cloud storage bucket and why is it so dangerous?
> **A:** Cloud object storage (AWS S3, Azure Blob, GCP Cloud Storage) is misconfigured when set to **public access** instead of private, meaning anyone on the internet can download the files without authentication. Dangerous because: cloud storage often contains sensitive data (databases, application configs, secrets, personal data); it's easily discovered by automated scanners; the data can be exfiltrated silently with no alerts. Many major breaches were caused by this simple misconfiguration.

---

**Q7:** What is CSPM and what does it do?
> **A:** **Cloud Security Posture Management** — tools that continuously scan cloud environments for security misconfigurations and compliance violations. They check: Are S3 buckets public? Are security groups allowing unrestricted access? Is MFA enabled? Is logging turned on? Is encryption enabled? They provide a dashboard of risks, prioritised by severity, helping security teams find and fix misconfigurations before attackers exploit them.

---

**Q8:** What is the difference between provider-managed encryption and customer-managed keys in cloud storage?
> **A:** **Provider-managed encryption** — the cloud provider generates, stores, and manages encryption keys. Convenient but the provider can theoretically decrypt your data; law enforcement orders to the provider could expose data. **Customer-managed keys (CMK)** — you control the encryption keys through a Key Management Service (KMS). You can revoke access by deleting/disabling the key, providing stronger control. Most compliance frameworks (GDPR, FedRAMP) recommend or require CMK for sensitive data.

---

**Q9:** What is an EC2 Instance Metadata Service (IMDS) attack and how is it mitigated?
> **A:** When an EC2 instance has an SSRF vulnerability, an attacker can use it to call the internal metadata endpoint (`http://169.254.169.254/latest/meta-data/iam/security-credentials/`) and retrieve the IAM role's temporary credentials — gaining AWS access with that role's permissions. Mitigation: **Use IMDSv2** — which requires a session token (obtained by a PUT request first), making SSRF exploitation much harder. Also apply least privilege to instance IAM roles to limit blast radius.

---

**Q10:** What is the difference between a Security Group and a Network ACL in AWS?
> **A:** **Security Groups** are stateful virtual firewalls attached to individual instances — they track connection state (if outbound is allowed, the return inbound traffic is automatically allowed). **Network ACLs** are stateless firewalls applied at the subnet level — each direction must be explicitly permitted, and return traffic needs its own rule. Security Groups are the primary tool; NACLs provide an additional subnet-level layer. Together they provide defence in depth for cloud network security.

---

**Q11:** What does data residency mean in cloud security and why does it matter under GDPR?
> **A:** **Data residency** refers to the geographic location where data is physically stored or processed. Under GDPR, personal data of EU/UK residents can only be transferred to countries outside the EU/EEA if adequate protections are in place (adequacy decision, Standard Contractual Clauses, or Binding Corporate Rules). If you use a cloud service and data is replicated to US datacentres without an adequate transfer mechanism, you may be in breach of GDPR. Cloud providers offer region selection to control data location.

---

**Q12:** What is SOC 2 Type II and why do cloud customers care about it?
> **A:** **SOC 2 Type II** (System and Organisation Controls) is an attestation report by an independent auditor confirming that a cloud service provider's security controls (covering security, availability, processing integrity, confidentiality, privacy) were operating effectively over a period of time (typically 6-12 months). Cloud customers care because they can't audit provider infrastructure themselves — the SOC 2 report provides evidence of the provider's security practices. Enterprise procurement often requires a current SOC 2 Type II report from SaaS vendors.

---

*Total: 12 flashcards*

👉 **[Exam Practice](exam-practice.md)** | **[Back to Notes](notes.md)**
