![[Pasted image 20221101164642.png]]
# Amazon ElastiCache (for Redis & Memcached)

> [!NOTE] What is ElastiCache?
> Amazon ElastiCache is a fully managed in-memory data store and caching service. It improves the performance of web applications by allowing you to retrieve information from fast, managed, in-memory caches, instead of relying entirely on slower disk-based databases.

**Core Problem Solved:** ElastiCache reduces database load and improves application latency by providing a high-throughput, low-latency caching layer. It offloads read traffic from your primary database, serving frequently accessed data directly from memory.

---
Amazon ElastiCache for Memcached is a Memcached-compatible in-memory key-value store service that can be used as a cache or a data store. Amazon ElastiCache for Memcached is a great choice for implementing an in-memory cache to decrease access latency, increase throughput, and ease the load off your relational or NoSQL database.

Amazon ElastiCache Memcached **cannot be used as a cache to serve static content from Amazon S3, so both these options are incorrect.**


## I. Supported Engines: Redis vs. Memcached

ElastiCache supports two popular open-source in-memory caching engines. Choosing the right one is critical.

| Feature | Amazon ElastiCache for Redis | Amazon ElastiCache for Memcached |
| :--- | :--- | :--- |
| **Data Types** | **Advanced:** Strings, Lists, Sets, Hashes, Sorted Sets, Bitmaps, HyperLogLogs. | **Simple:** Key-value store (strings only). |
| **High Availability** | **Yes:** Supports Multi-AZ with automatic failover from a primary to a replica node. | **No:** No native failover. A node failure results in data loss for that node. |
| **Persistence** | **Yes:** Can persist data to disk with snapshots (AOF), allowing for backup and restore. | **No:** Purely an in-memory store. Data is lost on restart or failure. |
| **Replication** | **Yes:** Supports read replicas to scale read traffic. | **No:** Data is sharded (partitioned) across multiple nodes, not replicated. |
| **Pub/Sub** | **Yes:** Built-in publish/subscribe messaging capabilities. | No. |
| **Use Case** | Complex caching, session storage, real-time leaderboards, message brokering, geospatial indexing. | Simple, multi-threaded caching of objects (e.g., database query results). |
| **Multi-threading**| Primarily single-threaded. | **Multi-threaded**, can handle more I/O per node. |

> [!TIP]
> **Choose Redis** for advanced data structures, high availability, and persistence requirements.
> **Choose Memcached** for the simplest caching models where you just need to cache strings and can tolerate data loss.
> For the SAA-C03 exam, **Redis is almost always the preferred answer** due to its richer feature set and reliability options.

---

## II. Caching Strategies & Patterns

How you load and manage data in your cache is key to its effectiveness.

1.  **Lazy Loading (Cache-Aside):**
    -   **How it works:** The application first requests data from the cache. If it's a **cache miss** (data is not in the cache), the application reads the data from the database and then writes it into the cache for subsequent requests.
    -   **Pro:** Only requested data is cached. Node failures are not fatal (just more cache misses).
    -   **Con:** Initial requests suffer a latency penalty (cache miss). Data can become **stale** if the underlying database is updated directly.

    ![[Pasted image 20250724100404.png]]

2.  **Write-Through:**
    -   **How it works:** The application writes new data to the cache **and** the database at the same time.
    -   **Pro:** Data in the cache is never stale.
    -   **Con:** Every write operation has higher latency because it has to write to two systems.

3.  **Session Store:**
    -   **How it works:** Store temporary user session data (e.g., shopping carts, user login information) in the cache with a **Time-to-Live (TTL)**.
    -   **Benefit:** Fast access to session data without burdening the database. The cache automatically evicts old session data when the TTL expires.

---

DONT USE FOR STORE **database queries**
ElastiCache is effective for read-heavy workloads, it’s not designed for durable transactional writes. Caching transactional data—especially before it is persisted in a database—risks data loss if the cache node fails. In addition, caching will not prevent database connection saturation under write-heavy load. This approach does not solve the scalability issues related to timeouts during concurrent write operations.


## III. Security

-   **Network Isolation:** ElastiCache clusters are deployed within a VPC and access is controlled by **Security Groups**.
-   **Encryption in Transit:** Both Redis and Memcached support TLS encryption for data moving between the application and the cache cluster.
-   **Encryption at Rest:** Both engines support encryption of data on disk (for Redis persistence) and in-memory.
-   **Authentication:**
    -   **Redis AUTH:** You can require a password (token) to connect to a Redis cluster.
    -   **Memcached:** Supports SASL-based authentication.
-   > [!IMPORTANT]
    > ElastiCache does **not** use [[IAM - Identities]] for database authentication. IAM is only used to manage the ElastiCache service itself (e.g., creating/deleting clusters).

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Fully Managed:** AWS handles patching, monitoring, and failure recovery, reducing the operational burden on your team.
-   **Monitoring:** Integrates with CloudWatch to provide detailed metrics on CPU utilization, memory usage, cache hits/misses, and more.

### 2. Security
-   **Defense in Depth:** Use VPC security groups as a firewall, enable TLS for in-transit encryption, and use Redis AUTH or SASL for an additional layer of authentication.

### 3. Reliability
-   **Redis Multi-AZ:** For high availability, deploy Redis with Multi-AZ enabled. ElastiCache will automatically replicate data and fail over to a standby replica if the primary node fails.
-   **Backup and Restore (Redis):** Regularly schedule snapshots of your Redis cluster to protect against data loss.

### 4. Performance Efficiency
-   **In-Memory Performance:** Delivers sub-millisecond latency, drastically improving application performance and reducing database load.
-   **Read Scaling (Redis):** Use read replicas to scale read traffic horizontally.
-   **Sharding (Memcached):** Distribute data across multiple nodes to scale horizontally.

### 5. Cost Optimization
-   **Right-Sizing:** Choose the appropriate node type and number of nodes for your workload to avoid overprovisioning.
-   **Offload Database:** By caching frequently accessed data, you can often provision a smaller, less expensive database instance.