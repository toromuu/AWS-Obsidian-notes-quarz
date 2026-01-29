
![[Pasted image 20250722144412.png]]

![[Pasted image 20250722182914.png]]
---

## 🧑‍💻 **1. IAM Users**

- **What**: A permanent identity created for a **human** (e.g., `diego@hp.com`) with long-term credentials.
    
- **Credentials**:
    
    - Username + password (for AWS Console)
        
    - Access key + secret key (for CLI/SDK)
        
- **Use case**: Not recommended for most use. Used in small setups or legacy systems.
    
- **Security concern**: Long-term credentials are risky.
    

> ✅ **Best Practice**: Avoid IAM users; use roles or federated identities.

---

## 👥 **2. IAM Groups**

- **What**: A **collection of IAM users** with shared permissions.
    
- **Purpose**: Attach the same policies to many users efficiently.
    
- **Use case**: Simplifies user management when IAM users are used.
    

> 🔁 Groups are just a **permissions management tool** — no credentials, no direct login.

---

## 🛡️ **3. IAM Roles**

- **What**: A **temporary identity** you can **assume** to perform actions in AWS.
    
- **Credentials**: No long-term credentials; uses **temporary security credentials via STS**.
    
- **Use case**:
    
    - Federated users (SSO/AD)
        
    - Cross-account access
        
    - Applications assuming permissions (EC2, Lambda, etc.)
        
    - Third-party identity providers (OIDC/SAML)
        

> ✅ Preferred over IAM users due to **temporary credentials** and **least privilege control**.

---

## 🌐 **4. Federated Roles**

- **What**: IAM roles assumed by **external identities** (e.g., SSO, Azure AD, Google, corporate IdP).
    
- **How**: AWS STS issues **temporary credentials** when users log in via SAML or OIDC federation.
    
- **Use case**: Human users log in via **IAM Identity Center (SSO)** or external IdP.
    

> ✅ Federated roles **replace IAM users** in most enterprise setups.

---

## 🤖 **5. Service Roles**

- **What**: IAM roles that are **assumed by AWS services** **on your behalf**.
    
- **Purpose**: Give services like **EC2, Lambda, ECS, SageMaker, etc.** permissions to perform actions.
    
- **Example**:
    
    - EC2 instance needs to access S3 → **attach a role to EC2**
        
    - Lambda function writes to DynamoDB → **Lambda assumes the role**
        

> ✅ Attach service roles to your AWS resources for secure, fine-grained access control.

---


## ✅ Quick Comparison Table

|Feature|IAM User|Group|Role|Federated Role|Service Role|
|---|---|---|---|---|---|
|Human identity|✅|❌|✅|✅|❌|
|Machine identity|❌|❌|✅|❌|✅|
|Long-term credentials|✅|❌|❌|❌|❌|
|Temporary credentials|❌|❌|✅|✅|✅|
|Managed by external IdP|❌|❌|❌|✅|❌|
|Use case|Legacy users|Policy grouping|Temporary access|Federated users|AWS services|
|Best practice|❌ Avoid|✅ Useful if using users|✅ Recommended|✅ Recommended|✅ Required|

---

## 🧠 Key Takeaways for the SAA-C03 Exam

- Use **IAM Identity Center + roles** for human access.
    
- Use **service roles** for AWS services.
    
- Avoid **IAM users**, especially with access keys.
    
- Use **STS and federated roles** for cross-account and external access.
    
- IAM groups are useful for **policy management** only — not access.
    

---

Let me know if you’d like diagrams or mock questions based on this — it’s a high-yield topic for the exam!



## II. IAM Security Tools

### IAM Credentials Report (account-level)
- Report of all  Accounts Users and credential status (pw, accesskeys, mfa etc)

### IAM Access Advisor (user-level)
- target a single user or resource and get the info of all service permissions and when that service was lastly accessed
- can be used to revise policies and roles



