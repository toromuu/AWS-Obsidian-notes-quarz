# Redis (in the context of AWS ElastiCache)

> [!NOTE] What is Redis?
> Redis (Remote Dictionary Server) is an open-source, in-memory, key-value data store. It is known for its performance, flexibility, and rich set of data structures. In AWS, it is offered as a fully managed service through [[ElastiCache & MemCache|Amazon ElastiCache for Redis]].

**Core Problem Solved:** Redis provides a high-performance, low-latency data store that can be used for a wide variety of use cases beyond simple caching, such as session management, real-time leaderboards, and messaging.

---

## I. Key Features of ElastiCache for Redis

When deployed via ElastiCache, Redis gains several managed features that are critical for production workloads.

-   **Multi-AZ with Automatic Failover:** You can create a primary Redis node and have ElastiCache automatically provision and maintain a synchronous standby replica in a different Availability Zone. If the primary fails, ElastiCache promotes the replica to primary with minimal downtime.
-   **Read Replicas:** You can create up to 5 read replicas to scale read traffic. This is ideal for read-heavy applications.
-   **Clustering (Sharding):** For write-heavy workloads or datasets larger than can fit on a single node, Redis Cluster mode partitions (shards) your data across multiple primary nodes. This allows you to scale writes horizontally.
-   **Backup and Restore:** ElastiCache can take snapshots of your Redis cluster and save them to S3. These can be used to restore a cluster or seed a new one.
-   **Data Persistence:** Unlike Memcached, Redis has options for data persistence (AOF - Append Only File) that allow it to recover data after a restart.

![[Pasted image 20250724132015.png]]

---

## II. Advanced Data Structures

The power of Redis lies in its support for advanced data structures, which sets it apart from simple key-value stores like Memcached.

-   **Strings:** The most basic Redis type.
-   **Lists:** A list of strings, sorted by insertion order. Can be used as a message queue.
-   **Sets:** An unordered collection of unique strings.
-   **Hashes:** A map between string fields and string values, perfect for storing objects.
-   **Sorted Sets:** A collection of unique strings where each member is associated with a score. The collection is ordered by this score. This is the key data structure for building **real-time leaderboards**.
-   **Geospatial:** Commands for storing and querying spatial data based on longitude and latitude.
-   **Bitmaps & HyperLogLogs:** For space-efficient counting of unique items.

---

## III. Common Use Cases & Patterns

| Use Case | Redis Feature Used | How it Works |
| :--- | :--- | :--- |
| **Caching** | Strings, Hashes, TTL | Store frequently accessed database query results or web page renders in memory with a Time-to-Live (TTL) to reduce database load. |
| **Session Store** | Hashes, TTL | Store user session data in a Redis Hash with a TTL. This is faster than using a database and can be shared across a fleet of web servers. |
| **Gaming Leaderboards** | **Sorted Sets** | Each player is a member of a Sorted Set, and their score is the score in the set. Redis automatically keeps the set sorted, making it trivial to get the top N players. |
| **Real-Time Analytics** | Sets, Hashes | Use Redis to rapidly ingest and process real-time data before it's persisted to a durable database. |
| **Pub/Sub & Queuing** | Lists (for basic queues), Pub/Sub commands | Use Redis's `PUBLISH` and `SUBSCRIBE` commands for simple messaging, or its List `LPUSH`/`RPOP` commands for a basic FIFO queue. |

---

## IV. Security in ElastiCache for Redis

-   **Network Isolation:** Deployed in a VPC, access controlled by Security Groups.
-   **Encryption in Transit:** Use TLS to encrypt all communication between your application and the Redis cluster.
-- **Encryption at Rest:** Encrypts data on disk and in memory using KMS.
-   **Redis AUTH:** A mandatory feature in ElastiCache that requires clients to provide a password (token) before they can execute commands. This provides an additional layer of security on top of the network controls.

> [!IMPORTANT]
> Like all ElastiCache engines, Redis does **not** use IAM for database authentication. IAM is only for managing the service itself.






**Redis `AUTH`** command can improve data security by requiring the user to enter a password before they are granted permission to execute Redis commands on a password-protected Redis server.

Hence, the correct answer is: **Authenticate the users using Redis AUTH by creating a new Redis Cluster with both the `--transit-encryption-enabled` and `--auth-token` parameters enabled.**

To require that users enter a password on a password-protected Redis server, include the parameter `**--auth-token**` with the correct password when you create your replication group or cluster and on all subsequent commands to the replication group or cluster.

![ElastiCache Redis Secure Compliant](https://media.tutorialsdojo.com/ElastiCache-Redis-Secure-Compliant.png)