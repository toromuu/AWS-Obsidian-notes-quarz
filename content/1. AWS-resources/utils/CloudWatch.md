# Amazon CloudWatch

![[Pasted image 20221101162633.png]]

> [!NOTE] What is Amazon CloudWatch?
> Amazon CloudWatch is a monitoring and observability service built for DevOps engineers, developers, site reliability engineers (SREs), and IT managers. CloudWatch provides you with data and actionable insights to monitor your applications, respond to system-wide performance changes, optimize resource utilization, and get a unified view of operational health.

> [!TIP] TLDR
> CloudWatch is the central service for collecting and tracking metrics, collecting and monitoring log files, and setting alarms. It's the primary performance monitoring tool in AWS.

---

## I. Core Components of CloudWatch

### 1. CloudWatch Metrics
-   **Function:** A time-ordered set of data points, a variable to monitor (e.g., CPUUtilization, NetworkIn). Metrics are published to namespaces (e.g., `AWS/EC2`).
-   **EC2 Metrics:** By default, EC2 instances send metrics to CloudWatch every 5 minutes. You can enable **Detailed Monitoring** to increase the frequency to 1 minute, which is critical for rapid auto-scaling.
-   **Custom Metrics:** You can publish your own custom metrics to CloudWatch using the `PutMetricData` API call. This is essential for monitoring application-level performance (e.g., number of user logins) or OS-level metrics not provided by default (e.g., memory utilization).
-   **Key Exam Point:** **RAM/memory utilization** for an EC2 instance is a custom metric. You must install the **CloudWatch Agent** on the EC2 instance to collect and push it to CloudWatch.

### 2. CloudWatch Alarms
-   **Function:** Used to trigger notifications for any metric. An alarm watches a single metric over a specified time period and performs one or more actions based on the value of the metric relative to a given threshold.
-   **States:** Alarms have three states: `OK`, `ALARM`, `INSUFFICIENT_DATA`.
-   **Actions:** An alarm can trigger actions like:
    -   Sending a notification to an **Amazon SNS topic**.
    -   Triggering an **Auto Scaling action** (e.g., scale-out or scale-in).
    -   Performing an **EC2 action** (e.g., stop, terminate, reboot, or recover an instance).

### 3. CloudWatch Logs
-   **Function:** A centralized service for collecting, monitoring, and analyzing log files from various AWS services and your own applications.
-   **Log Agent:** To send logs from EC2 instances or on-premise servers to CloudWatch Logs, you must install the CloudWatch Agent.
-   **Log Groups & Streams:** Logs are organized into **Log Groups** (representing an application or service) and **Log Streams** (representing a specific log source, like an instance or a log file).
-   **Metric Filters:** You can create metric filters to search for and match terms, phrases, or values in your log events. When a filter finds a match, it can be configured to increment a CloudWatch metric. This is powerful for turning log data into actionable metrics (e.g., counting the number of "404" errors in an application log).
-   **Subscription Filters:** Provide real-time access to your log stream. You can stream logs to other services like Amazon Kinesis, AWS Lambda, or Amazon OpenSearch Service for further processing or analysis.

### 4. CloudWatch Events (now Amazon EventBridge)
-   **Function:** Delivers a near real-time stream of system events that describe changes in AWS resources. EventBridge is the evolution of CloudWatch Events and provides more features, but the core concept is the same.
-   **Event-Driven Architecture:** You create rules that match incoming events and route them to targets for processing. Targets can include Lambda functions, SNS topics, SQS queues, and more.
-   **Example:** A rule could be "If an EC2 instance changes to the 'stopped' state, then trigger this Lambda function."

---

## II. CloudWatch Dashboards
-   Create reusable dashboards to visualize your metrics and logs.
-   Dashboards are **global**; they can display graphs and metrics from different AWS regions on a single screen.

---

## III. Well-Architected Framework

### 1. Operational Excellence
-   **Monitoring & Observability:** This is the primary purpose of CloudWatch. It provides the deep visibility into system performance and operational health needed to run a workload effectively.
-   **Automated Response:** CloudWatch Alarms and Events enable you to build systems that automatically respond to operational events, reducing the need for manual intervention.

