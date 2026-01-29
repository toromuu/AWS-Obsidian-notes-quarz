
![[Pasted image 20221030223457.png]]

## I. Core Concepts

> [!NOTE] What is EC2?
> Amazon Elastic Compute Cloud (EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is the foundation of the AWS ecosystem, allowing you to rent and manage virtual servers, known as **instances**.

An EC2 instance includes:
-   **Virtual Machine:** The server itself.
-   **Storage:** Elastic Block Store (EBS) for persistent virtual drives or Instance Store for temporary, high-performance storage.
-   **Networking:** Private and Public IPs, Security Groups, and Elastic Network Interfaces (ENIs).
-   **Scaling:** Integration with Auto Scaling Groups (ASG) to automatically adjust capacity.

---

### Instance Metadata (IMDS)

You can query instance metadata (like its ID, IP address, or IAM role) from within the instance itself.
-   **Endpoint:** `http://169.254.169.254/latest/meta-data/`
-   > [!IMPORTANT] Security Best Practice
    > Always use and enforce **Instance Metadata Service Version 2 (IMDSv2)**. It provides enhanced protection against common vulnerabilities by using session-oriented requests.

### User Data
A script that is automatically executed when an instance is first launched. It's used for bootstrapping, such as installing software, applying patches, or configuring the instance.

## II. Purchasing Options

> [!TIP] For the Exam
> Understanding which purchasing option to use for a given scenario is a very common exam topic. Focus on the trade-offs between cost, flexibility, and commitment.

1.  **On-Demand**
    -   **Use Case:** Spiky, unpredictable workloads or for initial development and testing.
    -   **Pricing:** Pay by the second with no long-term commitment or upfront costs. It is the most expensive but also the most flexible option.
    -   *Analogy: Hailing a taxi. You pay the full fare for exactly how long you need it.*

2.  **Savings Plans (Modern & Recommended)**
    -   **Use Case:** For stable, predictable workloads where you can commit to a certain level of compute usage.
    -   **Pricing:** Commit to a certain amount of compute usage (e.g., $10/hour) for a 1 or 3-year term to receive a significant discount over On-Demand.
    -   **Types:**
        -   **Compute Savings Plans (Most Flexible):** The discount applies automatically to EC2 instances regardless of region, instance family, OS, or tenancy. It also applies to Fargate and Lambda usage.
        -   **EC2 Instance Savings Plans (Highest Discount):** Commit to a specific instance family in a specific region (e.g., m5 in us-east-1). This offers the biggest discount but is less flexible.
    -   *Analogy: A cell phone plan. You commit to a monthly payment and get a much lower rate for your usage.*

3.  **Reserved Instances (RI)**
    -   **Use Case:** Similar to Savings Plans, but can also provide a **capacity reservation** in a specific Availability Zone.
    -   **Pricing:** Commit to a 1 or 3-year term for a specific instance type.
    -   **Types:**
        -   **Standard RI:** Best discount, but you cannot change the instance family.
        -   **Convertible RI:** Lower discount, but you can change the instance family, OS, or tenancy.
        -   **Scheduled RI (Legacy):** For workloads that run on a recurring schedule. Less common now.
    -   > [!NOTE] While still available, **Savings Plans have largely replaced RIs** for most use cases due to their increased flexibility. Use RIs primarily when you need a firm capacity reservation.

4.  **Spot Instances**
    -   **Use Case:** For fault-tolerant, stateless, or flexible workloads like batch processing, data analysis, or CI/CD jobs.
    -   **Pricing:** Request spare EC2 capacity for up to a 90% discount over On-Demand. The price fluctuates with supply and demand.
    -   **Interruption Model:** AWS can reclaim the instance with a **2-minute warning**. Your application must be able to handle this interruption gracefully. You can configure the instance to be **stopped**, **terminated**, or **hibernated**.
    -   **Spot Blocks:** Request a Spot instance for a defined duration (1 to 6 hours) without interruption.
    -   *Analogy: Bidding on a standby airline ticket. It's incredibly cheap, but you might get bumped off the flight.*

	Amazon EC2 instance types: 
	
	![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q21-i1.jpg)
	

By working with Amazon EC2 to manage your instances from the moment you launch them through their termination, you ensure that your customers have the best possible experience with the applications or sites that you host on your instances. The following illustration represents the transitions between instance states. Notice that you can’t stop and start an instance store-backed instance:

![](https://media.tutorialsdojo.com/instance_lifecycle.png)

Below are the valid EC2 lifecycle instance states:

**`pending`** – The instance is preparing to enter the running state. An instance enters the pending state when it launches for the first time, or when it is restarted after being in the stopped state.

**`running`** – The instance is running and ready for use.

**`stopping`** – The instance is preparing to be stopped. Take note that you will not billed if it is preparing to stop however, you will still be billed if it is just preparing to hibernate.

**`stopped`** – The instance is shut down and cannot be used. The instance can be restarted at any time.

**`shutting-down`** – The instance is preparing to be terminated.

**`terminated`** – The instance has been permanently deleted and cannot be restarted. Take note that Reserved Instances that applied to terminated instances are **_still billed_** until the end of their term according to their payment option.

The option that says: **You will be billed when your On-Demand instance is preparing to hibernate with a `stopping` state** is correct because when the instance state is **`stopping`**, you will not billed if it is preparing to stop however, you **will still be billed** if it is just preparing to hibernate.

The option that says: **You will be billed when your Reserved instance is in `terminated` state** is correct because Reserved Instances that applied to terminated instances are still billed until the end of their term according to their payment option. I actually raised a pull-request to Amazon team about the billing conditions for Reserved Instances, which has been approved and reflected on your official AWS Documentation: [https://github.com/awsdocs/amazon-ec2-user-guide/pull/45](https://github.com/awsdocs/amazon-ec2-user-guide/pull/45)
5.  **Dedicated Hosting**
    -   **Dedicated Instances:** Instances run on hardware dedicated to a single customer account. You may share hardware with other instances from the *same* account. Billed per instance.
    -   **Dedicated Hosts:** You get an entire physical server dedicated to your use. Provides visibility into sockets and cores, which is essential for "Bring Your Own License" (BYOL) scenarios or for meeting strict compliance requirements. Billed per host.
    -   *Analogy: Renting a private floor in a hotel (Dedicated Instance) vs. renting the entire hotel building (Dedicated Host).*

	![[Pasted image 20221101164159.png]]

### EC2 Fleet
-   An API that allows you to provision capacity across different purchasing options (On-Demand, RI, Spot) with a single request.
-   It attempts to meet your target capacity by launching instances based on your defined priorities and allocation strategies (e.g., `lowest-price` or `capacity-optimized`).
-   **Supports multi-AZ but not multi-region.**

## III. Instance Families

| Family | Mnemonic | Use Case |
| :--- | :--- | :--- |
| `T` | Tiny / Turbo | Burstable, general-purpose (web servers, dev environments) |
| `M` | Main / Most | General-purpose, balanced CPU/memory (most applications) |
| `C` | Compute | Compute-optimized (CPU-intensive tasks, batch processing, ML) |
| `R` | RAM | Memory-optimized (in-memory databases, caches like Redis) |
| `I` | I/O | Storage-optimized for high IOPS (NoSQL DBs, data warehousing) |
| `G`/`P` | Graphics / Parallel | GPU-based for ML, AI, graphics rendering |
| `X`/`U` | X-treme Memory | Extreme memory for SAP HANA, large in-memory DBs |
| `F` | FPGA | Hardware acceleration via Field-Programmable Gate Arrays |

> [!TIP] Price-Performance with Graviton
> For the exam, always consider **AWS Graviton (ARM-based) processors** (e.g., `m7g`, `c7g`, `r7g`). They often provide significantly better price-performance over traditional x86 instances for a wide variety of workloads.

## IV. Amazon Machine Images (AMI)

> [!NOTE]
> An AMI is a template that contains the software configuration (operating system, application server, and applications) required to launch your instance.

-   **Why create a custom AMI?**
    -   **Faster Boot Times:** Pre-install and pre-configure your applications.
    -   **Security:** Create a "golden image" that is hardened and patched according to your security standards.
    -   **Consistency:** Ensure all launched instances are identical.
-   **Key Facts:**
    -   AMIs are stored in S3 and are specific to a **region**. You must copy an AMI to another region to use it there.
    -   You can share your custom AMIs with other AWS accounts.
    -   You cannot copy an AMI that has an associated billing product (e.g., a Windows or Marketplace AMI). You must first launch an instance from it and then create a new AMI from that instance.

## V. Placement Groups

A logical grouping of instances that influences their physical placement on the underlying hardware.

> [!IMPORTANT]
> Choosing the right placement group is key for either high performance or high availability.

1.  **Cluster**
    -   **Goal:** Low latency, high network throughput.
    -   **Placement:** Packs instances close together on the same rack in a **single AZ**.
    -   **Use Case:** High-Performance Computing (HPC), tightly-coupled applications.
    -   **Risk:** A single hardware failure (the rack) can impact all instances.
	    -
	![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q23-i1.jpg)
2.  **Spread**
    -   **Goal:** High availability, reduce correlated failures.
    -   **Placement:** Spreads each instance across different physical racks. Can span multiple AZs.
    -   **Use Case:** Critical applications, databases, workloads that need maximum resilience.
    -   **Limit:** Maximum of 7 running instances per AZ per group.
	
	![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q23-i3.jpg)

3.  **Partition**
    -   **Goal:** Balance between performance and availability.
    -   **Placement:** Spreads instances across multiple partitions (racks) within one or more AZs.
    -   **Use Case:** Distributed, partition-aware workloads like Kafka, Cassandra, HDFS. The application can see which partition an instance is in.
    -   **Benefit:** A hardware failure in one partition does not affect the others.
	
	![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q23-i2.jpg)
	



TYPE OF EC2 


The Spot Fleet selects the Spot Instance pools that meet your needs and launches Spot Instances to meet the target capacity for the fleet. By default, Spot Fleets are set to maintain target capacity by launching replacement instances after Spot Instances in the fleet are terminated.

A Spot Instance is an unused Amazon EC2 instance that is available for less than the On-Demand price. Spot Instances provide great cost efficiency, but we need to select an instance type in advance. In this case, we want to use the most cost-optimal option and leave the selection of the cheapest spot instance to a Spot Fleet request, which can be optimized with the `lowestPrice` strategy. So this is the correct option.

Key Spot Instance Concepts: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q49-i1.jpg)

A Spot Instance is an unused Amazon EC2 instance that is available for less than the On-Demand price. Because Spot Instances enable you to request unused Amazon EC2 instances at steep discounts, you can lower your Amazon EC2 costs significantly. The hourly price for a Spot Instance is called a Spot price. Only spot fleets can maintain target capacity by launching replacement instances after Spot Instances in the fleet are terminated, so spot instances, by themselves, are not the right fit for this use-case.

**Run the workload on Reserved Instances (RI)** - Reserved Instances are less cost-optimized than Spot Instances, and most efficient when used continuously. Here the workload is once a month, so this is not efficient.

**Run the workload on Dedicated Hosts** - Amazon EC2 Dedicated Hosts allow you to use your eligible software licenses from vendors such as Microsoft and Oracle on Amazon EC2 so that you get the flexibility and cost-effectiveness of using your licenses, but with the resiliency, simplicity, and elasticity of AWS. An Amazon EC2 Dedicated Host is a physical server fully dedicated for your use, so you can help address corporate compliance requirement. They're not particularly cost-efficient. So this option is not correct.

References:

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html#spot-fleet-allocation-strategy](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html#spot-fleet-allocation-strategy)


## VI. Elastic Network Interface (ENI)

A virtual network card that can be attached to an EC2 instance.
-   **Key Attributes:**
    -   Bound to a specific **Availability Zone**.
    -   Has a primary private IPv4 address.
    -   Can have secondary private IPv4 addresses.
    -   Can have one Elastic IP (public IPv4) address.
    -   Has a MAC address.
    -   Associated with one or more Security Groups.
-   **Use Case: High Availability**
    -   You can pre-configure an ENI and attach it to a primary instance. If that instance fails, you can quickly detach the ENI and attach it to a standby instance (`hot attach`).
    -   Because the IP addresses, MAC address, and security group memberships move with the ENI, traffic is redirected to the standby instance without needing DNS or route table changes.

## VII. EC2 Hibernate

-   `Stop`: The instance shuts down. Data on the root EBS volume is saved, but data in RAM is lost.
-   `Terminate`: The instance and its root EBS volume are deleted (by default).
-   `Hibernate`:
    -   The contents of the instance's RAM are saved to the root EBS volume.
    -   When the instance starts again, the RAM state is restored, allowing processes to resume where they left off.
    -   **Use Case:** For applications that take a long time to initialize.
    -   **Key Requirements:**
        -   The root volume **must be an encrypted EBS volume**.
        -   The instance RAM size must be less than 150 GB.
        -   Cannot be hibernated for more than 60 days.



**Use Amazon EC2 Instance Hibernate**

When you hibernate an instance, AWS signals the operating system to perform hibernation (suspend-to-disk). Hibernation saves the contents from the instance memory (RAM) to your Amazon EBS root volume. AWS then persists the instance's Amazon EBS root volume and any attached Amazon EBS data volumes.

When you start your instance:

The Amazon EBS root volume is restored to its previous state

The RAM contents are reloaded

The processes that were previously running on the instance are resumed

Previously attached data volumes are reattached and the instance retains its instance ID

Overview of Amazon EC2 hibernation: 

![](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/hibernation-flow.png)

 via - [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html)

By using Amazon EC2 hibernate, we have the capability to resume it at any point of time, with the application already launched, thus helping us cut the 3 minutes start time.

Incorrect options:

**Use Amazon EC2 User-Data** - Amazon EC2 instance user data is the data that you specified in the form of a configuration script while launching your instance. Here, the problem is that the application takes 3 minutes to launch, no matter what. EC2 user data won't help us because it's just here to help us execute a list of commands, not speed them up.

**Use Amazon EC2 Meta-Data** - Amazon EC2 instance metadata is data about your instance that you can use to configure or manage the running instance. Instance metadata is divided into categories, for example, host name, events, and security groups. The EC2 meta-data is a distractor and can only help us determine some metadata attributes on our EC2 instances.

**Create an Amazon Machine Image (AMI) and launch your Amazon EC2 instances from that** - An Amazon Machine Image (AMI) provides the information required to launch an instance. You must specify an AMI when you launch an instance. You can launch multiple instances from a single AMI when you need multiple instances with the same configuration. You can use different AMIs to launch instances when you need instances with different configurations.

Creating an AMI may help with all the system dependencies, but it won't help us with speeding up the application start time.

References:

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html)

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html)

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)


