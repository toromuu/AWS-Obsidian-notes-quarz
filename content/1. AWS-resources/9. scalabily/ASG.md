# Auto Scaling Group (ASG)

![[Pasted image 20221101113842.png]]

> [!NOTE] What is an Auto Scaling Group?
> An Auto Scaling group contains a collection of Amazon EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management.

> [!TIP] TLDR
> An ASG automatically adjusts the number of EC2 instances in a group to meet demand. It can scale horizontally (out and in) based on metrics, schedules, or health checks.

---

## I. Core Concepts

-   **Horizontal Scaling:** ASGs add (scale-out) or remove (scale-in) EC2 instances to handle changes in application load.
-   **Desired, Minimum, Maximum Capacity:**
    -   **Desired Capacity:** The number of instances the ASG attempts to maintain at all times.
    -   **Minimum Capacity:** The smallest number of instances the ASG will have.
    -   **Maximum Capacity:** The largest number of instances the ASG can scale out to.
-   **Health Checks:** ASGs perform health checks to ensure instances are running correctly. If an instance is found to be unhealthy, the ASG will terminate it and launch a replacement.
    -   **EC2 Health Checks:** Monitor the status of the underlying EC2 instance (default).
    -   **ELB Health Checks:** Monitor the health of the application running on the instance, as determined by the attached Elastic Load Balancer. This is generally more effective.
-   **Load Balancer Integration:** ASGs can automatically register new instances with an attached Elastic Load Balancer (ELB) and de-register them upon termination.

---

## II. Launch Configurations vs. Launch Templates

To launch instances, an ASG needs a configuration template.

| Feature | Launch Configuration (Legacy) | Launch Template (Modern & Recommended) |
| :--- | :--- | :--- |
| **Mutability** | **Immutable.** Cannot be edited. To change it, you must create a new one. | **Versioned.** You can create multiple versions of a template and modify existing ones. |
| **Instance Types**| Can only specify one instance type. | **Can mix multiple instance types and purchase options (On-Demand and Spot).** |
| **Advanced Features**| Limited. | Supports advanced features like T2/T3 Unlimited, dedicated hosts, and placement groups. |
| **Recommendation**| **Legacy.** Avoid using for new ASGs. | **The recommended and most flexible option as of 2025.** |

A template specifies:
-   Amazon Machine Image (AMI) ID
-   Instance Type
-   Key Pair
-   Security Groups
-   Block Device Mapping

---

## III. Scaling Policies

Scaling policies define *how* and *when* the ASG should scale.

| Policy Type | Description | Cooldown Period |
| :--- | :--- | :--- |
| **Target Tracking Scaling** | **(Recommended)** Adjusts the number of instances to keep a specific metric at a target value (e.g., "keep average CPU utilization at 50%"). | Not required, but can be configured. The policy continuously calculates the required capacity. |
| **Step Scaling** | Defines a set of scaling adjustments that vary based on the size of the alarm breach (e.g., if CPU > 70%, add 1 instance; if CPU > 90%, add 3 instances). | Required. A period of time after a scaling activity completes during which further scaling actions are paused. |
| **Simple Scaling** | A single adjustment in response to an alarm (e.g., if CPU > 70%, add 1 instance). | Required. Waits for the cooldown period to expire before responding to any other alarms. **Largely superseded by Step and Target Tracking policies.** |
| **Scheduled Scaling** | Scales at a specific time. Useful for predictable load changes (e.g., scaling out at 9 AM on weekdays). | Not applicable. |
| **Predictive Scaling** | **(Advanced)** Uses machine learning to predict future traffic and provision the right number of instances in advance. Often used in conjunction with Target Tracking. | Not applicable. |

---

## IV. Instance Lifecycle and Termination

-   **Instance States:** An instance can be put into a **Standby** state. While in standby, it is temporarily removed from the ASG, receives no traffic, and is not subject to health checks or termination. This is useful for maintenance or troubleshooting.
-   **Default Termination Policy:** When scaling in, the ASG follows a default policy to decide which instance to terminate:
    1.  Chooses the Availability Zone with the most instances.
    2.  Terminates the instance launched from the oldest launch template or configuration.
    3.  If still tied, terminates the instance closest to the next billing hour (to save costs).
    *This policy can be customized.*
-   **Instance Refresh:** A feature that allows you to perform a rolling replacement of all instances in your ASG, for example, after updating the AMI in your launch template.

---

## V. Well-Architected Framework for a Solutions Architect

### 1. Reliability
-   **High Availability:** The core function of an ASG is to maintain a desired number of healthy instances, automatically replacing any that fail. This is fundamental to building a reliable application.
-   **Multi-AZ Deployment:** By configuring your ASG to launch instances across multiple Availability Zones, you protect your application from an AZ failure. The ASG will automatically rebalance instances to maintain capacity.
-   **Health Checks:** Using ELB health checks is a best practice as it validates the health of the application itself, not just the instance, providing a more accurate measure of availability.

### 2. Performance Efficiency
-   **Elasticity:** The ability to scale horizontally in response to load is the definition of elasticity. Target Tracking scaling policies are the most efficient way to match capacity to demand automatically.
-   **Right-Sizing:** While ASGs handle the *number* of instances, it's still crucial to select the appropriate *instance type* in your Launch Template to ensure optimal performance.

### 3. Cost Optimization
-   **Elasticity:** Scaling in during periods of low demand is a primary cost optimization strategy. You only pay for the compute capacity you need.
-   **Mixing Purchase Options:** Using a Launch Template to mix On-Demand and Spot Instances within a single ASG is a powerful technique to significantly reduce compute costs while maintaining availability.
-   **Scheduled Scaling:** For predictable traffic patterns, scheduled scaling ensures you don't over-provision resources during off-peak hours.

### 4. Operational Excellence
-   **Automation:** ASGs automate the entire lifecycle of your compute fleet, from provisioning and health checking to termination and replacement, drastically reducing manual operational overhead.
-   **Instance Refresh:** Automates the process of updating your fleet (e.g., for patching), making it safer and more efficient.
-   **Launch Templates:** Using versioned Launch Templates allows for controlled and repeatable deployments.

### 5. Security
-   **Patch Management:** Integrating Instance Refresh with a golden AMI pipeline (where you create a new, patched AMI) is a best practice for ensuring your fleet is always running the latest secure software.
-   **Security Groups:** Security Groups are defined in the Launch Template, ensuring that all instances launched by the ASG adhere to the same network security rules.



![[Pasted image 20250725193113.png]]