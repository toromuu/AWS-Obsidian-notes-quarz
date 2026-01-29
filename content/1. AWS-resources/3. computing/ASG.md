## I. Introduction

> [!NOTE] Core Function
> Auto Scaling Groups (ASG) automatically adjust the number of EC2 instances in a group to meet performance demands and optimize costs.

The primary goals of an ASG are to:
- **Scale out:** Add instances to handle increased load.
- **Scale in:** Remove instances to reduce costs during low load.
- **Maintain capacity:** Ensure a minimum and maximum number of instances are running.
- **Automate instance registration:** Automatically add/remove instances from an associated Elastic Load Balancer (ELB).

---

### Launch Configurations vs. Launch Templates

All ASGs require a template to launch new instances.

> [!WARNING] Deprecation Notice
> **Launch Configurations are a legacy feature and are being phased out.** You should always use **Launch Templates** for any new configurations. They are more flexible and receive new features.

- **Launch Configuration (Legacy):**
    - AMI + Instance Type
    - EC2 User Data
    - EBS Volumes
    - Security Groups
    - SSH Key Pair
    - **Immutable:** Must be recreated for any change.

- **Launch Template (Modern & Recommended):**
    - All the features of Launch Configurations, plus:
    - **Versioning:** Create and manage multiple versions of a template.
    - **Mixed Instances:** Combine On-Demand and Spot Instances in a single ASG.
    - **Supports newer EC2 features:** T2/T3 unlimited mode, dedicated hosts, etc.
    - Can be used with other AWS services (not just ASG).

### Key ASG Components

- **Min/Max/Desired Capacity:**
    - `Minimum`: The smallest size of the group. ASG will not go below this.
    - `Maximum`: The largest size of the group. ASG will not go above this.
    - `Desired`: The number of instances ASG tries to maintain. If not set, it defaults to the minimum.
- **Network & Subnets:** You define which subnets (and therefore Availability Zones) the ASG can launch instances into.
- **Load Balancer Integration:** The ASG can be attached to an ELB target group.
- **Scaling Policies:** The rules that govern when to scale in or out.

---

### Scaling with CloudWatch

ASG scaling is most commonly triggered by CloudWatch alarms.
- **Standard Metrics:**
    - Average CPU Utilization
    - Request Count per Target (from an ELB)
    - Average Network In/Out
- **Custom Metrics:**
    1. Your application sends a custom metric to CloudWatch (e.g., number of connected users, queue length) using the `PutMetric` API call.
    2. A CloudWatch alarm is configured to trigger when this metric crosses a threshold.
    3. The alarm triggers the ASG scaling policy.

## II. Scaling Policies

> [!INFO]
> ASG offers several ways to scale, allowing you to choose the right strategy for your workload's pattern.

1.  **Target-tracking scaling**
    - **Use Case:** The most common and simplest policy. Ideal for keeping a key metric at a stable level.
    - **How it works:** You set a target value for a metric (e.g., "keep average CPU utilization at 50%"). The ASG then automatically calculates the number of instances needed to maintain that target.
    - This is the recommended starting point for most applications.

2.  **Step scaling & Simple scaling**
    - **Use Case:** For more granular control when a specific alarm is breached.
    - **How it works:**
        - **Step Scaling:** Define adjustments that vary based on the size of the alarm breach (e.g., if CPU > 70%, add 1 instance; if CPU > 90%, add 3 instances).
        - **Simple Scaling:** A single adjustment (e.g., if CPU > 70%, add 1 instance). A cooldown period must pass before another scaling activity can occur.
    - > [!NOTE] Step scaling is generally preferred over simple scaling because it can respond more dynamically.

3.  **Scheduled scaling**
    - **Use Case:** For predictable traffic patterns.
    - **How it works:** You schedule scaling activities for a specific time (e.g., "increase to 10 instances every weekday at 9 AM"). This is useful for handling known peaks without waiting for an alarm.

4.  **Predictive Scaling (Advanced)**
    - **Use Case:** For applications with cyclical traffic patterns that are not easily scheduled.
    - **How it works:** Uses machine learning on historical CloudWatch data to forecast future load and provisions capacity in advance. It can be used in combination with target tracking for a comprehensive strategy.

---

### Scaling Cooldowns & Warm Pools

- **Cooldown Period:**
    - Prevents the ASG from launching or terminating additional instances before the effects of a previous scaling activity are visible.
    - The default is **300 seconds**.
    - **Exam Tip:** If an application is scaling up and down too rapidly ("flapping"), you may need to adjust the cooldown period or the CloudWatch alarm configuration (e.g., increase the evaluation period).

