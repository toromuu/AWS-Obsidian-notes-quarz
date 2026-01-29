![[Pasted image 20221030232125.png]]
# Amazon Elastic Kubernetes Service (EKS)

> [!NOTE] What is EKS?
> Amazon EKS is a managed service that makes it easy to run Kubernetes on AWS without needing to install, operate, and maintain your own Kubernetes control plane or nodes.

**Core Problem Solved:** EKS manages the complexity of the Kubernetes **control plane** (the brains of the cluster), ensuring it is highly available and patched, allowing you to focus on deploying and managing your containerized applications.

---

## I. EKS Architecture

An EKS cluster consists of two main components:

1.  **EKS Control Plane (Managed by AWS):**
    -   Comprises the core Kubernetes components (`etcd`, `kube-apiserver`, etc.) that run in an AWS-managed VPC.
    -   AWS ensures the control plane is highly available by running it across at least three Availability Zones.
    -   AWS is responsible for its performance, security, and patching.
    -   You are billed an hourly rate for each EKS cluster's control plane.

2.  **Data Plane (Managed by You):**
    -   This is where your application containers (in Pods) actually run. It consists of **worker nodes**.
    -   You have several options for provisioning and managing your worker nodes.

---

## II. Data Plane & Node Options

> [!IMPORTANT] For the Exam
> Understanding the different ways to run worker nodes is crucial. This is a key design decision that impacts cost, operational overhead, and flexibility.

### 1. EKS Managed Node Groups
-   **What it is:** The most common and recommended approach. AWS provisions and manages the lifecycle of the EC2 instances that serve as your worker nodes.
-   **How it works:** You define a configuration (instance type, disk size, desired/min/max size), and EKS creates an [[1. AWS-resources/9. scalabily/ASG|Auto Scaling Group]] on your behalf. EKS handles graceful draining of nodes during updates or termination.
-   **Instance Types:** Supports both On-Demand and Spot Instances.
-   **Best for:** Most workloads. It provides a good balance of control and automation.

### 2. Self-Managed Nodes
-   **What it is:** You create and manage the EC2 instances for your worker nodes yourself.
-   **How it works:** You are responsible for creating the ASG, configuring the launch template (using an EKS-optimized [[AMI]]), and joining the nodes to the cluster. You are also responsible for patching and updates.
-   **Best for:** Scenarios requiring custom AMIs or more control over the node configuration and bootstrapping process than Managed Node Groups allow.

### 3. AWS Fargate with EKS
-   **What it is:** A **serverless** option for running your Kubernetes pods. You don't manage any worker nodes at all.
-   **How it works:** You create a **Fargate Profile** that specifies which pods (based on namespace and labels) should run on Fargate. When a matching pod is scheduled, EKS provisions the necessary compute on Fargate automatically.
-   **Best for:** Workloads where you want to eliminate server management, for bursting capacity, or for applications with sporadic usage. It simplifies operations significantly.

---

## III. Key Concepts

### Authentication: IAM to RBAC
-   EKS uses a combination of AWS IAM and native Kubernetes Role-Based Access Control (RBAC) for authentication.
-   **IAM:** Authenticates the entity (user or role) trying to access the cluster.
-   **RBAC:** Authorizes what actions the authenticated entity can perform inside the cluster.
-   The mapping between IAM principals and Kubernetes users/groups is defined in a special ConfigMap called `aws-auth`.

**Create separate Kubernetes service accounts for the UI and data services. Use IAM Roles for Service Accounts (IRSA) to map each service account to an IAM role with only the required permissions. Assign DynamoDB access to the UI Pods and S3 access to the data Pods**
This option is correct because it uses IAM Roles for Service Accounts (IRSA), which is the AWS-recommended method for providing fine-grained IAM permissions to individual Pods in an Amazon EKS cluster. By creating separate Kubernetes service accounts—one for the UI service and one for the data-processing service—and associating each with an IAM role scoped to only the required AWS permissions, the company ensures that each service can access only its designated AWS resource (DynamoDB for the UI, S3 for the data service). IRSA works by leveraging the OpenID Connect (OIDC) identity provider that EKS integrates with, allowing Pods to assume roles dynamically without sharing EC2 instance-level credentials. This approach enforces least privilege, ensures Pod-level isolation, and avoids the security and operational drawbacks of broader node-level roles.


