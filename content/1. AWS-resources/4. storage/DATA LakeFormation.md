 # AWS Lake Formation

> [!NOTE] What is Lake Formation?
> AWS Lake Formation is a fully managed service that makes it easy to set up, secure, and manage a data lake in a matter of days. A data lake is a centralized, curated, and secured repository that stores all your data, both in its original form and prepared for analysis.

**Core Problem Solved:** Building a data lake is traditionally a complex, time-consuming process involving loading data from diverse sources, setting up storage, cleaning and preparing data, and configuring complex access control policies. Lake Formation automates much of this heavy lifting.

---

## I. How Lake Formation Works

Lake Formation simplifies and automates the key stages of building a data lake.

1.  **Ingest & Store:**
    -   You start by identifying your existing data sources in [[S3]], [[RDS]], and other relational/NoSQL databases.
    -   Lake Formation uses **Blueprints** to discover and move this data into your new data lake, which is built on top of an [[S3]] bucket you specify.

2.  **Clean & Catalog:**
    -   As data is loaded, Lake Formation crawls the data sources and extracts technical metadata (like schemas) into the **AWS Glue Data Catalog**.
    -   It can also use machine learning transforms (via [[Glue]]) to perform data preparation tasks like cleaning, deduplication, and matching records.

3.  **Secure & Govern:**
    -   This is the core value proposition of Lake Formation. It provides a **single, centralized place to define and manage fine-grained access controls** for all the data in your lake.
    -   Permissions can be granted at the database, table, **column**, row, and cell level.

4.  **Analyze:**
    -   Once permissions are defined in Lake Formation, users can securely access the data from their choice of analytics and machine learning services, such as [[Athena]], [[Redshift]] Spectrum, and [[EKS]].
    -   These services enforce the permissions defined in Lake Formation, ensuring users can only see the data they are authorized to access.

![[Pasted image 20250724130520.png]]

---

## II. Key Features & Concepts

-   **Centralized Permissions Model:** Instead of managing permissions across multiple services (IAM policies for S3, database grants for Redshift, etc.), you manage them all in one place. This greatly simplifies security and governance.
-   **Fine-Grained Access Control:**
    -   **Column-Level Security:** Grant access to only specific columns in a table.
    -   **Row-Level Security:** Restrict access to specific rows based on user attributes or roles.
    -   **Cell-Level Security:** A combination of row and column filtering.
-   **Blueprints:** Pre-defined templates for ingesting data from common sources like AWS services or on-premises databases into your S3 data lake.
-   **Integration with AWS Glue:** Lake Formation uses the Glue Data Catalog as its central metadata repository and Glue ETL jobs for data transformation.

---

## III. Lake Formation vs. IAM

| Feature | AWS Lake Formation | AWS IAM |
| :--- | :--- | :--- |
| **Scope** | **Data Access Control** | **Service & Resource Access Control** |
| **Granularity** | Database, Table, **Column, Row, Cell** | Service (S3, EC2), Resource (Bucket, Instance), API Action |
| **Primary Use** | Securing a data lake for analytics. "Who can query what data?" | Securing the AWS environment. "Who can start an EC2 instance?" |
| **How they work together** | Lake Formation *uses* IAM for authentication (who the user is) and then applies its own fine-grained permissions for authorization (what data they can see). | IAM provides the foundational identity and access management for all AWS services. |

> [!TIP]
> For the exam, if you see a question about securing a data lake or providing column-level or row-level access for analytics services like Athena or Redshift, the answer is almost always **Lake Formation**.

---

DATA LAKE VS KINESIS FIREHOSE


**AWS Lake Formation** is a service that makes it easy to set up a secure data lake in days. A data lake is a centralized, curated, and secured repository that stores all your data, both in its original form and prepared for analysis. A data lake enables you to break down data silos and combine different types of analytics to gain insights and guide better business decisions.

Amazon S3 forms the storage layer for Lake Formation. If you already use S3, you typically begin by registering existing S3 buckets that contain your data. Lake Formation creates new buckets for the data lake and imports data into them. AWS always stores this data in your account, and only you have direct access to it.

![AWS Lake Formation Glue Crawler](https://media.tutorialsdojo.com/public/TD-AWSLakeFormationGlueCrawler-11June2025.png)

AWS Lake Formation is integrated with AWS Glue which you can use to create a data catalog that describes available datasets and their appropriate business applications. Lake Formation lets you define policies and control data access with simple “grant and revoke permissions to data” sets at granular levels. You can assign permissions to IAM users, roles, groups, and Active Directory users using federation. You specify permissions on catalog objects (like tables and columns) rather than on buckets and objects.

Thus, the correct answer is: **Use AWS Lake Formation to consolidate data from multiple accounts into a single account.**

The option that says: **Use Amazon Data Firehose to consolidate data from multiple accounts into a single account** is incorrect because setting up a Data Firehose in each and every account to move data into a single location is just costly and impractical. A better approach is to set up cross-account sharing which is free with AWS Lake Formation.


## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Automation:** Automates many of the manual and complex steps involved in creating a data lake, from ingestion to cleaning and securing.
-   **Centralized Management:** Simplifies the ongoing management of data access policies.

### 2. Security
-   **Centralized Governance:** Provides a single pane of glass for defining and enforcing security policies across your entire data lake.
-   **Fine-Grained Control:** Enforces the principle of least privilege by allowing you to grant users access to only the specific data they need for their job function.
-   **Auditing:** Integrates with CloudTrail to log all access to your data, providing a comprehensive audit trail.

### 3. Reliability
-   **Built on S3 and Glue:** Leverages the high durability and availability of the underlying AWS services (S3 for storage, Glue for the catalog).

### 4. Performance Efficiency
-   **Data Preparation:** By cleaning and organizing data into a query-friendly format (like Apache Parquet or ORC), Lake Formation helps improve the performance of downstream analytics queries.

### 5. Cost Optimization
-   **Reduces Manual Effort:** Saves significant time and effort compared to building and managing a data lake manually.
-   **Pay-as-you-go:** You pay for the underlying services used (S3 storage, Glue ETL jobs, etc.), with no additional charge for Lake Formation itself.