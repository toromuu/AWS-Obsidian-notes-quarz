

KINESIS FIREHOSE DESTINATIONS
- 
    -   Amazon S3 (primary destination)
    -   Amazon Redshift (via S3)
    -   Amazon OpenSearch Service (formerly Elasticsearch)
    -   Splunk
    -   HTTP endpoints

---
Firehose cannot directly write into a DynamoDB table





GUARDUTY VS INSPECTOR


**Use Amazon GuardDuty to monitor any malicious activity on data stored in Amazon S3. Use security assessments provided by Amazon Inspector to check for vulnerabilities on Amazon EC2 instances**

Amazon GuardDuty offers threat detection that enables you to continuously monitor and protect your AWS accounts, workloads, and data stored in Amazon S3. GuardDuty analyzes continuous streams of meta-data generated from your account and network activity found in AWS CloudTrail Events, Amazon VPC Flow Logs, and DNS Logs. It also uses integrated threat intelligence such as known malicious IP addresses, anomaly detection, and machine learning to identify threats more accurately.

How Amazon GuardDuty works: 

![](https://d1.awsstatic.com/product-marketing/Amazon%20GuardDuty/product-page-diagram-Amazon-GuardDuty_how-it-works.a4daf7e3aaf3532623a3797dd3af606a85fc2e7b.png)

 via - [https://aws.amazon.com/guardduty/](https://aws.amazon.com/guardduty/)

Amazon Inspector security assessments help you check for unintended network accessibility of your Amazon EC2 instances and for vulnerabilities on those EC2 instances. Amazon Inspector assessments are offered to you as pre-defined rules packages mapped to common security best practices and vulnerability definitions.

![[Politica de desescalado de ASG.png]]