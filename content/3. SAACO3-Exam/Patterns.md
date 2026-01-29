
# AWS SAA-C03 Exam Pattern Cheat Sheet

## 🔍 Key Question Pattern Recognition

### **Networking & Security Patterns**





#### **Private Communication Keywords → Solutions**

- **"must not traverse the public Internet"** → **Interface VPC Endpoint (AWS PrivateLink)**
- **"private connectivity between VPCs"** → **VPC Peering** or **Transit Gateway**
- **"on-premises to VPC privately"** → **AWS Direct Connect** or **Site-to-Site VPN**
- **"access S3 privately"** → **Gateway VPC Endpoint** (for S3/DynamoDB)

allow the application to access service endpoints in the same region” =  Use AWS PrivateLink.

#### **Security Keywords → Solutions**

- **"encrypt data at rest"** → **KMS encryption** (S3, EBS, RDS)
- **"encrypt data in transit"** → **TLS/SSL certificates** (ACM, ELB)
- **"least privilege access"** → **IAM roles** with specific policies
- **"temporary credentials"** → **STS AssumeRole**
- **"cross-account access"** → **IAM roles** (not IAM users)

### **Storage Patterns**

#### **S3 Storage Class Selection**

- **"frequently accessed"** → **S3 Standard**
- **"infrequently accessed, immediate retrieval"** → **S3 Standard-IA**
- **"archive, retrieval in minutes"** → **S3 Glacier Instant Retrieval**
- **"archive, retrieval in hours"** → **S3 Glacier Flexible Retrieval**
- **"long-term archive, rarely accessed"** → **S3 Glacier Deep Archive**
- **"unknown access patterns"** → **S3 Intelligent-Tiering**

#### **Storage Keywords → Solutions**

- **"shared file system"** → **Amazon EFS** (Linux) or **Amazon FSx** (Windows)
- **"high IOPS, low latency"** → **EBS Provisioned IOPS SSD (io1/io2)**
- **"backup and archive"** → **AWS Backup** or **S3 Glacier**
- **"data migration"** → **AWS DataSync**, **Storage Gateway**, or **Snow Family**

### **Database Patterns**

#### **Database Type Selection**

- **"relational database, MySQL/PostgreSQL"** → **Amazon RDS**
- **"NoSQL, key-value"** → **Amazon DynamoDB**
- **"data warehouse, analytics"** → **Amazon Redshift**
- **"in-memory caching"** → **Amazon ElastiCache** (Redis/Memcached)
- **"graph database"** → **Amazon Neptune**
- **"time-series data"** → **Amazon Timestream**

#### **Database Keywords → Solutions**

- **"high availability across AZs"** → **RDS Multi-AZ deployment**
- **"read replicas for performance"** → **RDS Read Replicas**
- **"serverless database"** → **Aurora Serverless** or **DynamoDB**
- **"automated backups"** → **RDS automated backups** with **point-in-time recovery**

The database is expected to undergo frequent schema changes throughout the voting period. --> dynamodb

The key phrases in the scenario are “big data processing frameworks” and “various business intelligence tools and standard SQL queries” to analyze the data. To leverage big data processing frameworks, you need to use Amazon EMR. The cluster will perform data transformations (ETL) and load the processed data into Amazon Redshift for analytic and business intelligence applications.
Create an Amazon EMR cluster and store the processed data in Amazon Redshift.


### **Compute Patterns**

#### **EC2 Instance Types**

- **"CPU intensive"** → **C5/C6i instances**
- **"memory intensive"** → **R5/R6i instances**
- **"storage optimized"** → **I3/I4i instances**
- **"burstable performance"** → **T3/T4g instances**
- **"GPU workloads"** → **P3/P4 instances**

#### **Scaling Keywords → Solutions**

- **"predictable traffic patterns"** → **Scheduled Scaling**
- **"unpredictable traffic"** → **Target Tracking Scaling**
- **"quick scaling response"** → **Step Scaling**
- **"cost optimization"** → **Spot Instances** with **Auto Scaling**

### **Application Architecture Patterns**

#### **Decoupling Keywords → Solutions**

- **"decouple components"** → **Amazon SQS**
- **"pub/sub messaging"** → **Amazon SNS**
- **"event-driven architecture"** → **Amazon EventBridge**
- **"workflow orchestration"** → **AWS Step Functions**
- **"API management"** → **Amazon API Gateway**

