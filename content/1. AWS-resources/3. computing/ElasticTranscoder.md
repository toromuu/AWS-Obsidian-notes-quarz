![[Pasted image 20221030232800.png]]
# Amazon Elastic Transcoder

> [!WARNING] Legacy Service
> Amazon Elastic Transcoder is a legacy service and is not recommended for new projects. The modern, more powerful service for media conversion is **AWS Elemental MediaConvert**. For the exam, you should focus on MediaConvert.

---

## I. What is Elastic Transcoder?

-   **Purpose:** A managed service for converting (transcoding) media files from their source format into different formats that will play on various devices (like smartphones, tablets, and PCs).
-   **Workflow:**
    1.  You upload your source media file to an [[S3]] bucket.
    2.  Elastic Transcoder is triggered, reads the file from S3.
    3.  It converts the file into the specified formats (e.g., HLS for Apple devices, MPEG-DASH for others).
    4.  The transcoded output files are saved to another S3 bucket.
-   **Key Components:**
    -   **Pipelines:** Queues that manage your transcoding jobs.
    -   **Jobs:** A request to transcode a single source file.
    -   **Presets:** Templates for common output settings (e.g., "System preset: HLS 1080p"). You can also create custom presets.

---

## II. Elastic Transcoder vs. AWS Elemental MediaConvert

> [!IMPORTANT] For the Exam
> You need to know why MediaConvert is the successor to Elastic Transcoder.

| Feature | Elastic Transcoder (Legacy) | AWS Elemental MediaConvert (Modern) |
| :--- | :--- | :--- |
| **Broadcast Features** | Basic transcoding. | **Broadcast-grade features:** professional video processing, advanced audio handling, caption support, DRM integration. |
| **Video Quality** | Good. | **Higher quality** with better compression efficiency. |
| **Pricing** | Pay-per-minute of output video. | Pay-per-minute, but with more granular tiers and features like **Reserved Transcoding Slots** for high-volume workloads. |
| **Integration** | Basic S3 and SNS integration. | Deep integration with the entire suite of AWS Media Services. |
| **Recommendation** | **Do not use for new applications.** | **The recommended service for all new media transcoding workloads.** |

---

## III. Well-Architected Framework Perspective (for MediaConvert)

### 1. Performance Efficiency
-   **Optimized Engine:** MediaConvert uses a broadcast-grade video processing engine to produce high-quality outputs efficiently.
-   **Parallel Processing:** It can process large files in parallel to accelerate transcoding jobs.

### 2. Cost Optimization
-   **Pay-per-Use:** You pay only for the duration of video that you transcode.
-   **Reserved Transcoding:** For predictable, high-volume workloads, you can purchase reserved transcoding slots at a significant discount.

### 3. Reliability
-   **Managed Service:** AWS manages the underlying infrastructure, ensuring it is highly available and scalable.

### 4. Operational Excellence
-   **Automation:** The entire transcoding workflow can be automated. A common pattern is to use an S3 event notification to trigger a [[Lambda]] function, which then starts a MediaConvert job.