- **Warm Pools:**
    - **Use Case:** To reduce latency when scaling out for applications that have a long initialization time.
    - **How it works:** Maintains a pool of pre-initialized, stopped instances. When the ASG needs to scale out, it pulls an instance from the warm pool, which starts much faster than launching a new instance from scratch.



TERMINATION POLICY 

Per the default termination policy,
the first priority is given to any allocation strategy for On-Demand vs Spot instances. 
As no such information has been provided for the given use-case, so this criterion can be ignored. 
The next priority is to consider any instance with the oldest launch template unless there is an instance that uses a launch configuration. So this rules out Instance A.

Next, you need to consider any instance which has the oldest launch configuration. 
This implies Instance B will be selected for termination and Instance C will also be ruled out as it has the newest launch configuration.

Instance D, which is closest to the next billing hour, is not selected as this criterion is last in the order of priority.

Please see this note for a deep-dive on the default termination policy:

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q65-i1.jpg)

 via - [https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-instance-termination.html](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-instance-termination.html)

## III. Health Checks

> [!IMPORTANT]
> Health checks are critical for fault tolerance. The ASG uses them to identify and replace unhealthy instances automatically.

An instance is terminated if it fails any of its configured health checks.

1.  **EC2 Status Checks (Default)**
    - Monitors the underlying hypervisor (`System Status`) and the instance's OS (`Instance Status`).
    - If an instance fails a check and becomes `impaired`, the ASG will wait a few minutes for recovery before terminating it.

2.  **ELB Health Checks (Recommended when using an ELB)**
    - **Why it's crucial:** An instance might be running (passing EC2 checks) but the application on it could be frozen or unresponsive. The ELB health check pings a specific path (e.g., `/health`) to verify the application itself is healthy.
    - If an instance fails the ELB health check, the ELB stops sending it traffic (`OutOfService`) and reports the failure to the ASG, which then terminates the instance.
    - **Configuration:** You must explicitly configure the ASG to use ELB health checks.

3.  **Custom Health Checks**
    - You can build a custom process to check health and use the AWS CLI or SDK to manually set an instance's health status to `unhealthy`.

---

### Health Check Grace Period

- A period of time after an instance launches before the ASG performs health checks.
- **Default: 300 seconds.**
- **Purpose:** Allows time for the instance to boot and for your application to start up. Without this, an instance might be terminated prematurely before it's ready to serve traffic.

### Connection Draining (ELB)

- When an instance is being terminated (either due to scale-in or a health check failure), connection draining ensures in-flight requests are completed.
- The ELB stops sending *new* requests to the instance and waits for existing requests to finish or for a timeout period to expire before the ASG terminates the instance.

## IV. Key Concepts & Best Practices

### Default Termination Policy

When scaling in, the ASG needs to choose which instance to terminate. The default policy aims to balance instances across Availability Zones.
1.  It identifies the AZ with the most instances.
2.  Within that AZ, it terminates the instance that was launched from the **oldest launch template or launch configuration**.
- You can customize this policy if needed.

### Instance Refresh

- **Use Case:** To perform rolling updates of instances in your ASG, for example, after updating an AMI or changing the instance type in the launch template.
- **How it works:** Instance Refresh will systematically replace old instances with new ones, respecting health checks and capacity minimums to avoid downtime.

### Lifecycle Hooks

- **Use Case:** To perform custom actions as an instance is being launched or terminated.
- **How it works:** Hooks pause the instance in a wait state (`Pending:Wait` or `Terminating:Wait`) until you complete a custom action and send a `complete-lifecycle-action` command.
- **Examples:**
    - **Launch Hook:** Download configuration files or install software before the instance enters the `InService` state.
    - **Termination Hook:** Archive logs or data from an instance to S3 before it is fully terminated.

---

### General Tips & Exam Facts

- **Cross-AZ, not Cross-Region:** An ASG launches instances in multiple AZs within a single region for high availability. It cannot span multiple regions.
- **Attaching Instances:** You can attach existing, running EC2 instances to an ASG. The instance's AMI must match the launch template.
- **Suspending Processes:** You can temporarily suspend specific ASG processes (e.g., `Terminate`, `Launch`, `HealthCheck`) without deleting the group. To temporarily remove an instance for troubleshooting, place it in the `Standby` state.
- **Deleting an ASG:** By default, deleting an ASG will also **terminate all of its running instances**.
- **VPC Subnets:** When creating an ASG in a VPC, you must specify all the subnets from the AZs you want it to operate in. The ASG will not automatically select them.
- **Data Persistence:** Data on an instance's root volume is lost when the instance is terminated. For persistent data, use separate EBS volumes (and configure the launch template to not delete them on termination) or a shared network file system like EFS.

	![[Pasted image 20250724091222.png]]
	![[Pasted image 20250724091238.png]]