#### **Serverless Keywords → Solutions**

- **"event-driven processing"** → **AWS Lambda**
- **"serverless containers"** → **AWS Fargate**
- **"serverless API"** → **API Gateway + Lambda**
- **"serverless database"** → **DynamoDB** or **Aurora Serverless**

### **Monitoring & Operations Patterns**

#### **Monitoring Keywords → Solutions**

- **"application performance monitoring"** → **AWS X-Ray**
- **"infrastructure monitoring"** → **Amazon CloudWatch**
- **"log aggregation"** → **CloudWatch Logs**
- **"distributed tracing"** → **AWS X-Ray**
- **"cost monitoring"** → **AWS Cost Explorer** + **Budgets**

### **Migration Patterns**

#### **Migration Keywords → Solutions**

- **"large-scale data transfer"** → **AWS Snow Family** (Snowball, Snowmobile)
- **"database migration"** → **AWS Database Migration Service (DMS)**
- **"application migration"** → **AWS Application Migration Service**
- **"ongoing data sync"** → **AWS DataSync**

## 🏗️ Architecture Decision Frameworks

### **High Availability Framework**

1. **Multi-AZ deployment** for databases and critical services
2. **Auto Scaling Groups** across multiple AZs
3. **Application Load Balancer** for traffic distribution
4. **Route 53** health checks for DNS failover

### **Cost Optimization Framework**

1. **Reserved Instances** for predictable workloads
2. **Spot Instances** for fault-tolerant workloads
3. **S3 Lifecycle policies** for data archiving
4. **Right-sizing** instances based on CloudWatch metrics

### **Security Framework**

1. **IAM roles** instead of IAM users for applications
2. **Least privilege principle** for all permissions
3. **VPC security groups** as virtual firewalls
4. **KMS encryption** for data at rest and in transit

## 🚨 Common Exam Traps & Solutions

### **Trap: Public vs Private Access**

- **Wrong**: NAT Gateway for private EC2 to access AWS services
- **Right**: VPC Endpoints for private access to AWS services

### **Trap: Storage Classes**

- **Wrong**: S3 Standard for archival data
- **Right**: S3 Glacier Deep Archive for long-term archival

### **Trap: Database Scaling**

- **Wrong**: Vertical scaling for read-heavy workloads
- **Right**: Read replicas for read scaling

### **Trap: Security Groups vs NACLs**

- **Security Groups**: Stateful, instance-level, allow rules only
- **NACLs**: Stateless, subnet-level, allow and deny rules

## 💡 Key Service Combinations

### **Web Application Stack**

- **CloudFront** → **ALB** → **EC2/ECS** → **RDS/DynamoDB**

### **Serverless Stack**

- **CloudFront** → **API Gateway** → **Lambda** → **DynamoDB**

### **Data Analytics Stack**

- **Kinesis Data Streams** → **Kinesis Data Firehose** → **S3** → **Athena/Redshift**

### **Disaster Recovery Stack**

- **Primary Region** → **Cross-Region Replication** → **Secondary Region**

## 📊 Performance Optimization Patterns

### **Caching Strategy**

1. **CloudFront** for static content (global edge locations)
2. **ElastiCache** for database query results
3. **DAX** for DynamoDB acceleration
4. **API Gateway caching** for API responses

### **Database Performance**

1. **Connection pooling** with RDS Proxy
2. **Read replicas** for read-heavy workloads
3. **DynamoDB Global Tables** for global applications
4. **Aurora Global Database** for global read access

## 🔧 Troubleshooting Patterns

### **Connectivity Issues**

- **Security Group rules** (most common cause)
- **NACL rules** (subnet-level blocking)
- **Route table** configurations
- **IGW/NAT Gateway** setup

### **Performance Issues**

- **CloudWatch metrics** for resource utilization
- **X-Ray tracing** for application bottlenecks
- **VPC Flow Logs** for network analysis
- **ELB access logs** for request patterns

---

## 🎯 Exam Success Tips

1. **Read the question twice** - identify key requirements
2. **Eliminate wrong answers** using process of elimination
3. **Look for cost-effective solutions** when multiple options work
4. **Consider operational complexity** - simpler is often better
5. **Think about scalability** and future growth
6. **Security should be built-in**, not bolted-on
7. **High availability** often requires Multi-AZ deployments
8. **Performance optimization** usually involves caching strategies