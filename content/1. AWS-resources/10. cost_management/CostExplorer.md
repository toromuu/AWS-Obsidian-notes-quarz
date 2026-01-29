# AWS Cost Explorer

![[Pasted image 20221031094906.png]]

> [!NOTE] What is AWS Cost Explorer?
> AWS Cost Explorer is a free tool that allows you to visualize, understand, and manage your AWS costs and usage over time. It provides an interface to create custom reports, analyze your data at a high level, and identify cost drivers.

> [!TIP] TLDR
> A visual tool to explore, analyze, and forecast your AWS spending. It's the go-to service for creating graphs and reports to understand your bill.

> [!WARNING]
> Cost Explorer is a **free** service. There is no charge for using the tool itself.

---
**AWS Cost Anomaly Detection** is an AWS Cost Management feature. This feature uses machine learning models to detect and alert on anomalous spend patterns in your deployed AWS services.

![AWS Cost Anomaly Detection](https://media.tutorialsdojo.com/public/AWSCostAnomalyDetection_08Feb2024.png)

Using AWS Cost Anomaly Detection includes the following benefits:

– receive alerts individually in aggregated reports either in an email message or an Amazon SNS topic.  
– evaluate spending patterns using machine learning methods to minimize false positive alerts. For example, you can evaluate weekly or monthly seasonality and natural growth.  
– investigate the root cause of the anomaly, such as the AWS account, service, Region, or usage type that’s driving the cost increase.  
– configure how to evaluate your costs. Choose whether you want to analyze all of your AWS services independently or analyze specific member accounts, cost allocation tags, or cost categories.


## I. Core Concepts for a Solutions Architect

-   **Data Visualization:** The primary function of Cost Explorer is to turn raw billing data into easy-to-understand graphs and reports.
-   **Filtering and Grouping:** You can dive deep into your spending by filtering and grouping costs by various dimensions, including:
    -   AWS Service (e.g., EC2, S3)
    -   Region
    -   Linked Account (in AWS Organizations)
    -   **Cost Allocation Tags**
    -   Instance Type
-   **Forecasting:** Cost Explorer uses your historical usage data to forecast your spending for up to 12 months in the future, helping with budget planning.

---

## II. Key Features

### 1. Custom Reports
-   You can create and save custom reports tailored to your specific needs. For example, you can create a report that shows the monthly EC2 running costs for all resources tagged with `environment:production`.

### 2. Granularity
-   Cost Explorer supports viewing data at different levels of granularity, including monthly, daily, and hourly.
-   It can also provide resource-level granularity for services, allowing you to see the cost of individual EC2 instances or S3 buckets (if you enable it).

### 3. Savings Plans & Reserved Instance Analysis
-   Cost Explorer provides recommendations for **Savings Plans** and **Reserved Instances (RIs)**.
-   It analyzes your historical usage and recommends the optimal commitment level to maximize your savings.
-   It also provides reports to track the utilization and coverage of your existing commitments.

---

## III. Well-Architected Framework for a Solutions Architect

### 1. Cost Optimization
-   **Primary Analysis Tool:** Cost Explorer is the main tool for implementing the "Expenditure and usage awareness" design principle of the Cost Optimization pillar.
-   **Identifying Trends:** It helps you identify spending trends, detect cost anomalies, and pinpoint which services or resources are driving your costs. A Solutions Architect uses this data to make informed recommendations for optimization.
-   **Informing Purchase Decisions:** The RI and Savings Plans recommendations are critical for making cost-effective purchasing decisions for long-term workloads. You should always use Cost Explorer's analysis before committing to a 1- or 3-year plan.

### 2. Operational Excellence
-   **Data-Driven Operations:** By providing clear insights into how application architecture changes affect costs, Cost Explorer supports data-driven operational decisions.
-   **Reporting & Accountability:** Saved reports can be shared with finance and management teams, creating accountability and a shared understanding of cloud costs across the organization.

### 3. Performance Efficiency
-   While not a direct performance tool, analyzing costs can sometimes reveal performance inefficiencies. For example, a sudden spike in data transfer costs might indicate an inefficient application design that is sending unnecessary data between Availability Zones.