### 2. Reliability
-   **Proactive Monitoring:** By setting alarms on key performance indicators (e.g., CPU utilization, latency, error rates), you can be alerted to potential problems before they impact users.
-   **EC2 Instance Recovery:** You can create an alarm to automatically recover an EC2 instance if it fails a system status check, improving the availability of single-instance workloads.

### 3. Performance Efficiency
-   **Resource Optimization:** CloudWatch metrics provide the data needed to right-size your resources. By monitoring utilization, you can identify over-provisioned resources to save costs or under-provisioned resources that are causing performance bottlenecks.

### 4. Cost Optimization
-   **Billing Alarms:** A critical best practice is to create a billing alarm in CloudWatch to monitor your estimated AWS charges. This can alert you if your spending exceeds a defined threshold, preventing unexpected costs.
8. **Logs can be encrypted using KMS**
    
9. CloudWatch logs can use filter expressions
    
    1. find a specific IP
    2. metric filters can be used to trigger alarm
10. **New features include "Insight" to interactively search logs and add it to dashboard.**
    

## VI. CloudWatch Agent

1. **By default, no logs from EC2 are going to CloudWatch. You need to install the agent.**
    
2. **Make sure your EC2 instance has the right IAM role i.e. it can write to CloudWatch.**
    
3. The agent can be set up on physical on-prem servers as well.
    
4. Out-of-the-box metrics only include a high level overview of CPU, disk and network.
    
5. **Standard CloudWatch Agent**
    
    1. older version
    2. can only send to CloudWatch logs
6. **Unified Agent for EC2**
    
    1. Newer version
    2. Centralized configuration using SSM parameter store
    3. Can collect additional system metrics
        1. CPU (active, guest, idle, user)
        2. Disk (IO, # reads, # writes)
        3. RAM (free, inactive, total, cached)
        4. Netstat (# of TCP and UDP connections, net packets, bytes)
        5. Processes (total, dead, bloqued, idle, running, sleep)
        6. Swap space (free, used, used %)


Install the Amazon CloudWatch agent to all the EC2 instances that gather the memory and disk utilization data. View the custom metrics in the CloudWatch console.

**Amazon CloudWatch** has available Amazon EC2 Metrics for you to use for monitoring CPU utilization, Network utilization, Disk performance, and Disk Reads/Writes. In case you need to monitor the below items, you need to prepare a custom metric using a Perl or other shell script, as there are no ready-to-use metrics for the following:

7. Memory utilization
8. Disk swap utilization
9. Disk space utilization
10. Page file utilization
11. Log collection

![CloudWatch custom metric](https://media.tutorialsdojo.com/public/TD-CloudWatchCustomMetric-CWAgent-12June2025.png)

Take note that there is a multi-platform CloudWatch agent which can be installed on both Linux and Windows-based instances. You can use a single agent to collect both system metrics and log files from Amazon EC2 instances and on-premises servers. This agent supports both Windows Server and Linux and enables you to select the metrics to be collected, including sub-resource metrics such as per-CPU core. It is recommended that you use the new agent instead of the older monitoring scripts to collect metrics and logs.





## VII. Alarms

1. Alarms are used to trigger notifications for any metric.
    
2. Alarms can go to auto scaling, EC2 actions, SNS notifications
    
3. Various options (sampling, %, max, min)
    
4. Alarm states
    
    1. `OK`
    2. `INSUFFICIENT_DATA`
    3. `ALARM`
5. Period
    
    1. Length of time in seconds to evaluate the metric
    2. High-res custom metrics: can choose either 10s or 30s

## VIII. Events

1. Schedule cron jobs
2. Event pattern: event rules to react to a service doing something
3. Triggers to SQS, SNS, Lambda, or kinesis
4. CloudWatch event creates a small JSON document to give information about the change

## IX. CloudWatch Tips

1. You can use the CloudWatch agent to collect both system metrics and log files from Amazon EC2 instances and on-premises servers. The agent supports both Windows Server and Linux, and enables you to select the metrics to be collected, including sub-resource metrics such as per-CPU core.
2. CloudWatch does not aggregate data across regions and so metrics are tightly bound to one region only.
3. A **namespace** is a container for CloudWatch metrics. There is no default namespace.
4. You can assign up to 10 dimensions to a metric.
5. You are charged per 1000 metrics per month.


