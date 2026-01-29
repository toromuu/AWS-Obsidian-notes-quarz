

![[Monitor Security Events.png]]

### **1. Logging and Monitoring Sources**

These are the **data sources** that feed telemetry and audit data:

|Service|Purpose|
|---|---|
|**AWS CloudTrail**|Logs **API calls** and activity history for AWS accounts and services.|
|**Flow Logs**|Capture information about **IP traffic** going to/from network interfaces in a VPC.|
|**VPC DNS Logs**|Logs DNS queries made in the VPC, useful for detecting malicious domains.|

These sources send data primarily to **Amazon GuardDuty**, which uses them for threat detection.

---

### **2. Threat Detection and Compliance Monitoring Services**

These are **security analysis tools** that receive data and assess risk:

|Service|Purpose|
|---|---|
|**Amazon GuardDuty**|Threat detection using ML and integrated threat intelligence. Uses CloudTrail, Flow Logs, and DNS logs to find anomalies and malicious behavior.|
|**AWS Config**|Tracks and records **resource configuration changes** and evaluates them against compliance rules.|
|**Amazon Inspector**|Automatically assesses EC2 instances and container images for vulnerabilities.|
|**Amazon Macie**|Uses ML to discover and protect **sensitive data** like PII in S3.|
|**AWS Firewall Manager**|Central management of firewall rules across accounts (e.g., AWS WAF, Shield).|

All of the above feed data (security findings) into **AWS Security Hub**.

---

### **3. Central Aggregator: AWS Security Hub**

|Service|Role|
|---|---|
|**AWS Security Hub**|Aggregates and prioritizes **security findings** from multiple services. Provides a **central dashboard** and compliance checks (e.g., CIS benchmarks).|

---

## 🔁 **Workflow Summary**

1. **Telemetry Collection:**
    
    - AWS CloudTrail logs all API activity.
        
    - Flow logs and VPC DNS logs track network and DNS activity.
        
2. **Threat Detection & Evaluation:**
    
    - GuardDuty analyzes this telemetry to detect threats.
        
    - AWS Config continuously checks if resource configurations comply with best practices.
        
    - Inspector scans for vulnerabilities.
        
    - Macie scans for sensitive data leaks.
        
    - Firewall Manager enforces security policies across AWS Organizations.
        
3. **Aggregation and Correlation:**
    
    - All findings flow into **AWS Security Hub**, which acts as a **SIEM-lite** (Security Information and Event Management).
        
    - Security Hub gives a **unified view** of your security posture and can trigger automated remediations.

- 4. Audits and migitagion:
	
	- **Amazon EventBridge**: Triggers **automated responses** to findings from Security Hub (e.g., send alerts, invoke Lambda, quarantine resources).
	
	- **Amazon Detective**: Investigates **suspicious activities** and builds a **visual, behavior-based profile** for root cause analysis.

	- **AWS Audit Manager**: Automates **evidence collection** from Security Hub and other services to help with compliance frameworks (e.g., PCI, SOC 2).



![[Pasted image 20250721183532.png]]