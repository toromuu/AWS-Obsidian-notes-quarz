![[Pasted image 20221031104435.png]]
# AWS Snow Family

> [!NOTE] What is the AWS Snow Family?
> The AWS Snow Family is a collection of physical devices that help you migrate large amounts of data into and out of AWS, or run compute workloads in edge locations with limited or no network connectivity. These devices are secure, ruggedized, and owned and managed by AWS.

**Core Problem Solved:**
1.  **Large-Scale Data Transfer:** Moving terabytes or petabytes of data over the internet is slow, expensive, and can take weeks or months. The Snow Family provides an offline data transfer solution that is fast and cost-effective.
2.  **Edge Computing:** For locations with intermittent connectivity or where low-latency processing is required (like factories, ships, or remote industrial sites), Snow Family devices provide local storage and compute capabilities.

---

## I. Members of the Snow Family

### 1. AWS Snowcone
-   **Description:** The smallest member of the family. A portable, rugged, and secure device for edge computing and data transfer.
-   **Capacity:** 8 TB of usable HDD storage or 14 TB of usable SSD storage.
-   **Compute:** 2 vCPUs, 4 GB of memory.
-   **Use Cases:** Ideal for use in space-constrained environments or where portability is key. Common in IoT, drones, and remote vehicle use cases. It has built-in support for AWS [[DataSync]].

### 2. AWS Snowball Edge
Comes in two main options:
-   **Snowball Edge Storage Optimized:**
    -   **Description:** Designed for large-scale data migrations and recurring transfer workflows, as well as local storage and compute.
    -   **Capacity:** 80 TB of usable HDD storage.
    -   **Compute:** 40 vCPUs, 80 GB of memory.
    -   **Use Cases:** Large data migrations, data center decommissioning, and as a local data lake.
-   **Snowball Edge Compute Optimized:**
    -   **Description:** Provides powerful compute resources for use in disconnected or harsh environments.
    -   **Capacity:** 42 TB of usable NVMe SSD storage.
    -   **Compute:** 104 vCPUs, 416 GB of memory, and an optional NVIDIA Tesla V100 GPU.
    -   **Use Cases:** Full-motion video analysis, machine learning at the edge, and running compute-intensive applications in remote locations.

### 3. AWS Snowmobile
-   **Description:** An exabyte-scale data transfer service used to move extremely large amounts of data to AWS. It is a 45-foot long ruggedized shipping container, pulled by a semi-trailer truck.
-   **Capacity:** Up to 100 PB per Snowmobile.
-   **Use Case:** The ultimate solution for massive data center migrations, capable of moving entire data centers to the cloud in weeks instead of years.

---

## II. The Data Transfer Process

1.  **Request Device:** You request a Snow Family device from the AWS Console, specifying your job details and S3 bucket.
2.  **Device Arrives:** AWS ships the device to your location. The Snowball has an E-ink shipping label for easy tracking and return.
3.  **Connect & Transfer:** You connect the device to your local network and use the AWS OpsHub for Snow Family application or the Snowball client to transfer data onto the device.
4.  **Device Returns:** The E-ink label automatically updates with the return address. You ship the device back to AWS.
5.  **Data Ingest:** Once the device arrives at an AWS facility, the data is securely transferred into your designated S3 bucket.
6.  **Secure Wipe:** After the data transfer is complete, the device is erased according to NIST 800-88 standards.

![[Pasted image 20250725130010.png]]



You can't move data directly from AWS Snowball into Amazon S3 Glacier, you need to go through Amazon S3 first, and then use a lifecycle policy. So this option is correct.


---

## III. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Hardware:** AWS manages the hardware, logistics, and security of the devices, reducing your operational burden.
-   **Simplified Workflow:** The AWS OpsHub application provides a simple graphical interface for managing the devices and launching services.

### 2. Security
-   **Tamper-Resistant Enclosure:** The devices are housed in ruggedized, tamper-resistant cases.
-   **End-to-End Encryption:** All data written to a Snow device is automatically encrypted with 256-bit encryption keys that you manage using the AWS Key Management Service (KMS).
-   **Trusted Platform Module (TPM):** The devices have a TPM chip that provides a hardware root of trust and detects any unauthorized modifications.

### 3. Reliability
-   **Ruggedized:** Built to withstand harsh environmental conditions.
-   **Offline Transfer:** Provides a reliable data transfer mechanism that is not dependent on network quality or availability.

### 4. Performance Efficiency
-   **High-Speed Transfer:** For large datasets, transferring data via a Snow device is significantly faster than transferring it over the internet.
-   **Local Compute:** Running compute jobs locally on the device at the edge can dramatically reduce latency compared to sending data back to an AWS Region for processing.

### 5. Cost Optimization
-   **Reduced Network Costs:** Avoids the high costs associated with transferring large amounts of data over the internet.
-   **Pay-per-job:** You pay a service fee per data transfer job and for the number of days you use the device. For edge compute, you pay for the device usage on a per-day basis.