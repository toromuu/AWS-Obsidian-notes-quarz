# Amazon Kendra

![[Pasted image 20221031140449.png]]

> [!NOTE] What is Amazon Kendra?
> Amazon Kendra is a highly accurate and intelligent enterprise search service powered by machine learning. Kendra reimagines enterprise search for your websites and applications so your employees and customers can easily find the content they are looking for, even when it’s scattered across multiple locations and content repositories within your organization.

> [!TIP] TLDR
> Kendra is like a private, intelligent Google for your company's internal documents. It uses natural language understanding to find not just documents, but direct answers to questions from within your content.

---

## I. Core Concepts for a Solutions Architect

-   **Natural Language Search:** Unlike traditional keyword search (like Ctrl+F), Kendra understands natural language questions (e.g., "How do I configure a VPN?"). It doesn't just return a list of documents; it can pinpoint the exact passage that answers the question.
-   **Data Source Connectors:** Kendra comes with built-in connectors for a wide variety of data sources, making it easy to index content from:
    -   Amazon S3
    -   SharePoint Online
    -   Salesforce
    -   Confluence
    -   Relational Databases (RDS)
    -   Websites
-   **Document Ranking:** Kendra uses deep learning models to understand content and rank search results based on relevance, giving more weight to authoritative or frequently used documents.
-   **Incremental Learning:** Kendra continuously tunes its search results based on user interactions and feedback, getting more accurate over time.

---

## II. Key Features

### 1. FAQ Answering
-   You can provide Kendra with a simple file of frequently asked questions (FAQs), and it will use this to provide direct, crisp answers to common user queries.

### 2. Reading Comprehension
-   This is Kendra's core capability. It reads through unstructured documents (PDFs, Word, PowerPoint, HTML) to find precise answers.

### 3. Document Types Supported
-   Kendra supports a wide range of document formats, including PDF, HTML, Word, PowerPoint, and plain text.

### 4. Domain Optimization
-   Kendra has been pre-trained on a wide range of domains but can be further optimized for specific industries like IT, healthcare, or finance to better understand industry-specific jargon.

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **Purpose-Built AI:** Provides a highly sophisticated search experience that would be extremely difficult and time-consuming to build from scratch. It's optimized for natural language queries.
-   **Managed & Scalable:** As a fully managed service, Kendra handles the provisioning, scaling, and maintenance of the complex infrastructure required for a large-scale search index.

### 2. Operational Excellence
-   **Simplified Knowledge Discovery:** For an organization, Kendra dramatically improves operational efficiency by reducing the time employees spend searching for information. This directly impacts productivity.
-   **Low-Code Solution:** It allows developers to embed a powerful search capability into applications with just a few lines of code, without needing any ML expertise.

### 3. Security
-   **Secure Access:** Kendra respects the source document's access control lists (ACLs). Search results are filtered based on the user's permissions, ensuring that users only see content they are authorized to view.
-   **Data Encryption:** All content indexed by Kendra is encrypted at rest and in transit, ensuring the security of your sensitive corporate data.

### 4. Cost Optimization
-   **Pay-per-use:** Kendra has a pricing model based on the size of the index and the number of queries, with no upfront investment in hardware or software licensing.
-   **Reduces Support Overhead:** By enabling effective self-service for customers and employees, Kendra can significantly reduce the number of support tickets and calls, leading to direct cost savings.
