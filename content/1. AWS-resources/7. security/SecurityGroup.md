# Security Groups

> [!NOTE] What is a Security Group?
> A security group acts as a virtual firewall for your EC2 instances to control inbound and outbound traffic. It is a fundamental piece of network security in AWS.

---

## I. Core Concepts

-   **Firewall for EC2:** A security group is essentially a firewall that controls traffic at the instance level. It sits "in front" of the EC2 instance's Elastic Network Interface (ENI).
-   **Allow Rules Only:** Security groups only support **allow** rules. You cannot create deny rules. By default, all inbound traffic is denied and all outbound traffic is allowed.
-   **Stateful:** Security groups are stateful. This means if you send a request from your instance, the response traffic for that request is automatically allowed back in, regardless of inbound security group rules.
-   **Scope:** Security groups are associated with a VPC and are bound to a specific AWS Region.

---

## II. Rule Configuration

-   **Sources/Destinations:** Rules can reference:
    -   An IP address or a CIDR block (e.g., `203.0.113.1/32`).
    -   **Another security group** in the same VPC. This is a powerful feature that allows you to create tiered security architectures (e.g., allowing traffic from your "WebApp-SG" to your "Database-SG").
-   **Ports and Protocols:** You define rules based on protocols (TCP, UDP, ICMP) and port ranges.
-   **Inbound vs. Outbound:** You configure inbound and outbound rules separately.

---

## III. Best Practices & Common Scenarios

-   **Separate SSH Access:** It is a best practice to create a separate security group specifically for SSH (or RDP) access and limit the source IP range to only trusted addresses.
-   **One-to-Many:** A single security group can be attached to multiple EC2 instances.
-   **Troubleshooting:**
    -   **Connection Timeout:** If you get a connection timeout error when trying to connect to your instance, it is very likely a **security group issue** (or a Network ACL issue). The request is being dropped by the firewall.
    -   **Connection Refused:** If you get a connection refused error, it means your traffic reached the instance, but there was no application running on the specified port to accept the connection. This is an **application or server error**, not a security group issue.

### Default Security Group Behavior

-   **Inbound:** All inbound traffic is blocked by default.
-   **Outbound:** All outbound traffic is allowed by default.