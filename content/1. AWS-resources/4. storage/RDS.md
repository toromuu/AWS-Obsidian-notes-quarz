![[Pasted image 20221101124548.png]]
# Amazon Relational Database Service (RDS)

> [!NOTE] What is RDS?
> Amazon RDS is a managed service that makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while automating time-consuming administration tasks such as hardware provisioning, database setup, patching, and backups.

**Core Problem Solved:** RDS removes the undifferentiated heavy lifting of managing a relational database, allowing developers and architects to focus on their application instead of on database administration. It's designed for Online Transaction Processing (OLTP) workloads.

---

## I. Supported Database Engines

RDS supports several popular relational database engines:
-   **MySQL**
-   **PostgreSQL**
-   **MariaDB**
-   **Microsoft SQL Server**
-   **Oracle**
-   **Amazon Aurora** (While part of the RDS family, [[Aurora]] has a unique cloud-native architecture and is often considered separately).

---

## II. Key Features for High Availability & Scaling

### 1. Multi-AZ Deployments
-   **What it is:** A high-availability feature where RDS creates a **standby** replica of your primary database in a **different Availability Zone**.
-   **How it works:** Data is **synchronously** replicated from the primary to the standby instance.
-   **Failover:** If the primary instance fails, RDS automatically fails over to the standby instance, typically in 1-2 minutes. The application connects to the same database endpoint, which RDS repoints to the new primary.
-   **Purpose:** **Disaster Recovery (DR) and High Availability.**
-   > [!IMPORTANT]
    > The standby instance in a Multi-AZ deployment **cannot** be used to serve read traffic. Its sole purpose is to be a passive backup.


When you provision a Multi-AZ DB Instance, Amazon RDS automatically creates a primary DB Instance and synchronously replicates the data to a standby instance in a different Availability Zone (AZ). Multi-AZ spans at least two Availability Zones (AZs) within a single region.

Amazon RDS Read Replicas provide enhanced performance and durability for RDS database (DB) instances. They make it easy to elastically scale out beyond the capacity constraints of a single DB instance for read-heavy database workloads. For the MySQL, MariaDB, PostgreSQL, Oracle, and SQL Server database engines, Amazon RDS creates a second DB instance using a snapshot of the source DB instance. It then uses the engines' native asynchronous replication to update the read replica whenever there is a change to the source DB instance.

Amazon RDS replicates all databases in the source DB instance. Read replicas can be within an Availability Zone (AZ), Cross-AZ, or Cross-Region.

![[RDS MultiAZ deployments vs read replicas.png]]
### 2. Read Replicas
-   **What it is:** A feature for scaling read-heavy workloads. RDS creates one or more read-only copies of your primary database.
-   **How it works:** Data is **asynchronously** replicated from the primary to the read replicas.
-   **Scaling:** Your application can direct all its read queries to the read replicas, reducing the load on the primary write instance.
-   **Details:**
    -   You can have up to **5 read replicas** for most engines (15 for Aurora).
    -   Each replica has its own unique DNS endpoint.
    -   Replicas can be in the same AZ, a different AZ, or even a **different region** (cross-region read replicas).
    -   You can promote a read replica to become its own standalone primary database.
-   **Purpose:** **Performance and Read Scaling.**

![[Pasted image 20250724094243.png]]



Amazon RDS Read Replicas provide enhanced performance and durability for RDS database (DB) instances. They make it easy to elastically scale out beyond the capacity constraints of a single DB instance for read-heavy database workloads. Read replicas are meant to address scalability issues. You cannot use read replicas for improving availability

---

RDS CUSTOM FEATURE

![[Pasted image 20250725174035.png]]

**Leverage multi-AZ configuration of Amazon RDS Custom for Oracle that allows the Database Administrator (DBA) to access and customize the database environment and the underlying operating system**

Amazon RDS is a managed service that makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while managing time-consuming database administration tasks. Amazon RDS can automatically back up your database and keep your database software up to date with the latest version. However, RDS does not allow you to access the host OS of the database.

For the given use-case, you need to use Amazon RDS Custom for Oracle as it allows you to access and customize your database server host and operating system, for example by applying special patches and changing the database software settings to support third-party applications that require privileged access. Amazon RDS Custom for Oracle facilitates these functionalities with minimum infrastructure maintenance effort. You need to set up the RDS Custom for Oracle in multi-AZ configuration for high availability.

