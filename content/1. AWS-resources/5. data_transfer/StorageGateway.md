![[Pasted image 20221031110419.png]]
# AWS Storage Gateway

> [!NOTE] What is AWS Storage Gateway?
> AWS Storage Gateway is a hybrid cloud storage service that gives you on-premises access to virtually unlimited cloud storage. It connects your on-premises applications to AWS storage services like [[S3]], [[EBS]], and Glacier, providing a seamless bridge between your data center and the AWS cloud.

**Core Problem Solved:** It allows organizations to leverage AWS storage for their on-premises applications without having to re-architect them. This is ideal for backup and archiving, disaster recovery, and providing low-latency access to cloud data for on-premises workloads.

---

## I. Types of Storage Gateways

Storage Gateway comes in three main types, each designed for a specific use case.

![[Pasted image 20250724092651.png]]

### 1. File Gateway
Provides a file-based interface (NFS/SMB) to data in Amazon [[S3]]. It's like a network file share for your S3 buckets.

-   **How it works:** On-premises servers mount the gateway as a standard file share. The gateway translates these file operations into S3 object requests.
-   **Caching:** The most recently used data is cached on the gateway for low-latency access.
-   **Use Cases:** On-premises data backup to S3, hybrid cloud workflows, and providing file-based access to S3 for legacy applications.
-   **Key Feature:** Supports S3 Object Lock, enabling Write-Once-Read-Many (WORM) storage.

![[Pasted image 20250724092707.png]]

USE CASE


A video analytics company runs data-intensive batch processing workloads that generate large log files and metadata daily. These files are currently stored in an on-premises NFS-based storage system located in the company's primary data center. However, the storage system is becoming increasingly difficult to scale and is unable to meet the company's growing storage demands. The IT team wants to migrate to a cloud-based storage solution that minimizes costs, retains NFS compatibility, and supports automated tiering of rarely accessed data to lower-cost storage. The team prefers to continue using existing NFS-based tools and protocols for compatibility with their current application stack.

Which solution will meet these requirements MOST cost-effectively?

**Deploy an AWS Storage Gateway File Gateway on premises. Configure it to present an NFS-compatible file share to the workloads. Store the uploaded files in Amazon S3, and use S3 Lifecycle policies to automatically transition infrequently accessed objects to lower-cost storage classes**

This is the most cost-effective and operationally seamless solution. File Gateway presents an NFS-compatible interface to on-premises applications, allowing the existing workloads to write to it as they would to a traditional NFS server. Behind the scenes, the data is stored in Amazon S3, allowing the company to leverage S3's virtually unlimited scalability. With S3 Lifecycle policies, files can be automatically transitioned to low-cost storage classes like S3 Standard-IA or Glacier, further optimizing costs over time. This approach requires minimal changes to applications and eliminates the scalability bottleneck.

How File Gateway Works: 

![](https://docs.aws.amazon.com/images/filegateway/latest/files3/images/file-gateway-concepts-diagram.png)

 via - [https://docs.aws.amazon.com/filegateway/latest/files3/file-gateway-concepts.html](https://docs.aws.amazon.com/filegateway/latest/files3/file-gateway-concepts.html)





### 2. Volume Gateway
Provides block storage volumes over the iSCSI protocol, which are backed by Amazon [[S3]]. Your on-premises applications see these as local block devices.

-   **Cached Volumes:** The primary data is stored in S3, and a cache of the most frequently accessed data is maintained on-premises. This balances low-latency access with reduced on-premises storage. (Sizes: 1GB - 32TB)
-   **Stored Volumes:** The entire dataset is stored on-premises for low-latency access, while asynchronous backups (as [[EBS]] snapshots) are sent to S3. This is ideal for disaster recovery. (Sizes: 1GB - 16TB)

![[Pasted image 20250724092721.png]]


**Deploy an AWS Storage Gateway Volume Gateway in cached mode. Attach it as a block device to an on-premises file server and mount NFS on top. Store snapshots in Amazon S3 Glacier Deep Archive, and use AWS Backup to manage recovery operations and tiering** - Volume Gateway provides iSCSI block storage, not file-based access, meaning you would have to mount NFS over a block volume, which is not ideal for compatibility or scalability. Although Volume Gateway can store snapshots in S3 and Glacier, it's not optimized for NFS workloads or direct object access via S3. It also lacks native support for S3 lifecycle tiering, relying instead on backup and snapshot mechanisms.

How Volume Gateway Works: 

![](https://docs.aws.amazon.com/images/storagegateway/latest/vgw/images/aws-storage-gateway-cached-diagram.png)

 via - [https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html)

### 3. Tape Gateway
Provides a virtual tape library (VTL) that is compatible with common backup applications. It replaces the need for physical tapes and tape automation hardware.

-   **How it works:** Your existing backup software writes data to virtual tapes using an iSCSI interface.
-   **Storage Tiers:** These virtual tapes are stored in Amazon [[S3]]. For long-term, low-cost archiving, the gateway can automatically move tapes from S3 to Amazon S3 Glacier or S3 Glacier Deep Archive.
-   **Use Cases:** Modernizing your backup and recovery processes by replacing physical tape infrastructure.

---





## II. Hardware Appliance
For environments where you cannot or do not want to deploy a virtual appliance, you can get a pre-configured physical hardware appliance. This is a Dell EMC server with Storage Gateway software pre-installed, providing a turnkey solution for connecting to AWS storage.

---

## III. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Simplified Management:** Reduces the operational complexity of managing on-premises storage growth and hardware refreshes.
-   **Seamless Integration:** Integrates with existing on-premises applications and backup software without modification.

### 2. Security
-   **Data Encryption:** Data is encrypted in transit between the gateway and AWS, and at rest in AWS storage services.
-   **IAM Integration:** Uses IAM roles to provide secure, audited access to AWS resources.
-   **VPC Endpoints:** Can be configured to use VPC endpoints to ensure traffic between your gateway and AWS stays within the AWS network.

### 3. Reliability
-   **Durable Storage:** Leverages the high durability of AWS storage services like S3 (99.999999999% durability).
-   **Disaster Recovery:** Stored Volumes and Tape Gateway provide robust disaster recovery capabilities by backing up on-premises data to AWS.

### 4. Performance Efficiency
-   **Local Caching:** All gateway types provide a local cache to ensure low-latency access to frequently used data.
-   **Bandwidth Throttling:** Allows you to control the amount of network bandwidth the gateway uses to sync data with AWS.

### 5. Cost Optimization
-   **Reduced Capital Expenditure:** Eliminates the need to procure and manage large, on-premises storage arrays and tape libraries.
-   **Tiered Storage:** Tape Gateway and File Gateway (via S3 lifecycle policies) automatically move data to lower-cost storage tiers like Glacier, optimizing long-term storage costs.
