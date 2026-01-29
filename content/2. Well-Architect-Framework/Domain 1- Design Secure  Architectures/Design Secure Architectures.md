- Implement the principle of least privilege and enforce separation of duties with appropriate authorization for each interaction with your AWS resources.

- Centralize identity management, and aim to eliminate reliance on long-term static credentials.

## **Domain 1: Design Secure Architectures (30%)**

This domain focuses on designing secure systems by following best practices in identity, monitoring, data protection, and incident preparedness. Includes the ability to protect information, systems and assets while delivering business values through risk assessment and mitigation strategies.

This domain focuses on securing applications and infrastructure in AWS.

### **Key Topics:**

1. **Secure Access to AWS Resources**:
    
    - **IAM**: Users, groups, roles, and policies.
    - Multi-Factor Authentication (MFA) and least privilege principles.
    - Cross-account access using roles.
2. **Application Security**:
    
    - Use **Security Groups** and **Network ACLs** for network-level security.
    - Leverage **AWS WAF** and **AWS Shield** for protection against web threats and DDoS attacks.
3. **Data Protection**:
    
    - Encrypt data at rest using **KMS** and **S3 bucket encryption**.
    - Encrypt data in transit using **SSL/TLS**.
    - Manage sensitive data securely with **Secrets Manager** or **Parameter Store**.
4. **Compliance and Monitoring**:
    
    - Track and audit activity using **CloudTrail** and **Config**.
    - Monitor resources using **CloudWatch** for unexpected behavior.
    
 5. **AWS services**
    1. IAM — IAM, STS, Orgs
    2. Detective controls — Config, CloudTrail, CloudWatch
    3. Infra — CloudFront, VPC, WAF, Shield, Inspector
    4. Data protection — KMS, S3, ELB
    5. Incident response — IAM, CloudFormation
    

---

### **Key Principles and Implementation Areas**

---

#### **1. Implement a Strong Identity Foundation**

- **Identity and Access Management (IAM)**:
    - Define fine-grained permissions using IAM policies and roles.
    - Apply the **principle of least privilege** to users, applications, and services.
    - Use **IAM roles** for cross-account access and service integration.
- **Multi-Factor Authentication (MFA)**:
    - Enforce MFA for root accounts and privileged users.
- **AWS Organizations**:
    - Centralize account management with service control policies (SCPs) to enforce identity boundaries.

#### **2. Enable Traceability**

Monitor, alert, and audit actions and changes to
your environment in real time.
Integrate log and metric collection with systems to
automatically investigate and take action.

- **Auditing and Monitoring**:
    - Use **AWS CloudTrail** to log API activity for all AWS accounts.
    - Enable **AWS Config** to track changes to resources and ensure compliance.
- **Centralized Logging**:
    - Aggregate logs using **Amazon CloudWatch Logs**, **S3**, or third-party solutions.
    - Use **AWS Security Hub** for a unified security view across services.
- **Resource Tagging**:
    - Implement tagging for traceability of resources and cost allocation.

---

#### **3. Apply Security at All Layers**

Apply a defense in depth approach with multiple
security controls.

Apply to all layers (for example, edge of network, VPC, load balancing, every instance and compute service, operating system, application, and code).


- **Network Security**:
    - Use **VPC security groups** and **Network ACLs** to control inbound/outbound traffic.
    - Employ **AWS WAF** and **AWS Shield** for application-level and DDoS protection.
- **Host and Endpoint Security**:
    - Enable **Amazon Inspector** for vulnerability assessments on EC2 instances.
    - Use **Systems Manager Session Manager** to manage instances securely without SSH.
- **Service Security**:
    - Configure service-specific security features, like S3 bucket policies or RDS security groups.

---

#### **4. Automate Security Best Practices**

Automated software-based security mechanisms improve your ability to securely scale more rapidly and cost-effectively.

Create secure architectures, including the implementation of controls that are defined and
managed as code in version-controlled templates.

- **Infrastructure as Code (IaC)**:
    - Use tools like **AWS CloudFormation** or **Terraform** to codify and automate resource security configurations.
- **Automated Remediation**:
    - Leverage **AWS Config Rules** to automatically enforce compliance.
    - Set up **Lambda** functions to remediate security incidents automatically.

---

#### **5. Protect Data in Transit and at Rest**

- **Data Encryption**:
    - Encrypt data at rest using **AWS KMS** for managed keys or customer-managed keys.
    - Use **S3 default encryption** and enforce bucket policies to require encryption.
- **Data in Transit**:
    - Use **SSL/TLS** to encrypt all communications between clients and AWS services.
    - Secure private network connections with **AWS Direct Connect** or **VPNs**.

---

#### **6. Keep People Away from Data**

- **Access Controls**:
    - Use **IAM Roles** and **AWS Secrets Manager** to avoid embedding credentials in code.
    - Implement **Session Manager** for secure instance management without manual SSH.
- **Data Access Policies**:
    - Use S3 **pre-signed URLs** or API Gateway for temporary access.
    - Restrict database access to application accounts instead of direct user access.

---

#### **7. Prepare for Security Events**

- **Incident Response Planning**:
    - Set up an **Incident Response Plan** using AWS services like **AWS Config**, **CloudTrail**, and **IAM Access Analyzer**.
- **Simulate Security Events**:
    - Conduct regular drills using **AWS Fault Injection Simulator** or simulated breaches.
    - Practice role assumption for incident response teams with **IAM** and cross-account access.
- **Backup and Recovery**:
    - Use **AWS Backup** for automated backups and recovery testing.
    - Store critical logs and backups in an isolated account.

---

### **Focus Areas for Exam Preparation**

- Ensure you understand how to implement these principles across key AWS services:
    - IAM, KMS, CloudTrail, Config, Security Hub, WAF, Shield, Secrets Manager, and Systems Manager.