Amazon RDS Custom for Oracle: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q3-i1.jpg)

 via - [https://aws.amazon.com/blogs/aws/amazon-rds-custom-for-oracle-new-control-capabilities-in-database-environment/](https://aws.amazon.com/blogs/aws/amazon-rds-custom-for-oracle-new-control-capabilities-in-database-environment/)


FAILOVER FEATURE

Amazon RDS Multi-AZ deployments provide enhanced availability and durability for Database (DB) Instances, making them a natural fit for production database workloads. For this scenario, **enabling Multi-AZ failover** is the correct answer. When you provision a Multi-AZ DB Instance, Amazon RDS automatically creates a primary DB Instance and synchronously replicates the data to a standby instance in a different Availability Zone (AZ). Each AZ runs on its own physically distinct, independent infrastructure, and is engineered to be highly reliable.

![](https://media.tutorialsdojo.com/con-multi-AZ.png)

In case of an infrastructure failure, Amazon RDS performs an automatic failover to the standby (or to a read replica in the case of Amazon Aurora), so that you can resume database operations as soon as the failover is complete.


## III. Backups & Security

### Backups
-   **Automated Backups:**
    -   Enabled by default. RDS performs a full daily snapshot and captures transaction logs throughout the day.
    -   This allows for **Point-In-Time Recovery (PITR)** down to a second within your retention period (1-35 days).
-   **Manual Snapshots:**
    -   User-initiated backups that are stored in S3.
    -   They persist even if you delete the RDS instance.

### Security
-   **Encryption at Rest:** You can encrypt your RDS instances and snapshots using AWS KMS. Encryption must be enabled when the instance is created.
-   **Encryption in Flight:** Enforce SSL/TLS to secure data moving between your application and the database.
-   **Network Controls:** RDS instances are deployed in a VPC and access is controlled via **Security Groups**. They should almost always be placed in private subnets.
-   **Authentication:**
    -   **Native DB Authentication:** Standard username and password.
    -   **IAM Database Authentication:** Use IAM users and roles to authenticate to the database, which provides temporary, short-lived credentials. This avoids hardcoding passwords.

---

## IV. RDS Proxy

-   **What it is:** A fully managed, highly available database proxy that sits between your application and your RDS database.
-   **Core Functions:**
    1.  **Connection Pooling:** Efficiently manages and shares database connections, which is crucial for applications (especially [[Lambda]] functions) that open and close connections frequently. This prevents exhausting database connection limits.
    2.  **Improved Failover:** Makes failovers more transparent to the application. The proxy can maintain connections during a failover, reducing downtime from minutes to seconds.
    3.  **Enhanced Security:** Can enforce IAM authentication and store secrets securely in [[Secrets Manager]].

---

AUTOSCALING

If your workload is unpredictable, you can enable storage autoscaling for an Amazon RDS DB instance. With storage autoscaling enabled, when Amazon RDS detects that you are running out of free database space it automatically scales up your storage. Amazon RDS starts a storage modification for an autoscaling-enabled DB instance when these factors apply:

Free available space is less than 10 percent of the allocated storage.

The low-storage condition lasts at least five minutes.

At least six hours have passed since the last storage modification.

The maximum storage threshold is the limit that you set for autoscaling the DB instance. You can't set the maximum storage threshold for autoscaling-enabled instances to a value greater than the maximum allocated storage.


## V. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** Automates patching, backups, and provisioning.
-   **Monitoring:** Use **RDS Enhanced Monitoring** to get detailed, OS-level metrics from your database instances, providing deeper insight than standard CloudWatch metrics.

### 2. Security
-   **Defense in Depth:** Place RDS in private subnets, use security groups, enable encryption at rest and in flight, and use IAM database authentication.

### 3. Reliability
-   **Multi-AZ:** The primary feature for achieving high availability and automated failover for DR.
-   **Automated Backups & PITR:** Provide robust protection against data loss or corruption.

### 4. Performance Efficiency
-   **Read Replicas:** The primary mechanism for scaling read-intensive workloads.
-   **Right-Sizing:** Choose the appropriate instance class and storage type (General Purpose SSD vs. Provisioned IOPS SSD) for your workload.
-   **RDS Proxy:** Improves performance for connection-heavy applications.

### 5. Cost Optimization
-   **Reserved Instances:** Purchase Reserved Instances for steady-state database workloads to receive a significant discount over on-demand pricing.
-   **Stop/Start:** You can stop database instances for up to 7 days to save costs in development or test environments. You still pay for storage.
-   **Aurora Serverless:** For intermittent or unpredictable workloads, consider [[Aurora]] Serverless to avoid paying for idle capacity.