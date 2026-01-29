# Amazon FSx (for Windows File Server & Lustre)

> [!NOTE] What is Amazon FSx?
> Amazon FSx provides fully managed, high-performance third-party file systems. It allows you to launch and run popular file systems that are feature-rich and highly performant, avoiding the complexity of setting them up and managing them yourself.

**Core Problem Solved:** FSx solves the need for managed, native file systems for specific workloads.
-   **FSx for Windows File Server:** Provides a native Windows file system for lift-and-shift Windows applications.
-   **FSx for Lustre:** Provides a high-performance file system optimized for High-Performance Computing (HPC), machine learning, and media processing workloads.

---

## I. Amazon FSx for Windows File Server

This service provides a fully managed, native Microsoft Windows file system, so you can easily move your Windows-based applications that require file storage to AWS.

### Key Features
-   **Native Windows Compatibility:** Built on Windows Server, it provides a native file system experience. It supports the **SMB protocol**, Windows NTFS, and Active Directory (AD) integration.
-   **Performance:** Built on SSD storage, it delivers high levels of throughput and IOPS with low latency.
-   **Accessibility:** Can be accessed from Windows, Linux, and macOS compute instances. It can also be accessed from on-premises environments via [[Direct Connect]] or VPN.
-   **Deployment Options:**
    -   **Single-AZ:** For workloads that don't require multi-AZ resilience.
    -   **Multi-AZ:** Provides high availability by automatically replicating data across two AZs and managing failover.
-   **Backups:** Daily automatic backups are taken and stored in [[S3]].

**Use Cases:**
-   Lift-and-shift Windows applications
-   Home directories for users
-   Content management and web serving on Windows

---

Amazon FSx for Windows File Server provides fully managed, highly reliable file storage that is accessible over the industry-standard Service Message Block (SMB) protocol. It is built on Windows Server, delivering a wide range of administrative features such as user quotas, end-user file restore, and Microsoft Active Directory (AD) integration. Amazon FSx supports the use of Microsoft’s Distributed File System (DFS) to organize shares into a single folder structure up to hundreds of PB in size. So this option is correct.

How Amazon FSx for Windows File Server Works: 

