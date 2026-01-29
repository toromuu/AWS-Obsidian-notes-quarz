![[Pasted image 20221031102804.png]]
# AWS Application Migration Service (MGN)

> [!NOTE] What is AWS Application Migration Service (MGN)?
> AWS Application Migration Service (MGN) is the primary migration service recommended for **lift-and-shift (rehosting)** migrations to AWS. It allows you to migrate your physical, virtual, and cloud-based servers to run natively on AWS with minimal downtime and complexity.

**Core Problem Solved:** Rehosting applications can be a complex process involving manual steps and significant downtime. MGN automates the entire process by continuously replicating your source servers into a lightweight staging area in your AWS account, allowing you to perform non-disruptive tests and cut over to production instances in minutes.

---

## I. How MGN Works

The MGN process is designed to be simple and non-disruptive.

1.  **Install Agent:** You install the AWS Replication Agent on your source servers (physical, virtual, or cloud).
2.  **Continuous Replication:** The agent begins a continuous, block-level replication of the server's disks to a low-cost staging area in your target AWS account. This staging area consists of lightweight [[EBS]] volumes.
3.  **Launch Test Instances:** At any time, you can launch test instances from the replicated data. This allows you to validate that your applications and servers work correctly in the AWS environment without impacting your source servers.
4.  **Perform Cutover:** When you are ready to migrate, you initiate a cutover. MGN automatically converts and launches your production [[EC2]] instances from the most up-to-date replicated data. The cutover process typically takes just a few minutes.

![[Pasted image 20250725120010.png]]

---

## II. Key Features & Concepts

-   **Primary Rehosting Tool:** MGN is the recommended service for lift-and-shift migrations, replacing the older CloudEndure Migration service.
-   **Minimal Downtime:** Because the replication is continuous, the cutover window is very short—just the time it takes to launch the final EC2 instance.
-   **Non-disruptive Testing:** You can conduct unlimited tests before the final cutover, ensuring that the migration will be successful.
-   **Broad Platform Support:** Supports a wide range of operating systems (Windows, Linux) and applications.
-   **Post-Launch Modernization:** After migrating, MGN can automatically apply modernizations like converting Windows Server licenses to AWS-provided licenses.

---

## III. MGN vs. Other Migration Tools

| Tool | Primary Purpose | Migration Type |
| :--- | :--- | :--- |
| **AWS Application Migration Service (MGN)** | **Lift-and-Shift (Rehost)** | Migrates entire servers (OS, applications, data) to [[EC2]]. |
| **AWS Application Discovery Service (ADS)** | **Planning & Discovery** | Gathers data about on-premises servers to *plan* the migration. It's the "eyes" before the "legs" (MGN). |
| **AWS Database Migration Service (DMS)** | **Database Migration** | Migrates data *between* databases. Used for database-specific migrations, not entire servers. |
| **AWS DataSync** | **Online Data Transfer** | Moves files and objects between storage systems. It does not migrate the operating system or applications. |

> [!TIP]
> A typical server migration workflow:
> 1.  Use **ADS** to discover servers and their dependencies.
> 2.  Use **MGN** to lift-and-shift the discovered application servers to AWS.
> 3.  Use **DMS** to migrate any associated databases, especially if you are changing the database engine (e.g., from SQL Server to Aurora).

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Automation:** Automates the entire rehosting process, reducing manual effort and the potential for human error.
-   **Standardized Process:** Provides a consistent, repeatable process for migrating large numbers of servers.

### 2. Security
-   **Secure Replication:** Data is encrypted in transit from the source servers to your VPC.
-   **IAM Control:** Uses IAM roles to securely manage permissions for the replication agent and the MGN service.

### 3. Reliability
-   **Non-disruptive:** The continuous replication and testing process has no impact on the performance of your source servers.
-   **Resilient Replication:** The replication process is designed to withstand network disruptions and automatically resume.

### 4. Performance Efficiency
-   **Right-Sizing:** After migration, you can easily adjust the EC2 instance types to match the performance requirements of your application, ensuring you are not over or under-provisioned.
-   **Fast Cutover:** The block-level replication technology allows for extremely fast cutovers, minimizing the performance impact of the migration itself.

### 5. Cost Optimization
-   **Free Service:** The AWS Application Migration Service itself is free to use. You only pay for the AWS resources provisioned during the migration process (e.g., staging area EBS volumes, test instances) and for the EC2 instances running after cutover.
-   **Reduced Labor Costs:** The high degree of automation significantly reduces the time and effort required from your migration team.