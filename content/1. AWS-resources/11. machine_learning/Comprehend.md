# Amazon Comprehend

![[Pasted image 20221031135919.png]]

> [!NOTE] What is Amazon Comprehend?
> Amazon Comprehend is a natural language processing (NLP) service that uses machine learning to uncover valuable insights and connections in text. It is a fully managed and serverless service, meaning you don't have to manage any infrastructure.

> [!TIP] TLDR
> Comprehend is an AI service that reads and understands unstructured text to extract insights like key phrases, sentiment, entities, and topics.

---

## I. Core Capabilities

Comprehend can analyze text to identify and categorize:

-   **Entities:** Recognizes named entities like people, places, organizations, and dates.
-   **Key Phrases:** Extracts the key talking points from a body of text (e.g., "beautiful view," "friendly staff").
-   **Language:** Detects the dominant language of the text from over 100 languages.
-   **Sentiment:** Determines the overall sentiment of the text (Positive, Negative, Neutral, or Mixed).
-   **Syntax:** Analyzes text to identify parts of speech (nouns, verbs, adjectives, etc.) for each word.
-   **Topic Modeling:** Asynchronously analyzes a corpus of documents to discover and group them by common topics.
-   **PII Detection:** Identifies and redacts Personally Identifiable Information (PII) in text documents.

---

## II. Key Features for a Solutions Architect

### 1. Custom Comprehend
-   You can customize Comprehend to recognize specific entity types or classify documents according to your own business categories. This is useful when the pre-trained models don't fit your specific domain (e.g., recognizing industry-specific terms).
-   **Custom Entity Recognition:** Train a model to recognize your own custom entities.
-   **Custom Classification:** Train a model to classify documents into your own categories.

### 2. Comprehend Medical
-   A HIPAA-eligible variant of Comprehend specifically trained to understand and extract health information from medical text, such as physician's notes, discharge summaries, and clinical trial reports.
-   It can identify medical conditions, medications, dosages, and Protected Health Information (PHI).

### 3. Asynchronous Processing
-   For large documents or large collections of documents, you can use Comprehend's asynchronous batch processing jobs. You provide a set of documents in an S3 bucket, and Comprehend processes them and places the output in another S3 bucket.

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **Serverless:** As a managed service, Comprehend scales automatically to meet the demands of your workload without any need for manual intervention.
-   **Purpose-Built AI:** It provides a highly optimized, pre-trained model for common NLP tasks, allowing you to add sophisticated text analysis to applications without needing deep ML expertise.

### 2. Security
-   **Data Protection:** Comprehend encrypts your data at rest and in transit. You can use your own KMS keys for added security.
-   **PII & PHI Handling:** The ability to detect and redact sensitive information (PII with standard Comprehend, PHI with Comprehend Medical) is a critical security feature for handling user-generated content or patient records.

### 3. Cost Optimization
-   **Pay-per-use:** You pay only for the amount of text you analyze. There are no minimum fees or upfront commitments, making it cost-effective for workloads of any scale.
-   **Reduces Development Cost:** It eliminates the significant cost and effort required to build, train, and maintain your own custom NLP models for common tasks.

### 4. Operational Excellence
-   **Managed Service:** Offloads the operational burden of managing and scaling an NLP platform, allowing teams to focus on application development.
-   **Integration:** Easily integrates with other AWS services. A common pattern is to use a Lambda function to trigger a Comprehend analysis on new text data stored in S3 or DynamoDB.