![[Pasted image 20221031103135.png]]
# AWS DataSync

> [!NOTE] What is AWS DataSync?
> AWS DataSync is a secure, online data transfer service that simplifies, automates, and accelerates moving large amounts of data between on-premises storage systems and AWS Storage services, as well as between different AWS Storage services.

**Core Problem Solved:** Moving large datasets (terabytes or petabytes of files) over the internet can be slow, complex, and unreliable. DataSync overcomes these challenges by using a custom protocol to accelerate the transfer, providing end-to-end data validation, and automating the entire process.

---

## I. How DataSync Works

The process involves a DataSync Agent that you deploy close to your source data.

1.  **Deploy the Agent:** You deploy a DataSync agent (a virtual machine or EC2 instance) in your on-premises environment or in another cloud. For transfers from AWS Snowcone, the agent is pre-installed.
2.  **Create a Task:** In the AWS Console, you define a transfer "task" by specifying the source location and the destination location.
3.  **Configure Task Settings:** You can configure settings like bandwidth throttling, scheduling (hourly, daily, weekly), and filtering to include or exclude specific files.
4.  **Start the Transfer:** DataSync initiates the transfer. The agent reads data from the source, encrypts it, and transfers it over a secure TLS connection to the DataSync service in AWS, which then writes the data to the destination.

**Route:** On-premises File System → DataSync Agent → (Internet or [[DirectConnect]]) → DataSync Service → AWS Storage

![[Pasted image 20250724094033.png]]

---

## II. Key Features & Concepts

-   **Supported Locations:**
    -   **Sources:** NFS shares, SMB shares, Hadoop Distributed File Systems (HDFS), self-managed object storage, and AWS Storage services.
    -   **Destinations:** Amazon [[S3]] (including all storage classes like Glacier Instant Retrieval and Deep Archive), Amazon [[EFS]], Amazon [[FSxWindowsFileServer]], [[FSx]] for Lustre, and [[FSx]] for OpenZFS.
-   **Performance:** A single DataSync agent can fully utilize a 10 Gbps network link. It uses a purpose-built protocol and parallel threading to accelerate transfers.
-   **Data Integrity:** Performs checksum validation on the data both in transit and at rest to ensure that the data written to the destination is an exact copy of the source data.
-   **Security:** All data is encrypted in transit using TLS 1.2. It integrates with IAM for access control and can use VPC endpoints with AWS PrivateLink to keep transfer traffic off the public internet.
-   **Resilience:** If a transfer task is interrupted, it automatically resumes from where it left off.

---

## III. DataSync vs. Other Transfer Services

| Service | Best For | Transfer Method |
| :--- | :--- | :--- |
| **AWS DataSync** | **Online transfer of large, active datasets.** | **Online (Accelerated):** Uses an agent and a custom protocol over the internet or Direct Connect. |
| **AWS Storage Gateway** | **Hybrid access to cloud storage.** | **Online (Continuous):** Provides on-premises applications with continuous access to cloud storage via standard protocols (NFS, SMB, iSCSI). It's about *access*, not a one-time migration. |
| **AWS Transfer Family** | **Integrating with existing FTP/SFTP workflows.** | **Online (Standard Protocols):** Provides a managed SFTP, FTPS, or FTP server endpoint for file transfers. |
| **AWS Snow Family (Snowball, Snowcone)** | **Offline transfer of massive datasets or in disconnected environments.** | **Offline (Physical):** A physical device is shipped to you, you load data onto it, and ship it back to AWS. |
| **S3 Transfer Acceleration** | **Accelerating direct-to-S3 uploads from clients.** | **Online (Accelerated):** Uses AWS edge locations to accelerate uploads to S3 for clients that are geographically dispersed. No agent required, but requires integration with the S3 API. |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Automation:** Automates the entire data moving process, including scripting copy jobs, scheduling, and monitoring.
-   **Monitoring:** Provides detailed monitoring through Amazon CloudWatch, giving you visibility into transfer progress, performance, and data integrity.

### 2. Security
-   **End-to-End Encryption:** Encrypts data in transit and supports encryption at rest in the destination storage services.
-   **PrivateLink Support:** Can be configured to run entirely within your private network, avoiding the public internet.
-   **Compliance:** Is PCI-DSS compliant and HIPAA eligible.

### 3. Reliability
-   **Built-in Retry Mechanisms:** Automatically retries transfers in case of network issues.
-   **Data Validation:** Ensures data integrity with checksums at every step of the transfer process.

### 4. Performance Efficiency
-   **Purpose-Built Protocol:** Significantly faster than open-source tools for transferring large numbers of files or large files over long distances.
-   **Bandwidth Control:** Allows you to throttle the bandwidth used by the agent to minimize impact on other network-critical applications.

### 5. Cost Optimization
-   **Pay-per-use:** You are charged a flat fee per gigabyte of data transferred. There are no agents to license or infrastructure to manage.
-   **Efficient Transfers:** By accelerating transfers, it can reduce the time and network resources required compared to manual methods.