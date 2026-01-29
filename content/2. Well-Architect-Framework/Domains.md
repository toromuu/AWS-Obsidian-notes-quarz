
## **Domain 1: Design Secure Architectures (30%)**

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

---

## **Domain 2: Design Resilient Architectures (26%)**

This domain emphasizes designing highly available and fault-tolerant systems.

### **Key Topics:**

1. **High Availability**:
    
    - Use **Auto Scaling Groups** and **Elastic Load Balancers** for failover and scaling.
    - Deploy across multiple **Availability Zones (AZs)** and **Regions**.
2. **Disaster Recovery (DR)**:
    
    - Strategies: Backup and restore, pilot light, warm standby, and multi-site.
    - Use **Route 53** for DNS failover.
3. **Storage Resilience**:
    
    - Leverage **S3 versioning** and **replication** (cross-region or same-region).
    - Use **EFS** for shared storage and **RDS Multi-AZ** for database resilience.
4. **Stateless Design**:
    
    - Use **Elasticache** or **DynamoDB** for session state management.
    - Ensure services can recover without reliance on local data.

---

## **Domain 3: Design High-Performing Architectures (24%)**

This domain evaluates your ability to build systems that perform well under load.

### **Key Topics:**

1. **Compute Performance**:
    
    - Choose appropriate **EC2 instance types** (e.g., compute-optimized, memory-optimized).
    - Use **Lambda** for serverless performance.
2. **Storage Performance**:
    
    - Optimize **EBS volumes** (GP3, IO1 for performance needs).
    - Use **S3 Transfer Acceleration** for faster uploads globally.
    - Consider **EFS throughput modes** for shared storage.
3. **Database Optimization**:
    
    - Select between relational (**RDS**) and non-relational (**DynamoDB**).
    - Use read replicas, caching (**Elasticache**), and query optimization.
4. **Networking Optimization**:
    
    - Implement **CloudFront** for content delivery.
    - Use **VPC endpoints** to reduce latency for S3 or DynamoDB access.
    - Leverage **Global Accelerator** for low-latency routing.

---

## **Domain 4: Design Cost-Optimized Architectures (20%)**

This domain is about minimizing costs while meeting system requirements.

### **Key Topics:**

1. **Compute Cost Optimization**:
    
    - Use **Spot Instances**, **Savings Plans**, or **Reserved Instances**.
    - Right-size EC2 instances and leverage **Auto Scaling**.
2. **Storage Cost Optimization**:
    
    - Optimize **S3 storage classes** (e.g., Glacier, Intelligent-Tiering).
    - Clean up unused **EBS volumes** and snapshots.
    - Use lifecycle policies to archive or delete old data.
3. **Database Cost Efficiency**:
    
    - Choose the right database: **Aurora Serverless**, DynamoDB on-demand.
    - Optimize RDS costs by turning on **storage auto-scaling** or using smaller instances.
4. **Monitoring and Budgeting**:
    
    - Set up **AWS Budgets** and **Cost Explorer**.
    - Analyze usage with **AWS Trusted Advisor** and optimize accordingly.

---

### **Summary Table**:

|**Domain**|**Focus Area**|**Weight**|
|---|---|---|
|**1. Design Secure Architectures**|Access control, encryption, compliance, monitoring.|30%|
|**2. Design Resilient Architectures**|High availability, fault tolerance, disaster recovery.|26%|
|**3. Design High-Performing Architectures**|Compute, storage, database, and networking performance.|24%|
|**4. Design Cost-Optimized Architectures**|Cost control in compute, storage, databases, and monitoring.|20%|

---

Would you like deeper insights into any specific domain, or do you need resources to practice specific topics? 😊