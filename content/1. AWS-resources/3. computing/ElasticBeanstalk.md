![[Pasted image 20221030232727.png]]
# AWS Elastic Beanstalk

> [!NOTE] What is Elastic Beanstalk?
> AWS Elastic Beanstalk is a Platform as a Service (PaaS) that makes it easy to deploy and manage applications in the AWS Cloud without worrying about the infrastructure that runs those applications. You simply upload your code, and Elastic Beanstalk automatically handles the deployment, from capacity provisioning, load balancing, and auto-scaling to application health monitoring.

---

## I. Core Concepts

Elastic Beanstalk is an abstraction layer on top of core AWS services. When you create an environment, it provisions standard resources like:
-   [[EC2]] instances
-   An [[1. AWS-resources/9. scalabily/ASG|Auto Scaling Group]]
-   An [[ELB|Elastic Load Balancer]]
-   [[EBS & EFS|EBS Volumes]]
-   Security Groups

### Key Components
1.  **Application:** A logical collection of your Elastic Beanstalk components, including environments, versions, and environment configurations.
2.  **Application Version:** A specific, labeled iteration of your deployable code. You can have many versions of your application.
3.  **Environment:** A running instance of an application version on a set of AWS resources. You can have multiple environments (e.g., `dev`, `staging`, `prod`). Each environment runs only one application version at a time, but you can swap versions quickly.

### Environment Types
1.  **Web Server Environment:**
    -   For standard web applications that respond to HTTP requests.
    -   Can be configured as **Load Balanced** (highly available, auto-scaling) or **Single Instance** (for development or low-traffic apps).
2.  **Worker Environment:**
    -   For background processing tasks.
    -   It pulls messages from an **Amazon SQS queue** and processes them asynchronously. This is a powerful pattern for decoupling your application.

---

## II. Deployment Strategies

> [!IMPORTANT] For the Exam
> Understanding the different deployment policies and their trade-offs (downtime, cost, speed) is a very common exam topic.

| Policy | Description | Downtime? | Cost | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **All at Once** | Deploys the new version to all instances simultaneously. | **Yes** (brief) | None | Fastest deployment. Good for development environments. |
| **Rolling** | Deploys the new version in batches, taking some instances out of service at a time. | **No** | None | Maintains reduced capacity during deployment. Good for production if you can tolerate a temporary capacity dip. |
| **Rolling with Additional Batch** | Deploys the new version to a new batch of instances, keeping the old ones running. | **No** | Temporary (for new batch) | Maintains full capacity during deployment. A safe, common choice. |
| **Immutable** | Deploys the new version to a completely new set of instances in a separate ASG. Once healthy, traffic is switched. | **No** | Highest (doubles instances) | Safest option. Easy to roll back. Ideal for critical production deployments. |
| **Blue/Green** | A DNS-level switch. You clone your environment (`blue`), deploy the new version to the `green` environment, and then use **Route 53** to swap the CNAMEs. | **No** | Highest (doubles environment) | Provides a separate environment for testing before go-live. The ultimate in safety and control. |

![[Pasted image 20250724101542.png]]

---

## III. Configuration and Customization

While Elastic Beanstalk is a PaaS, it still offers significant control.
-   **Saved Configurations:** You can create a template of your environment's configuration and use it to launch new, consistent environments.
-   **.ebextensions:** This is a powerful feature. You can include a folder named `.ebextensions` in your source code with configuration files (written in YAML or JSON). These files allow you to customize the AWS resources in your environment, such as:
    -   Adding additional resources like an ElastiCache cluster.
    -   Running custom commands on the instances.
    -   Configuring OS packages (`yum install ...`).

### Logging and Monitoring
-   Elastic Beanstalk automatically stores application and server logs in **Amazon S3**.
-   It provides a health monitoring dashboard. You can enable **Enhanced Health Reporting** to get more detailed metrics from your instances, which are sent to CloudWatch.

---

## IV. Elastic Beanstalk vs. Other Services

| Service | Control | Ease of Use | Use Case |
| :--- | :--- | :--- | :--- |
| **Elastic Beanstalk** | **Medium** | **High** | Developers who want a PaaS experience but still need the ability to configure the underlying infrastructure (EC2, VPC, etc.). |
| **[[AppRunner]]** | Low | Highest | Developers who want the absolute fastest path from code to a running web app and don't want to think about infrastructure at all. |
| **CloudFormation/CDK** | **Highest** | Low | Infrastructure teams who need full, granular control to define all resources as code. Elastic Beanstalk uses CloudFormation under the hood. |

---

## V. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Platform:** Beanstalk manages the provisioning and operation of the underlying infrastructure, reducing the operational burden on development teams.
-   **Deployment Policies:** Provides a range of deployment options that allow for safe, automated, and repeatable application updates.

### 2. Security
-   **Platform Updates:** AWS manages patching for the OS, runtime, and platform components, helping to keep the environment secure.
-   **IAM Roles:** Uses an **Instance Profile** to grant the EC2 instances permissions to access other AWS services.

### 3. Reliability
-   **Managed Auto Scaling:** The load-balanced environment type automatically uses an ASG to handle scaling and to replace unhealthy instances, ensuring high availability.
-   **Health Monitoring:** The health dashboard provides visibility into the state of your application and can trigger notifications or automated actions.

### 4. Performance Efficiency
-   **Scalability:** The platform is designed to scale horizontally to meet the performance demands of your application.
-   **Configurability:** You can choose the appropriate EC2 instance types to match the performance needs of your workload.

### 5. Cost Optimization
-   **Pay for Resources:** You only pay for the underlying AWS resources (EC2, ELB, etc.) that Beanstalk provisions. There is no additional charge for the Beanstalk service itself.
-   **Elasticity:** The auto-scaling capability ensures you are only running (and paying for) the instances you need to handle the current load.