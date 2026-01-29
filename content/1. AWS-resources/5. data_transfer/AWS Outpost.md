


A financial services company operates a containerized microservices architecture using Kubernetes in its on-premises data center. Due to strict industry regulations and internal security policies, all application data and workloads must remain physically within the on-premises environment. The company’s infrastructure team wants to modernize its Kubernetes stack and take advantage of AWS-managed services and APIs, including automated Kubernetes upgrades, Amazon CloudWatch integration, and access to AWS IAM features — but without migrating any data or compute resources to the cloud.

Which AWS solution will best meet the company’s requirements for modernization while ensuring that all data remains on premises?


**AWS Outposts rack in the company’s data center. Use Amazon EKS Anywhere on Outposts to run containerized workloads locally while integrating with AWS APIs**

This is the only option that allows the company to run Amazon EKS-compatible Kubernetes clusters entirely on premises while maintaining full data residency and regulatory compliance. AWS Outposts Rack brings native AWS services, including EKS, EC2, S3, and CloudWatch, into the customer’s local data center. mazon EKS Anywhere is a deployment option for Amazon Elastic Kubernetes Service (EKS) that allows you to create and manage Kubernetes clusters on your own infrastructure — such as on-premises servers or edge locations, outside of AWS. With EKS Anywhere running on Outposts, the company can modernize its Kubernetes stack with familiar AWS tooling without sending any data to the cloud.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q27-i1.jpg)

 via - [https://aws.amazon.com/blogs/big-data/create-train-and-deploy-machine-learning-models-in-amazon-redshift-using-sql-with-amazon-redshift-ml/](https://aws.amazon.com/blogs/big-data/create-train-and-deploy-machine-learning-models-in-amazon-redshift-using-sql-with-amazon-redshift-ml/)

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q27-i2.jpg)

 via - [https://aws.amazon.com/blogs/big-data/create-train-and-deploy-machine-learning-models-in-amazon-redshift-using-sql-with-amazon-redshift-ml/](https://aws.amazon.com/blogs/big-data/create-train-and-deploy-machine-learning-models-in-amazon-redshift-using-sql-with-amazon-redshift-ml/)