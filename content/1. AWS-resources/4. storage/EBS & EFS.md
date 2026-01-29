![[Pasted image 20221101204757.png]]
# Amazon Elastic Block Store (EBS) & Elastic File System (EFS)

> [!NOTE] What are EBS and EFS?
> **EBS** is a high-performance **block storage** service designed for use with [[EC2]] instances. It's like a network-attached hard drive for a single computer.
> **EFS** is a scalable, fully managed **file storage** service for use with AWS Cloud services and on-premises resources. It's like a network-attached shared drive (NAS) for many computers.

**Core Problem Solved:**
-   **EBS** provides persistent, high-performance, low-latency block storage for individual EC2 instances, suitable for boot volumes, databases, and applications requiring raw block-level access.
-   **EFS** provides a simple, scalable, shared file system for applications that need concurrent access from multiple EC2 instances or other AWS services, ideal for content management, web serving, and shared code repositories.

---

## I. Amazon Elastic Block Store (EBS)

EBS provides persistent block-level storage volumes for use with EC2 instances.

### Key Characteristics
-   **AZ-Locked:** An EBS volume is tied to a specific Availability Zone. It can only be attached to an EC2 instance in that same AZ.
-   **One-to-One Attachment (Mostly):** A standard EBS volume can only be attached to a single EC2 instance at a time.
    -   **Multi-Attach:** A specific type of `io1`/`io2` volume can be attached to multiple Nitro-based instances in the same AZ, but this requires a clustered file system.
-   **Persistence:** Data on an EBS volume persists independently of the life of an EC2 instance.
-   **Snapshots:** You can create point-in-time snapshots of EBS volumes, which are stored in S3. These are incremental and can be used for backup and disaster recovery.

### EBS Volume Types

| Category | Volume Type | Description | Use Case | Boot Volume? |
| :--- | :--- | :--- | :--- | :--- |
| **SSD-Backed** | **General Purpose (gp3, gp2)** | Balances price and performance for a wide variety of transactional workloads. `gp3` is the latest generation, offering better performance and cost savings. | System boot volumes, virtual desktops, dev/test environments. | **Yes** |
| | **Provisioned IOPS (io2 Block Express, io1)** | Highest-performance SSD volume for mission-critical, low-latency, or high-throughput workloads. | Large relational or NoSQL databases (e.g., Oracle, [[DynamoDB]] alternative). | **Yes** |
| **HDD-Backed** | **Throughput Optimized (st1)** | Low-cost HDD volume designed for frequently accessed, throughput-intensive workloads with large, sequential I/O. | Big data, data warehousing, log processing. | No |
| | **Cold HDD (sc1)** | Lowest-cost HDD volume designed for less frequently accessed workloads. | Colder data storage, backups, file servers. | No |

![[Pasted image 20250724091458.png]]

### EBS Encryption
-   EBS volumes can be encrypted at rest using AWS KMS.
-   Data in flight between the instance and the volume is also encrypted.
-   Snapshots created from encrypted volumes are automatically encrypted.
-   There is minimal impact on performance.

---

## II. Amazon Elastic File System (EFS)

EFS is a managed NFS (Network File System) that can be mounted on many EC2 instances simultaneously.

### Key Characteristics
-   **Multi-AZ Access:** EFS is a regional service. It can be accessed concurrently by thousands of instances across multiple AZs within a region.
-   **Scalability:** Automatically scales from gigabytes to petabytes of data without needing to provision storage.
-   **Pay-per-use:** You are billed only for the storage space you use.
-   **POSIX Permissions:** Uses standard file-level permissions (e.g., `chmod`). Access is controlled via security groups and IAM policies.
-   **Compatibility:** Primarily for **Linux-based** instances. For Windows, use [[FSx]] for Windows File Server.

### EFS Storage Classes & Performance Modes

-   **Storage Classes:**
    -   **EFS Standard:** For frequently accessed files.
    -   **EFS Infrequent Access (IA):** A cost-optimized tier for files accessed less frequently. EFS Lifecycle Management automatically moves files to EFS IA based on your policy.
-   **Performance Modes:**
    -   **General Purpose (Default):** Ideal for latency-sensitive use cases like web serving or content management.
    -   **Max I/O:** Optimized for applications that can scale to high levels of aggregate throughput and IOPS, like big data analytics and media processing.

![[Pasted image 20250724091533.png]]



1. Elastic File System (EFS) is a managed network storage.
    
2. **It can applied to multiple EC2 instances across AZs.**
    
3. Highly available, scalable and expensive (3x of GP2) but pay per use
    
4. It uses standard NFSv4.1 protocol.
    
5. CANNOT be mounted on Windows instances.
    
6. Used in web apps, CMS etc.
    
7. **Encryption at rest using KMS and in-flight with HTTPS**. No effect on throughput.
    
8. POSIX file system that has a standard file API.
    
9. File system scales automatically, pay per use so no capacity planning.
    
10. You can control who can administer your file system using IAM. You can control access to files and directories with **POSIX-compliant user and group-level permissions**. POSIX permissions allows you to restrict access from hosts by user and group. EFS Security Groups act as a firewall, and the rules you add define the traffic flow.
    
