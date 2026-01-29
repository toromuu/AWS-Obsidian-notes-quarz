# AWS Network Firewall

![[Pasted image 20221102200252.png]]

> [!NOTE] What is AWS Network Firewall?
> AWS Network Firewall is a stateful, managed network firewall and intrusion detection and prevention service for your virtual private cloud (VPC).

> [!TIP] TLDR
> A managed, stateful firewall to protect your entire VPC.

---

## I. Core Concepts

-   **Stateful Inspection:** The firewall remembers the context of network connections, allowing it to make more intelligent filtering decisions.
-   **High Availability:** Deployed across multiple Availability Zones by default to ensure high availability.
-   **Scalability:** Automatically scales with your network traffic.

---

## II. Key Features & Rule Groups

Network Firewall uses rule groups to define its filtering behavior. You can create thousands of rules.

### 1. Stateful Rule Groups
-   **Protocol Rules:** Filter based on protocol (TCP, UDP, ICMP), source/destination IP, and source/destination port.
-   **Domain List Groups:** Filter outbound traffic based on domain names (e.g., allow traffic to `*.example.com` but block everything else). Supports pattern matching.
-   **General Pattern Matching:** Use regular expressions (regex) for fine-grained control over traffic patterns.

### 2. Stateless Rule Groups
-   Process packets in isolation, without regard to the state of the connection.
-   Used for high-speed, straightforward filtering based on IP, port, and protocol.

### 3. Intrusion Prevention System (IPS)
-   **Active Flow Inspection:** Provides active, inline inspection of traffic.
-   **Managed Threat Signatures:** Uses managed rule sets (updated by AWS and its partners) to protect against known vulnerabilities, exploits, and other common threats.

---

## III. Rule Actions

For any given rule, you can define one of the following actions:

-   **Pass:** Allow the traffic to pass through.
-   **Drop:** Silently drop the traffic.
-   **Alert:** Allow the traffic to pass but generate an alert log.

---

## IV. Logging and Monitoring

-   Network Firewall can send detailed logs of traffic and alerts to:
    -   Amazon S3
    -   Amazon CloudWatch Logs
    -   Amazon Kinesis Data Firehose