 # EC2 Instance Store

> [!NOTE] What is an Instance Store?
> An EC2 Instance Store provides temporary, block-level storage for an [[EC2]] instance. It is a disk that is physically attached to the host computer. This co-location results in very high I/O performance, making it ideal for temporary storage of information that changes frequently, such as buffers, caches, or scratch data.

**Core Problem Solved:** Instance Stores provide the lowest-latency, highest I/O performance storage available to an EC2 instance, solving the need for high-speed temporary storage.


An instance store provides temporary block-level storage for your instance. This storage is located on disks that are physically attached to the host instance. Instance store is ideal for the temporary storage of information that changes frequently such as buffers, caches, scratch data, and other temporary content, or for data that is replicated across a fleet of instances, such as a load-balanced pool of web servers. Instance store volumes are included as part of the instance's usage cost.


![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q43-i1.jpg)
 [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)

---

## I. Key Characteristics & Lifecycle

-   **Ephemeral Storage:** The most critical concept to understand is that instance store data is **temporary**. The data persists only for the lifetime of the instance.
    -   Data is **LOST** if the instance is **stopped**, **terminated**, or if the underlying host drive fails.
    -   Data **SURVIVES** a **reboot**.
-   **Physically Attached:** Unlike [[EBS & EFS|EBS]], which is network-attached storage, instance stores are physically connected to the host machine, which is why they offer such high performance.
-   **Fixed Size:** The size of the instance store is determined by the instance type and cannot be resized.
-   **No Snapshots:** There is no snapshotting capability like with EBS. You are responsible for backing up and replicating any data you need to keep.

![[Pasted image 20250724125510.png]]

---

## II. Use Cases

Instance stores are ideal for scenarios where data is transient or already replicated elsewhere.

-   **Caches & Buffers:** Perfect for caching layers or buffering data in a processing pipeline (e.g., for a distributed web crawler).
-   **Scratch Data:** Temporary space for applications that need to process large datasets (e.g., media transcoding, scientific simulations).
-   **Replicated Data:** Storing data that is already replicated across a fleet of instances, such as a distributed, fault-tolerant database like Apache Cassandra or a search index like Elasticsearch. If one node fails, the data can be recovered from other nodes in the cluster.

> [!IMPORTANT]
> Never use an instance store for durable, long-term storage of critical data. If you need data to persist when an instance is stopped, you **must** use [[EBS & EFS|EBS]] or [[S3]].

---

## III. Instance Store vs. EBS

| Feature | EC2 Instance Store | Amazon EBS |
| :--- | :--- | :--- |
| **Storage Type** | **Temporary** (Ephemeral) Block Storage | **Persistent** Block Storage |
| **Location** | Physically attached to the host | Network-attached |
| **Performance** | **Very High** IOPS, **Low** Latency | High IOPS, Low Latency (but higher than instance store) |
| **Persistence** | Data lost on stop, terminate, or host failure | Data persists independently of the instance |
| **Resizing** | Cannot be resized | Can be resized |
| **Snapshots** | No | Yes (to S3) |
| **Cost** | Included in the instance price | Billed separately for provisioned GB/month |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Automation:** Because data is ephemeral, you must have robust automation for backing up or replicating critical data from the instance store to a durable location like S3 or EBS if needed.

### 2. Security
-   **Encryption:** Data on modern instance stores with NVMe SSDs is encrypted at rest by default.
-   **Network Isolation:** Like any EC2 component, access is controlled via Security Groups within your VPC.

### 3. Reliability
-   **Design for Failure:** This is the most important pillar for instance stores. Your architecture **must** assume that the data on any given instance store can be lost at any time.
-   **Replication:** Achieve reliability by replicating data across multiple instances in different Availability Zones. Do not rely on a single instance store for any critical data.

### 4. Performance Efficiency
-   **Highest Performance:** Use instance stores when your application requires the absolute lowest latency and highest I/O throughput possible from your EC2 instances.
-   **Right-Sizing:** Select an instance type that provides the amount of instance store volume and performance characteristics that match your workload's needs.

### 5. Cost Optimization
-   **No Additional Cost:** The cost of the instance store is included in the price of the EC2 instance. This can be cost-effective for workloads that generate large amounts of temporary data, as you don't pay for separate EBS volumes.
-   **Avoid for Long-Term Storage:** Using an instance store for data that needs to be durable is a false economy, as the cost of building complex backup and replication logic will outweigh the savings.