Example how you can modify scaling 

The DevOps team at an e-commerce company wants to perform some maintenance work on a specific Amazon EC2 instance that is part of an Auto Scaling group using a step scaling policy. The team is facing a maintenance challenge - every time the team deploys a maintenance patch, the instance health check status shows as out of service for a few minutes. This causes the Auto Scaling group to provision another replacement instance immediately.

As a solutions architect, which are the MOST time/resource efficient steps that you would recommend so that the maintenance work can be completed at the earliest?

**Put the instance into the Standby state and then update the instance by applying the maintenance patch. Once the instance is ready, you can exit the Standby state and then return the instance to service** - You can put an instance that is in the `InService` state into the `Standby` state, update some software or troubleshoot the instance, and then return the instance to service. Instances that are on standby are still part of the Auto Scaling group, but they do not actively handle application traffic.

How Standby State Works: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q32-i1.jpg)

 via - [https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-enter-exit-standby.html](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-enter-exit-standby.html)

**Suspend the `ReplaceUnhealthy` process type for the Auto Scaling group and apply the maintenance patch to the instance. Once the instance is ready, you can manually set the instance's health status back to healthy and activate the `ReplaceUnhealthy` process type again** - The `ReplaceUnhealthy` process terminates instances that are marked as unhealthy and then creates new instances to replace them. Amazon EC2 Auto Scaling stops replacing instances that are marked as unhealthy. Instances that fail EC2 or Elastic Load Balancing health checks are still marked as unhealthy. As soon as you resume the `ReplaceUnhealthly` process, Amazon EC2 Auto Scaling replaces instances that were marked unhealthy while this process was suspended.


## V. Well-Architected Framework Perspective

> [!TIP] For the Exam
> Think about how ASG helps you meet the principles of the Well-Architected Framework. As a Solutions Architect, you use ASG as a tool to build robust systems.

### 1. Operational Excellence
- **Infrastructure as Code:** Define your entire ASG, launch templates, and scaling policies in a CloudFormation template. This allows for repeatable, automated, and version-controlled deployments.
- **Automated Response:** ASG automates the response to changes in demand (dynamic scaling) and to instance failures (health checks), reducing the need for manual intervention.
- **Gradual Deployments:** Use **Instance Refresh** to perform controlled, rolling updates to your fleet, minimizing the risk associated with deployments.

### 2. Security
- **Reduced Attack Surface:** Launch templates ensure that all new instances are launched with a predefined, approved AMI and security group configuration, preventing manual misconfigurations.
- **Instance Isolation:** By using security groups in your launch template, you enforce strict network rules for all instances in the fleet.

### 3. Reliability
- **High Availability:** By spanning an ASG across multiple Availability Zones, you ensure your application can withstand the failure of an entire AZ. The ASG will automatically rebalance instances.
- **Automated Healing:** The combination of EC2 and ELB health checks allows the ASG to automatically detect and replace failed instances, restoring capacity without human intervention. This is a core concept of designing for failure.
- **Capacity Management:** ASG ensures you always have the capacity to meet demand, preventing your application from being overwhelmed by traffic.

### 4. Performance Efficiency
- **Dynamic Capacity:** ASG provisions resources precisely when they are needed, preventing over-provisioning (and high costs) during off-peak hours and under-provisioning (and poor performance) during peak hours.
- **Workload-Specific Performance:** Use **mixed instances policies** with Spot Instances to access massive compute capacity at a low cost for fault-tolerant workloads. Use **Warm Pools** to ensure fast scale-out for latency-sensitive applications.
- **Experimentation:** Launch templates with versioning make it easy to test new instance types or configurations on a portion of your fleet to find the optimal performance profile.

### 5. Cost Optimization
- **Elasticity:** The most direct benefit of ASG. You only pay for the compute capacity you actually need. Scaling in automatically reduces your bill.
- **Spot Instances:** The ability to mix Spot, RI, and On-Demand instances in a single ASG is a powerful cost-saving strategy. ASG can manage the fleet to handle Spot interruptions gracefully.
- **Right-Sizing:** Regularly analyze your ASG's performance metrics in CloudWatch to ensure you are using the most cost-effective instance types and sizes for your workload.