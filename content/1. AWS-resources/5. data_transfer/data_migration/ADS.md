![[Pasted image 20221031102804.png]]
# AWS Application Discovery Service (ADS)

> [!NOTE] What is AWS Application Discovery Service?
> AWS Application Discovery Service (ADS) is a planning tool that helps you map your on-premises IT assets in preparation for a migration to AWS. It collects configuration, usage, and dependency data about your servers to help you build a comprehensive and accurate migration plan.

**Core Problem Solved:** Before migrating, you need to know what you have. ADS automates the process of discovering servers, understanding their performance profiles, and mapping their network dependencies. This data provides a reliable foundation for planning a successful migration and estimating the cost of running your applications in AWS.

---

## I. How It Works: Discovery Methods

ADS provides two methods for collecting data from your on-premises environment. The collected data is securely stored in your AWS Migration Hub home region.

### 1. Agentless Discovery
-   **How it works:** You deploy the AWS Agentless Discovery Connector, a virtual appliance, into your VMware vCenter Server environment. It discovers VMs and collects basic information without requiring any software to be installed on the individual guest machines.
-   **Data Collected:**
    -   Server specifications (CPU, RAM, disk)
    -   Performance data (CPU/memory utilization)
    -   VMware configuration details
-   **Best For:** Getting a quick inventory and performance baseline of your VMware environment with minimal intrusion.

### 2. Agent-based Discovery
-   **How it works:** You install the AWS Application Discovery Agent on your individual servers (virtual or physical).
-   **Data Collected:**
    -   System configuration and performance
    -   Inbound and outbound network connections
    -   Running processes
-   **Best For:** Gaining deep insights into application dependencies by mapping the network traffic between servers. This is crucial for identifying and planning the migration of multi-tiered applications.

---

## II. Integration with AWS Migration Hub

The data collected by ADS is aggregated and visualized in the **AWS Migration Hub**.

-   **Centralized Tracking:** Migration Hub provides a single place to track the progress of application migrations across multiple AWS and partner solutions.
-   **Server Grouping:** You can group discovered servers into applications to better organize and plan your migration waves.
-   **Migration Recommendations:** The collected data is used by other services, like AWS Migration Evaluator (formerly TSO Logic), to provide right-sizing recommendations and project the total cost of ownership (TCO) in AWS.

![[Pasted image 20250725100010.png]]

---

## III. ADS vs. Other Migration Tools

| Tool | Primary Purpose | How it Fits In |
| :--- | :--- | :--- |
| **AWS Application Discovery Service** | **Planning & Discovery.** | Gathers the "what" and "how" of your on-premises environment. The first step in the migration process. |
| **AWS Migration Hub** | **Tracking & Management.** | Centralizes the data from ADS and tracks the status of your migration projects. |
| **AWS Application Migration Service (MGN)** | **Execution (Lift-and-Shift).** | The primary tool for rehosting servers. It uses the data from ADS to replicate servers into AWS. |
| **AWS Database Migration Service (DMS)** | **Execution (Databases).** | Specifically for migrating databases to AWS. Can be used alongside MGN for application migrations. |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Informed Planning:** Provides the data necessary to create a detailed and effective migration plan, reducing the risk of errors and delays during execution.
-   **Automation:** Automates the tedious and error-prone process of manually inventorying servers and their dependencies.

### 2. Security
-   **Secure Data Transmission:** All data collected by the agents or the connector is encrypted in transit to the Migration Hub.
-   **IAM Control:** Access to the collected data and the ADS service itself is controlled through standard IAM roles and policies.

### 3. Reliability
-   **Accurate Dependency Mapping:** By identifying network connections, ADS helps ensure that you migrate all components of an application together, preventing broken dependencies and application failures post-migration.

### 4. Performance Efficiency
-   **Right-Sizing:** The performance data collected by ADS is crucial for right-sizing your EC2 instances in AWS. This prevents overprovisioning and ensures you select the most performant and cost-effective instance types for your workloads.

### 5. Cost Optimization
-   **TCO Analysis:** The data from ADS is a key input for TCO analysis tools. By understanding your current on-premises footprint and performance, you can get a much more accurate estimate of your future AWS costs.
-   **Avoids Surprises:** A thorough discovery process helps avoid unexpected costs and scope creep during the migration project.