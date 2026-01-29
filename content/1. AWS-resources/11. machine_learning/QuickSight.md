# Amazon QuickSight

![[Pasted image 20221031141128.png]]

> [!NOTE] What is Amazon QuickSight?
> Amazon QuickSight is a scalable, serverless, embeddable, machine learning-powered Business Intelligence (BI) service built for the cloud. It allows you to create and publish interactive dashboards that can be accessed from any device.

> [!TIP] TLDR
> QuickSight is AWS's serverless BI and data visualization service, used to create interactive dashboards.

---

## I. Core Concepts for a Solutions Architect

-   **Serverless BI:** QuickSight is fully managed. There are no servers to provision or manage, and it automatically scales from a few users to tens of thousands without any manual intervention.
-   **User Management:** QuickSight has its own user management system. Users can be invited via email or provisioned through integration with AWS IAM Identity Center (formerly AWS SSO) or other identity providers (IdP). These are distinct from IAM users.
-   **Analyses vs. Dashboards:**
    -   **Analysis:** The workspace where an author creates the visuals and builds the dashboard.
    -   **Dashboard:** A published, read-only version of an analysis that is shared with viewers.

---

## II. Key Features

### 1. SPICE (Super-fast, Parallel, In-memory Calculation Engine)
-   **Function:** SPICE is QuickSight's in-memory data store. When you import data into SPICE, QuickSight stores it in a highly optimized, columnar, in-memory layer.
-   **Benefit:** This provides incredibly fast query performance and offloads the query load from your underlying database. It's a key feature for creating highly interactive dashboards.
-   **Capacity:** Each user gets a certain amount of SPICE capacity, which can be pooled across the account.

### 2. Data Source Integration
-   QuickSight can connect to a wide variety of data sources, both within and outside of AWS, including:
    -   **AWS Services:** [[Redshift]], [[RDS]], [[Aurora]], [[S3]], [[Athena]]
    -   **Third-Party Databases:** SQL Server, MySQL, PostgreSQL
    -   **SaaS Applications:** Salesforce, ServiceNow, etc.

### 3. Security (Enterprise Edition)
-   **Column-Level Security (CLS):** Restricts access to specific columns in a dataset.
-   **Row-Level Security (RLS):** Restricts access to specific rows in a dataset based on the user's permissions. For example, a regional manager can only see sales data for their specific region.
-   **Private VPC Access:** QuickSight can securely connect to data sources within a VPC without requiring the data to traverse the public internet.

### 4. ML Insights
-   QuickSight integrates machine learning to provide features like:
    -   **Anomaly Detection:** Automatically detects outliers in your data.
    -   **Forecasting:** Adds forecasting to your visualizations with a single click.
    -   **Auto-Narratives:** Generates plain-language summaries of your data.

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **SPICE:** Using SPICE is a key performance best practice. By ingesting data into the in-memory engine, you ensure a fast, interactive experience for dashboard users and reduce the load on your source databases.
-   **Serverless Scaling:** The serverless architecture automatically handles scaling, ensuring consistent performance even with thousands of concurrent users.

### 2. Cost Optimization
-   **Pay-per-Session Pricing:** QuickSight offers a unique pricing model where you pay for reader sessions in 30-minute blocks. This is extremely cost-effective for dashboards that are not used continuously, as you don't pay for idle time.
-   **No Upfront Costs:** There are no long-term contracts or complex licensing, which is a significant advantage over traditional BI tools.

### 3. Security
-   **Granular Access Control:** The ability to implement Row-Level and Column-Level Security is critical for building secure BI solutions where different users have different data access entitlements.
-   **Private Connectivity:** Using VPC endpoints to connect to data sources ensures that sensitive data remains within your private network.

### 4. Operational Excellence
-   **Managed Service:** As a fully managed service, QuickSight removes the significant operational overhead of patching, scaling, and maintaining a traditional BI platform.
-   **Embedded Analytics:** QuickSight dashboards can be embedded directly into your applications, providing a seamless user experience and simplifying the operational model for delivering data insights to your customers.