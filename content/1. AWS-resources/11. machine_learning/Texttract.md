# Amazon Textract

> [!NOTE] What is Amazon Textract?
> Amazon Textract is a machine learning service that automatically extracts text, handwriting, and data from scanned documents. It goes beyond simple optical character recognition (OCR) to also identify the contents of fields in forms and information stored in tables.

> [!TIP] TLDR
> Textract is an advanced OCR service that not only reads text from documents but also understands the structure, like forms and tables.

---

## I. Core Capabilities

-   **Detect Text (OCR):** This is the basic functionality. It can detect and extract text and handwriting from a document.
-   **Analyze Document (Forms & Tables):** This is the key differentiator. Textract understands the structure of the document and can extract data in key-value pairs (from forms) and as structured table data.
    -   **Forms:** Identifies labels and their corresponding values (e.g., "Name:" and "John Doe").
    -   **Tables:** Identifies cells, rows, and columns, and preserves the relationship between them.
-   **Analyze Expense:** A specialized API trained to understand and extract data from invoices and receipts, such as vendor name, invoice number, and total amount.
-   **Analyze ID:** A specialized API for extracting data from identity documents like passports and driver's licenses.

---

## II. How It Works

-   **Synchronous & Asynchronous:**
    -   **Synchronous API:** For single-page documents and real-time use cases. You provide the document, and Textract returns the results immediately.
    -   **Asynchronous API:** For large, multi-page documents. You start an analysis job, providing the document from an S3 bucket. Textract processes it and sends a notification via SNS when the job is complete. The output is then retrieved from an S3 bucket.
-   **Input Formats:** Supports JPEG, PNG, and PDF documents.

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **Purpose-Built AI:** Provides a highly accurate, pre-trained model for document analysis, which is far more effective than traditional OCR for structured data.
-   **Serverless:** Textract is fully managed and scales automatically to process a high volume of documents without any infrastructure to manage.

### 2. Cost Optimization
-   **Pay-per-page:** You pay only for the number of pages you process.
-   **Reduces Manual Effort:** The primary cost saving comes from automating data entry. By automatically extracting data from forms and tables, Textract can eliminate or significantly reduce the need for manual, error-prone data entry processes.

### 3. Reliability
-   **Managed Service:** As a managed AWS service, Textract is highly available and durable.
-   **Human Review with A2I:** For critical workflows where accuracy is paramount, Textract integrates with **Amazon Augmented AI (A2I)**. You can configure it to send low-confidence predictions to a human workforce for review and verification.

### 4. Operational Excellence
-   **Simple API:** The service is easy to integrate into applications via a simple API call.
-   **Event-Driven Architecture:** A common architecture is to use a Lambda function, triggered by an S3 `PutObject` event, to automatically start a Textract job for any new document uploaded. This creates a fully automated document processing pipeline.