## VIII. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Infrastructure as Code:** Use CloudFormation or Terraform to define, version, and deploy your EC2 instances and related resources.
-   **Automated Patching:** Use **AWS Systems Manager Patch Manager** to automate OS patching for your EC2 fleet, reducing manual effort and ensuring compliance.
-   **Monitoring:** Deploy the **CloudWatch Agent** to collect detailed metrics (like memory usage, disk space) and logs for better observability.

### 2. Security
-   **IAM Roles:** **Never** store credentials on an EC2 instance. Always attach an IAM Role to grant the instance the specific permissions it needs.
-   **Security Groups:** Act as a stateful firewall for your instances. Follow the principle of least privilege by only opening the ports that are absolutely necessary. Reference other security groups as a source instead of hardcoding IP ranges.
-   **Encryption:** Encrypt EBS volumes (both root and data) using AWS KMS to protect data at rest. Enforce in-transit encryption with TLS.
-   **Patching:** Keep the OS and applications patched using AWS Systems Manager.

### 3. Reliability
-   **Design for Failure:** Use an Auto Scaling Group across multiple AZs to automatically replace failed instances and withstand an AZ failure.
-   **Backup and Restore:** Regularly take **EBS Snapshots** to back up your volumes. Automate this with **Data Lifecycle Manager (DLM)**.
-   **Failover:** Use ENIs or Elastic IPs to quickly redirect traffic to a standby instance in case of failure.

### 4. Performance Efficiency
-   **Right-Sizing:** Use **AWS Compute Optimizer** to analyze CloudWatch metrics and get recommendations for the optimal instance type for your workload.
-   **Processor Choice:** Evaluate **AWS Graviton (ARM)** processors for better price-performance.
-   **Placement:** Use **Cluster Placement Groups** for low-latency, high-throughput workloads.
-   **Storage:** Choose the right EBS volume type (e.g., `gp3` for general purpose, `io2` for high-performance databases) to meet your IOPS requirements without over-provisioning.

### 5. Cost Optimization
-   **Purchasing Model:** This is the biggest factor. Use **Savings Plans** or **Spot Instances** instead of On-Demand for all non-development workloads.
-   **Right-Sizing:** Don't pay for capacity you don't need. Continuously monitor and adjust instance sizes.
-   **Elasticity:** Use **Auto Scaling Groups** to scale your fleet in and out with demand, so you only pay for what you use.
-   **Elastic IPs:** Disassociate and release any Elastic IPs that are not attached to a running instance to avoid charges.


