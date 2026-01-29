# Disaster Recovery (DR) on AWS

> [!NOTE] What is Disaster Recovery?
> Disaster Recovery (DR) is the process of preparing for and recovering from a disaster—any event that has a negative impact on a company's business continuity or finances. The goal is to restore normal operations as quickly as possible.

---

## I. Key DR Metrics: RTO & RPO

Understanding these two metrics is fundamental to designing a DR strategy.

-   **Recovery Time Objective (RTO):** The maximum acceptable delay between the interruption of service and restoration of service. This determines how *fast* you need to recover.
-   **Recovery Point Objective (RPO):** The maximum acceptable amount of time since the last data recovery point. This determines the maximum acceptable amount of *data loss*.

![[Pasted image 20250724104149.png]]

---

## II. DR Strategies on AWS

AWS enables several DR strategies, each with different RTO/RPO characteristics and costs. For the exam, you must know these four strategies, from slowest/cheapest to fastest/most expensive.

### 1. Backup and Restore
-   **Description:** Involves taking regular backups of your data and, in the event of a disaster, restoring that data to a new infrastructure that you provision.
-   **Key Services:** AWS Backup, S3, EBS Snapshots, RDS Snapshots.
-   **RTO/RPO:** **Hours.** This is the slowest and least expensive option. RTO is high because you have to provision and configure a new environment from scratch. RPO depends on how frequently you take backups.
-   **Analogy:** Keeping a spare tire in your trunk.

![[Pasted image 20250724104144.png]]

### 2. Pilot Light
-   **Description:** A small part of your infrastructure is always running in the DR region, containing the most critical core elements of your system. The core data is continuously replicated. In a disaster, you "ignite the flame" by rapidly provisioning the rest of the infrastructure around this core.
-   **Key Services:** RDS (with cross-region replication), EC2 (for a small instance running the core logic), AMIs for fast server launch.
-   **RTO/RPO:** **Tens of minutes.** Faster than Backup and Restore because the core is already running and data is up-to-date.
-   **Analogy:** A gas furnace with a pilot light that's always on.

### 3. Warm Standby
-   **Description:** A scaled-down but fully functional version of your application is always running in the DR region. It runs on a smaller fleet of EC2 instances than the production environment. In a disaster, you scale up the infrastructure and fail over traffic.
-   **Key Services:** Auto Scaling Groups, Elastic Load Balancing, Route 53 (for failover).
-   **RTO/RPO:** **Minutes.** Faster than Pilot Light because the full application is already running, just at a smaller scale.
-   **Analogy:** A smaller, backup generator that's always running.

### 4. Multi-Site Active-Active
-   **Description:** Your application is running at full production scale in multiple AWS regions simultaneously. Traffic is distributed across all regions. If one region becomes unavailable, you simply route all traffic to the healthy regions.
-   **Key Services:** Route 53 (with latency-based or weighted routing), Global Accelerator, Aurora Global Database.
-   **RTO/RPO:** **Near-zero (seconds).** This is the fastest and most resilient option, but also the most complex and expensive.
-   **Analogy:** A plane with multiple engines.

![[Pasted image 20250724104139.png]]

---

## III. Key AWS Services for DR & Migration

-   **AWS Elastic Disaster Recovery (DRS):** The recommended service for DR. It continuously replicates your source servers (on-prem or in another region) into a low-cost staging area in your target AWS account. In a disaster, you can launch recovery instances within minutes.
-   **AWS Database Migration Service (DMS):**
    -   Helps you migrate databases to AWS easily and securely.
    -   The source database remains fully operational during the migration.
    -   Supports both homogeneous (e.g., Oracle to Oracle) and heterogeneous (e.g., SQL Server to Aurora) migrations.
    -   Uses **AWS Schema Conversion Tool (SCT)** for heterogeneous migrations to convert the source schema and code.
-   **AWS Application Migration Service (MGN):** The primary service for lift-and-shift migrations to AWS. It simplifies and automates the process of rehosting servers on AWS.
-   **AWS Application Discovery Service:** Gathers information about your on-premises data centers to help you plan your migration to AWS.
    
    1. Gather info about your on-prem servers to plan a migration
    2. Server utilization and dependency mapping
    3. Track with AWS migration hub
5. AWS Server Migration Service (SMS) — Incremental replication of on-premise live servers to AWS
    

## VI. Data transfer scenarios

Scenario: Transferring 200TB of data to cloud over 100Mbps connection

1. Over the internet (Site-to-site VPN) — immediate to setup but will take 185 days!
2. Over direct connect (1Gbps) — long setup time (1 month), 18.5 days
3. Snowball — 1 week end-to-end transfer