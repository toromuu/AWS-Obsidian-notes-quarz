


**Amazon Aurora** is a relational database service that combines the speed and availability of high-end commercial databases with the simplicity and cost-effectiveness of open-source databases. Aurora is fully compatible with MySQL and PostgreSQL, allowing existing applications and tools to run without requiring modification.

![Amazon Aurora Serverless v2](https://media.tutorialsdojo.com/public/AmazonAuroraServerlessv2_09Feb2024.png)

With **Aurora Serverless V2**, you can mix and match provisioned capacity writer/reader instances with serverless writer/reader that match your workloads. Taking an example of a read-heavy but consistent workload with erratic writes, the cluster can be configured to include provisioned reader instance/s and a serverless writer.

In this scenario, due to the unpredictable traffic pattern and the fact that only the range of memory consumption is known, it is best to simply allocate the corresponding number of ACUs and let Aurora Serverless handle the scaling up/down. The unit of measure for Aurora Serverless v2 is the Aurora capacity unit (ACU). Each ACU includes about 2 gibibytes (GiB) of memory, along with the necessary CPU and networking. By setting a range with a minimum of 1 ACU and a maximum of 8 ACUs, you can ensure that the database scales efficiently to meet demand, from minimal to peak usage.