![](https://d1.awsstatic.com/r2018/b/FSx-Windows/FSx_Windows_File_Server_How-it-Works.9396055e727c3903de991e7f3052ec295c86f274.png)

 via - [https://aws.amazon.com/fsx/windows/](https://aws.amazon.com/fsx/windows/)

## II. Amazon FSx for Lustre

Lustre is a popular open-source, parallel file system designed for speed and scale, powering the majority of the world's fastest supercomputers.

### Key Features
-   **High Performance:** Designed for HPC workloads, offering sub-millisecond latencies, up to hundreds of gigabytes per second of throughput, and millions of IOPS.
-   **Seamless S3 Integration:** This is a key feature. You can link your FSx for Lustre file system to an S3 bucket.
    -   FSx presents S3 objects as files in the file system.
    -   This allows you to process your S3 data with a high-performance POSIX file system.
    -   You can write results back to S3.
-   **Scalability:** Scales to meet the demands of the most intensive computing tasks.

**Use Cases:**
-   High-Performance Computing (HPC)
-   Machine Learning (training models on large datasets in S3)
-   Media and entertainment (video rendering, transcoding)
-   Financial modeling and analytics

![[Pasted image 20250724092040.png]]

---

Amazon FSx for Lustre makes it easy and cost-effective to launch and run the world’s most popular high-performance file system. It is used for workloads such as machine learning, high-performance computing (HPC), video processing, and financial modeling. Amazon FSx enables you to use Lustre file systems for any workload where storage speed matters. FSx for Lustre does not support Microsoft’s Distributed File System (DFS


## III. FSx for Lustre vs FSx for windows file server


An Electronic Design Automation (EDA) application produces massive volumes of data that can be divided into two categories. The 'hot data' needs to be both processed and stored quickly in a parallel and distributed fashion. The 'cold data' needs to be kept for reference with quick access for reads and updates at a low cost.

Which of the following AWS services is BEST suited to accelerate the aforementioned chip design process?

**Amazon FSx for Lustre**

Amazon FSx for Lustre makes it easy and cost-effective to launch and run the world’s most popular high-performance file system. It is used for workloads such as machine learning, high-performance computing (HPC), video processing, and financial modeling. The open-source Lustre file system is designed for applications that require fast storage – where you want your storage to keep up with your compute. FSx for Lustre integrates with Amazon S3, making it easy to process data sets with the Lustre file system. When linked to an S3 bucket, an FSx for Lustre file system transparently presents S3 objects as files and allows you to write changed data back to S3.

FSx for Lustre provides the ability to both process the 'hot data' in a parallel and distributed fashion as well as easily store the 'cold data' on Amazon S3. Therefore this option is the BEST fit for the given problem statement.

Incorrect options:

**Amazon FSx for Windows File Server** - Amazon FSx for Windows File Server provides fully managed, highly reliable file storage that is accessible over the industry-standard Service Message Block (SMB) protocol. It is built on Windows Server, delivering a wide range of administrative features such as user quotas, end-user file restore, and Microsoft Active Directory (AD) integration. FSx for Windows does not allow you to present S3 objects as files and does not allow you to write changed data back to S3. Therefore you cannot reference the "cold data" with quick access for reads and updates at low cost. Hence this option is not correct.



USE CASE HIGH PERFOMANCE

A financial services company plans to migrate its trading application from on-premises Microsoft Windows Server to Amazon Web Services (AWS).  
The solution must ensure high availability across multiple Availability Zones and offer low-latency access to block storage.

Which of the following solutions will fulfill these requirements?

- Configure the trading application on Amazon EC2 Windows Server instances across two Availability Zones. Use Amazon FSx for NetApp ONTAP to create a Multi-AZ file system and access the data via iSCSI protocol.
- Configure the trading application on Amazon EC2 Windows instances across two Availability Zones. Use Amazon Simple Storage Service (Amazon S3) for storage and configure cross-region replication to sync data between S3 buckets in each Availability Zone.
- Deploy the trading application on Amazon EC2 Windows Server instances across two Availability Zones. Use Amazon FSx for Windows File Server for shared storage.
- Deploy the trading application on Amazon EC2 Windows Server instances across two Availability Zones. Use Amazon Elastic File System (Amazon EFS) to provide shared storage between the instances. Configure Amazon EFS with cross-region replication to sync data across Availability Zones.

Incorrect

**Amazon FSx for NetApp ONTAP** is a fully managed AWS service that provides high-performance, scalable file storage based on NetApp’s ONTAP file system. It offers versatile storage options, supporting both file (NFS, SMB) and block (iSCSI) protocols, making it compatible with Windows, Linux, and macOS environments.

![Amazon FSx for NetApp ONTAP](https://media.tutorialsdojo.com/public/td-amazon-FSx-for-NetApp-ONTAP-12-12-24.png)

The Amazon FSx for NetApp ONTAP features Multi-AZ file systems designed to ensure continuous availability across AWS Availability Zones, providing high availability for your Windows Server workloads. It offers consistent sub-millisecond file operation latencies with SSD storage, essential for block storage workloads in Windows environments. FSx for NetApp ONTAP fully supports block storage protocols like iSCSI, commonly used in Windows Server settings, and it works seamlessly with the SMB protocol, ensuring compatibility with Windows Server and related applications.

Moreover, FSx for NetApp ONTAP simplifies migrating from on-premises NetApp systems to AWS for users currently utilizing NetApp storage. It can scale to accommodate petabyte-scale datasets, making it suitable for large Windows Server environments.

Hence, the correct answer is: **Configure the trading application on Amazon EC2 Windows Server instances across two Availability Zones. Use Amazon FSx for NetApp ONTAP to create a Multi-AZ file system and access the data via iSCSI protocol.**

The option that says: **Deploy the trading application on Amazon EC2 Windows Server instances across two Availability Zones. Use Amazon FSx for Windows File Server for shared storage** is incorrect. Amazon FSx for Windows File Server only provides shared, **low-latency file storage** for Windows environments. It doesn’t support low-latency access to shared **block storage.**


## III. FSx vs. EFS vs. S3

| Feature | FSx for Windows | FSx for Lustre | EFS | S3 |
| :--- | :--- | :--- | :--- | :--- |
| **Storage Type** | **File** (Windows/SMB) | **File** (Parallel/POSIX) | **File** (NFS/POSIX) | **Object** |
| **Primary Use** | Windows applications | HPC, ML, S3 data processing | Linux web serving, shared content | Cloud-native data lake, backup, static assets |
| **Performance** | High throughput/IOPS | Extreme throughput/IOPS | Scalable throughput | Massively scalable |
| **Access Model** | SMB protocol | POSIX interface | NFS protocol | HTTP/S (REST API) |
| **OS Support**| Windows, Linux, macOS | **Linux** | **Linux** | Any |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Fully Managed:** AWS handles hardware provisioning, patching, and backups, reducing operational complexity.
-   **Monitoring:** Use CloudWatch to monitor performance and utilization metrics for your file systems.

### 2. Security
-   **Network Isolation:** Deployed within a VPC and access is controlled via security groups.
-   **Authentication:**
    -   **FSx for Windows:** Integrates with Microsoft Active Directory for user authentication.
    -   **FSx for Lustre:** Uses standard Linux POSIX permissions.
-   **Encryption:** Data is automatically encrypted at rest (using KMS) and in transit.

### 3. Reliability
-   **FSx for Windows:** Multi-AZ deployment option provides high availability and durability.
-   **FSx for Lustre:** Replicates data within an AZ. For durability, it is tightly integrated with S3, which has 11 nines of durability.
-   **Automated Backups:** Daily backups to S3 protect against data loss.

### 4. Performance Efficiency
-   **Purpose-Built:** Each FSx file system is optimized for its specific workload (Windows apps or HPC).
-   **SSD Storage:** Both are built on high-performance SSD storage.
-   **FSx for Lustre S3 Integration:** Provides a high-performance file-based interface for object data stored in S3, accelerating processing.

### 5. Cost Optimization
-   **Pay for what you provision:** You are billed for the storage and throughput capacity you configure.
-   **Data Deduplication (Windows):** Can enable data deduplication on FSx for Windows to save on storage costs for redundant data.
-   **S3 Tiering (Lustre):** Use FSx for Lustre as a high-performance "hot" tier for data in S3, keeping the bulk of data in a cost-effective object store.