### Networking
-   EKS uses the **Amazon VPC CNI (Container Network Interface)** plugin.
-   This plugin assigns a private IPv4 address from your VPC directly to each Pod, allowing pods to communicate with other AWS services (like RDS databases) as if they were EC2 instances.

### Storage
-   Kubernetes uses the concept of `StorageClass` and `PersistentVolumeClaim` (PVC) for storage.
-   EKS integrates with AWS storage services via the **EBS CSI (Container Storage Interface) Driver** and the **EFS CSI Driver**.
-   **EBS CSI Driver:** Allows you to dynamically provision [[EBS & EFS|EBS volumes]] for stateful applications. An EBS volume is tied to a specific AZ.
-   **EFS CSI Driver:** Allows you to use [[EBS & EFS|EFS file systems]] for persistent storage that can be accessed by multiple pods simultaneously, even across different AZs. This is the standard for shared storage.
-   **FSx for Lustre/NetApp ONTAP:** Also available for high-performance computing (HPC) or specific enterprise workloads.

---

## IV. EKS vs. ECS

| Feature | EKS (Kubernetes) | ECS (AWS Native) |
| :--- | :--- | :--- |
| **Orchestrator** | **Kubernetes** (Open-source standard) | **AWS Proprietary** |
| **Ecosystem** | Huge, vibrant open-source community and toolset. | Deep integration with the AWS ecosystem (IAM, VPC, etc.). |
| **Flexibility** | Highly flexible and configurable. | More opinionated, simpler to get started with. |
| **Use Case** | Teams already using Kubernetes, wanting to avoid vendor lock-in, or needing the flexibility and vast ecosystem of the CNCF. | Teams who want the simplest, most tightly integrated path to running containers on AWS and prefer not to manage Kubernetes complexity. |

---

## V. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Control Plane:** EKS removes the significant operational burden of managing a highly available and secure Kubernetes control plane.
-   **Managed Node Groups:** Automates the lifecycle management of worker nodes, including updates and draining, which simplifies operations.
-   **EKS Blueprints:** A collection of IaC modules that help you configure and deploy complete, batteries-included EKS clusters that are built on best practices.

### 2. Security
-   **IAM Integration:** Provides robust authentication for cluster access.
-   **Secrets Management:** Integrates with AWS Secrets Manager and Parameter Store for securely managing application secrets.
-   **Network Policies:** Use Kubernetes Network Policies (with a compatible CNI plugin) to create firewall rules that control traffic between pods inside the cluster.

### 3. Reliability
-   **High-Availability Control Plane:** The control plane is managed by AWS across multiple AZs, ensuring it is resilient to failure.
-   **Multi-AZ Worker Nodes:** By running worker nodes across multiple AZs, your applications can withstand the failure of a single AZ.

### 4. Performance Efficiency
-   **Cluster Autoscaler:** Automatically adjusts the number of worker nodes in your cluster based on pod resource requests.
-   **Horizontal Pod Autoscaler (HPA):** Automatically scales the number of pods in a deployment based on observed metrics like CPU utilization.
-   **Diverse Node Options:** The ability to use different instance types (including Graviton) allows you to match the right compute resources to your workload's performance needs.

### 5. Cost Optimization
-   **Fargate:** The serverless option eliminates the cost of idle worker nodes.
-   **Spot Instances:** Managed Node Groups have first-class support for Spot Instances, which can reduce compute costs by up to 90% for fault-tolerant workloads.
-   **Right-Sizing:** Use tools like the Cluster Autoscaler and HPA to ensure you are only paying for the compute capacity you actually need.