11. Scale
    
    1. Can support 1000s of concurrent NFS clients, 10GB/s throughput.
    2. Can automatically grow to petabyte-scale file system.
12. Performance mode (set at EFS creation time)
    
    1. **General purpose (default): For latency-sensitive use cases**
    2. **Max IO: Higher latency and throughput, highly parallel (big data, media processing)**
13. Storage Tiers
    
    1. **Standard:** For frequently accessed files
    2. **Infrequent Access (EFS-IA):** Cheap to store but pay-per-retrieval


Amazon EFS is designed for shared file systems in the cloud, and while it supports NFS and lifecycle management, it is not cost-optimal for hybrid setups where on-prem NFS compatibility is required. Additionally, One Zone-IA stores data in a single Availability Zone, making it less resilient. This solution also assumes a full data migration and reconfiguration of the applications, increasing complexity and operational overhead


You can connect to Amazon EFS file systems from EC2 instances in other AWS regions using an inter-region VPC peering connection, and from on-premises servers using an AWS VPN connection.

EFS TYPE STORAGE

**Max I/O**

How Amazon EFS Works: 

![](https://d1.awsstatic.com/product-page-diagram_Amazon-EFS-Feb%202021.1936d75b4b5b81b192aada931a1170054e7c196c.png)

 via - [https://aws.amazon.com/efs/](https://aws.amazon.com/efs/)

Max I/O performance mode is used to scale to higher levels of aggregate throughput and operations per second. This scaling is done with a tradeoff of slightly higher latencies for file metadata operations. Highly parallelized applications and workloads, such as big data analysis, media processing, and genomic analysis, can benefit from this mode.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q64-i1.jpg)

 via - [https://docs.aws.amazon.com/efs/latest/ug/performance.html](https://docs.aws.amazon.com/efs/latest/ug/performance.html)


**General Purpose** - General Purpose performance mode is ideal for latency-sensitive use cases, like web serving environments, content management systems, home directories, and general file serving. If you don't choose a performance mode when you create your file system, Amazon EFS selects the General Purpose mode for you by default.


---

## III. EBS vs. EFS: Head-to-Head Comparison

| Feature | Amazon EBS | Amazon EFS |
| :--- | :--- | :--- |
| **Storage Type** | **Block** Storage (like a raw hard drive) | **File** Storage (like a shared network drive) |
| **Access** | One instance in one AZ (with exceptions) | Thousands of instances across multiple AZs |
| **Protocol** | N/A (OS-level block device) | NFSv4.1 |
| **Primary Use Case** | Boot volumes, databases, single-instance storage | Shared content, web serving, data science notebooks |
| **Performance** | Lower latency, high IOPS (especially `io2`) | Higher latency, high throughput (especially `Max I/O`) |
| **OS Support** | Windows & Linux | **Linux Only** |
| **Billing** | Provisioned capacity (GBs and IOPS) | Pay for what you use (storage consumed) |


| AWS Service                     | Protocol(s) Supported | Primary Use                                           |
| ------------------------------- | --------------------- | ----------------------------------------------------- |
| **Amazon EFS**                  | NFSv4                 | Shared file system for Linux workloads                |
| **FSx for Windows File Server** | SMB                   | Windows file sharing and Active Directory integration |
| **FSx for NetApp ONTAP**        | NFS, SMB              | Hybrid cloud, enterprise multiprotocol file shares    |
| **FSx for OpenZFS**             | NFS                   | High-performance Linux workloads                      |
| **AWS DataSync**                | NFS, SMB              | Data migration and replication                        |
| **Amazon EC2**                  | NFS/SMB (manual)      | Custom NFS or SMB server setups                       |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **EBS:** Use Amazon Data Lifecycle Manager (DLM) to automate the creation, retention, and deletion of EBS snapshots.
-   **EFS:** As a fully managed service, EFS reduces operational overhead. Monitor with CloudWatch to track throughput and storage.

### 2. Security
-   **Both:** Encrypt data at rest and in flight using AWS KMS. Use security groups to control network access.
-   **EFS:** Use IAM policies and EFS Access Points to enforce application-specific permissions, providing more granular control than just POSIX permissions. + EFS Security Groups act as a firewall, and the rules you add define the traffic flow.

### 3. Reliability
-   **EBS:** Replicated within its AZ. For higher durability, use snapshots for backup and restore to another AZ. For high availability, consider RAID 1 configurations or application-level replication.
-   **EFS:** Designed for 99.999999999% (11 nines) of durability and is stored redundantly across multiple AZs. Use AWS Backup for centralized backup management.

### 4. Performance Efficiency
-   **EBS:** Choose the right volume type for your workload (`gp3` for general use, `io2` for databases). Use EBS-optimized instances.
-   **EFS:** Choose the right performance mode (`General Purpose` vs. `Max I/O`). Use Provisioned Throughput if your application needs higher throughput than what you get with the default Bursting Throughput mode.

### 5. Cost Optimization
-   **EBS:** Use `gp3` over `gp2` to provision performance and capacity separately. Delete unattached EBS volumes and old snapshots.
-   **EFS:** Use EFS Lifecycle Management to automatically move infrequently accessed files to the lower-cost EFS IA storage class.
