
**Definition**:  
Implement security controls at every layer of your AWS architecture to **reduce the impact of a single point of failure** or breach.

**Goal**:  
Don’t rely on just **one control** (like a firewall or IAM). Instead, **layer your defenses** so that if one fails, others still protect your system.

---

## 🧱 **Key Layers of Security**

|Layer|Examples|
|---|---|
|**Network layer**|VPC, subnets, **Security Groups**, **NACLs**, **VPC Flow Logs**|
|**Identity layer**|IAM roles/policies, **MFA**, **SCPs**, **attribute-based access**|
|**Application layer**|Code-level validation, **WAF**, **Shield**, **parameter validation**|
|**Instance/Container**|**Amazon Inspector**, patching, minimal OS, **SSM Session Manager**|
|**Data layer**|**Encryption at rest/in transit**, **KMS**, **access control**|
|**Monitoring layer**|**CloudTrail**, **Config**, **GuardDuty**, **Security Hub**|

---

## 🎯 Why All Layers?

> You don’t have to make it a “nightmare”—just be **intentional** about covering the layers relevant to your architecture.

It’s not about applying _everything_ everywhere, but about asking:

> “If this layer were compromised, would I have something else in place to reduce risk?”

---

## 🧠 For the Exam 

Focus on these concepts:

|Exam Focus|What You Should Know|
|---|---|
|**Security Groups vs NACLs**|SGs = instance-level, NACLs = subnet-level|
|**IAM vs SCPs**|IAM = user/resource policies, SCPs = org-wide guardrails|
|**GuardDuty + Inspector + Config**|Work together to **detect**, **assess**, and **enforce**|
|**Encryption**|Data at rest (KMS), in transit (TLS), and **S3 bucket policies**|
|**WAF and Shield**|Protect apps from web exploits and DDoS|

---

## ✅ Key Takeaway

> **Don’t rely on a single control. Implement the right controls in the right places.**

And yes—it’s layered, but **manageable with automation** and tools like:

- AWS Organizations + SCPs
    
- AWS Config Rules
    
- Security Hub for central visibility
    
- CloudFormation/Terraform for repeatability
    


![[Pasted image 20250721190451.png]]

