![[Pasted image 20221030221245.png]]
# Amazon Machine Image (AMI)

> [!NOTE] What is an AMI?
> An Amazon Machine Image (AMI) is a pre-configured template for your EC2 instances. It packages the operating system, software applications, and any required configurations. Think of it as a "master image" or a "blueprint" for launching new servers.

---

## I. Core Concepts

An AMI includes the following:
-   A template for the **root volume** for the instance (e.g., an operating system, an application server).
-   **Launch permissions** that control which AWS accounts can use the AMI to launch instances.
-   A **block device mapping** that specifies the volumes to attach to the instance when it's launched.

### Why Use a Custom AMI?

While AWS provides many standard AMIs (for Amazon Linux, Ubuntu, Windows, etc.), creating your own custom AMI ("golden image") is a best practice for several reasons:
-   **Faster Boot Times:** Pre-installing your applications, libraries, and dependencies into the AMI means instances launch much faster, as there's no need to run lengthy setup scripts. This is critical for auto-scaling scenarios.
-   **Security Hardening:** You can create a base image that is patched, hardened, and configured according to your organization's security standards. This ensures all new instances start from a secure and compliant baseline.
-   **Consistency & Repeatability:** Guarantees that every instance launched from the AMI is identical, reducing configuration drift and simplifying troubleshooting.
-   **Cost Management:** You can pre-configure software that might have complex licensing to ensure compliance.

---

## II. Creating and Managing AMIs

### How to Create a Custom AMI
1.  **Launch an Instance:** Start a standard [[EC2]] instance from a base AMI.
2.  **Customize:** Connect to the instance and install your software, run updates, and configure any necessary settings.
3.  **Stop the Instance (Recommended):** To ensure file system integrity, it's best to stop the instance before creating the image. This prevents data from being in a transient state.
4.  **Create Image:** From the EC2 console, select the instance and choose "Create Image". This process creates an AMI and an associated [[EBS & EFS|EBS Snapshot]] of the instance's root volume.
    > [!WARNING] The AMI is dependent on its underlying EBS Snapshot. If you delete the snapshot, the AMI will become unusable.
5.  **Launch New Instances:** You can now launch new EC2 instances using your custom AMI.

### AMI Lifecycle & Geography
-   **Region-Specific:** AMIs are created and exist within a specific AWS Region.
-   **Copying AMIs:** To use an AMI in a different region, you must explicitly copy it to that region. This is a common task for disaster recovery planning or for deploying applications globally.

The solo founder at a tech startup has just created a brand new AWS account. The founder has provisioned an Amazon EC2 instance 1A which is running in AWS Region A. Later, he takes a snapshot of the instance 1A and then creates a new Amazon Machine Image (AMI) in Region A from this snapshot. This AMI is then copied into another Region B. The founder provisions an instance 1B in Region B using this new AMI in Region B.

At this point in time, what entities exist in Region B?

1 Amazon EC2 instance, 1 AMI and 1 snapshot exist in Region B


An Amazon Machine Image (AMI) provides the information required to launch an instance. You must specify an AMI when you launch an instance. When the new AMI is copied from Region A into Region B, it automatically creates a snapshot in Region B because AMIs are based on the underlying snapshots. Further, an instance is created from this AMI in Region B. Hence, we have 1 Amazon EC2 instance, 1 AMI and 1 snapshot in Region B.

Amazon Machine Image (AMI) Overview: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q41-i1.jpg)

---

## III. Sharing and Using AMIs

### Sharing AMIs
You can keep your AMIs private or share them with:
-   **Specific AWS Accounts:** For sharing within your organization or with partners.
-   **The Public:** Making your AMI available to all AWS users via the AWS Marketplace.

### AWS Marketplace AMIs
-   A digital catalog where you can find, buy, and sell software that runs on AWS.
-   Many vendors offer their software packaged as AMIs, which can simplify deployment.
-   These AMIs can be free, have an associated hourly fee, or follow a Bring-Your-Own-License (BYOL) model.
-   > [!IMPORTANT] Always use AMIs from trusted and verified publishers. A malicious AMI could contain security vulnerabilities or malware.

### Copying AMIs with Billing Products
-   You **cannot** directly copy an AMI from the Marketplace that has an associated billing product (e.g., a paid Windows or Red Hat AMI).
-   **Workaround:** To replicate such an instance, you must first launch an instance from the Marketplace AMI in the target account/region, and then create a new custom AMI from that running instance.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Infrastructure as Code:** Use tools like **EC2 Image Builder** to automate the creation, patching, and testing of your AMIs. This creates a repeatable and version-controlled pipeline for your "golden images."
-   **Standardization:** Using custom AMIs ensures that all deployed instances adhere to a single, well-defined standard, simplifying management and operations.

### 2. Security
-   **Golden Image Pipeline:** An automated pipeline that regularly patches your base AMIs and runs security scans is a core security best practice. This ensures that new instances are never launched with known vulnerabilities.
-   **Reduced Attack Surface:** By pre-configuring and hardening your AMIs, you can remove unnecessary software and lock down configurations, reducing the potential attack surface.

### 3. Reliability
-   **Faster Recovery:** In an auto-scaling scenario, being able to launch a fully configured instance quickly from an AMI is crucial for maintaining application availability and recovering from failures.

### 4. Performance Efficiency
-   **Optimized Boot Times:** Pre-baking your application into an AMI significantly improves the time-to-service for new instances, which is critical for scaling out quickly to meet performance demands.

### 5. Cost Optimization
-   **License Management:** For software with specific licensing requirements, using a custom AMI can help ensure you are deploying it in a compliant and cost-effective manner.