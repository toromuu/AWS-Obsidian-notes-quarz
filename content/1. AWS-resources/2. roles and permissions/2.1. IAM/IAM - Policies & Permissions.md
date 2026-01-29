![[Pasted image 20250722164652.png]]
## 🔐 Overview

**AWS policies** are the foundation of access control in AWS. They define what **actions** are **allowed or denied** on specific **resources** under certain **conditions**. These policies govern **who can do what, where, and under what conditions**.

---
![[Pasted image 20250722151623.png]]
## 🔍 IAM Policy Conditions

You can use conditions in IAM policies to apply fine-grained controls:

```json
"Condition": {
  "NumericLessThanEquals": {
    "aws:MultiFactorAuthAge": "3600"
  }
}
```

### Common IAM Condition Use Cases:

- ✅ Restrict access by **source IP**
    ![[Pasted image 20250722164034.png]]
- ✅ Restrict access to a **specific region**


```
        {
            "Effect":"Deny",
            "Action":"ec2:*",
            "Resource":"*",
            "Condition":{
                "StringNotEquals":{
                    "ec2:Region":"us-west-1"
                }
            }
        },
```

Dont confuse with 
You can use the `aws:RequestedRegion` key to compare the AWS Region that was called in the request with the Region that you specify in the policy. You can use this global condition key to control which Regions can be requested.

`aws:RequestedRegion` represents the target of the API call. So in this example, we can only launch an Amazon EC2 instance in `eu-west-1`, and we can do this API call from anywhere.



- ✅ Enforce **MFA authentication**
-
    ![[Pasted image 20250722164048.png]]
-
- ✅ Limit access by **tags** (on resources or identities)



	![[Pasted image 20250119183333.png]]


	![[Pasted image 20250119183309.png]]

- ✅ Control access based on **AWS Organization ID**
    
	![[Pasted image 20250722164135.png]]
---
+
Exercise

Consider the following policy associated with an IAM group containing several users:

```
{
    "Version":"2012-10-17",
    "Id":"EC2TerminationPolicy",
    "Statement":[
        {
            "Effect":"Deny",
            "Action":"ec2:*",
            "Resource":"*",
            "Condition":{
                "StringNotEquals":{
                    "ec2:Region":"us-west-1"
                }
            }
        },
        {
            "Effect":"Allow",
            "Action":"ec2:TerminateInstances",
            "Resource":"*",
            "Condition":{
                "IpAddress":{
                    "aws:SourceIp":"10.200.200.0/24"
                }
            }
        }
    ]
}
```


**Users belonging to the IAM user group can terminate an Amazon EC2 instance in the `us-west-1` region when the user's source IP is 10.200.200.200**

The given policy denies all EC2 specification actions on all resources when the region of the underlying resource is not `us-west-1`. The policy allows the terminate EC2 action on all resources when the source IP address is in the CIDR range 10.200.200.0/24, therefore it would allow the user with the source IP 10.200.200.200 to terminate the Amazon EC2 instance.

Incorrect options:

**Users belonging to the IAM user group cannot terminate an Amazon EC2 instance in the `us-west-1` region when the user's source IP is 10.200.200.200**

**Users belonging to the IAM user group can terminate an Amazon EC2 instance in the `us-west-1` region when the EC2 instance's IP address is 10.200.200.200**

**Users belonging to the IAM user group can terminate an Amazon EC2 instance belonging to any region except the `us-west-1` region when the user's source IP is 10.200.200.200**

These three options contradict the explanation provided above, so these options are incorrect.

Reference:

[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

## 🤝 Trust Policy (for IAM Roles)

A **trust policy** defines **who or what can assume an IAM role**. This is required when creating roles for:

- **Federated users**
    
- **Cross-account access**
    
- **AWS services (like EC2 or Lambda)**
    

Example:

```json
"Principal": { "Service": "ec2.amazonaws.com" }
```

---

## 🧠 Understanding the Main AWS Policy Types

### 1. 🧑‍💼 Identity-based Policies

Attach to: **Users**, **Groups**, or **Roles**

These define **what actions an identity can perform** on which resources.

#### Types:

- **AWS Managed Policies**: Predefined by AWS (e.g., `AmazonS3ReadOnlyAccess`)
    
- **Customer Managed Policies**: Custom policies you create and manage
    
- **Inline Policies**: Embedded directly into a single user, group, or role
    

#### Examples:

- Allow a developer role to read/write to an S3 bucket
    
- Allow EC2 to access a DynamoDB table
    

---

### 2. 📦 Resource-based Policies

Attach to: **Resources** (e.g., S3, SNS, SQS)

These policies define **who can access a resource** and what actions they can take.

#### Features:

- Allow **cross-account access**
    
- Include a `"Principal"` field to define **who gets access**
    

#### Examples:

- Grant another AWS account access to your S3 bucket
    
- Allow a Lambda function to subscribe to an SNS topic


1. When you assume a role, you give up original permissions of your principal and take the new ones given by the role.
2. **When using resource-based policy, you don't have to give up permission of your principal.**

![[Pasted image 20250722183721.png]]


---

### 3. 🏛️ Service Control Policies (SCPs)

Attach to: **AWS Organizations / OUs**

SCPs **don’t grant permissions** — they define the **maximum allowed permissions** for accounts in your organization.

#### Features:

- Enforced across accounts
    
- Blocks certain actions regardless of identity-based or resource policies
    

#### Examples:

- Prevent any account in an OU from deleting CloudTrail
    
- Disallow access to specific AWS regions
    

![[Pasted image 20250721151044.png]]
![[Pasted image 20250722163943.png]]
1. Service Control Policies (SCP)
    
2. Whitelist or blacklist IAM actions
    
3. Applied at the OU or account level
    
4. Does not apply to master account
    
5. SCP is applied to all users and roles of the account, including root
    
6. SCP does not apply to service-linked roles
    
7. **Must have an explicit allow (deny all by default)**
    
8. Use cases
    
    1. Prod account cannot use EMR
    2. Enforce PCI compliance by explicitly disabling services

![[Pasted image 20250722183545.png]]

USE CASE
A security consultant is designing a solution for a company that wants to provide developers with individual AWS accounts through AWS Organizations, while also maintaining standard security controls. Since the individual developers will have AWS account root user-level access to their own accounts, the consultant wants to ensure that the mandatory AWS CloudTrail configuration that is applied to new developer accounts is not modified.

Which of the following actions meets the given requirements?

Set up a service control policy (SCP) that prohibits changes to AWS CloudTrail, and attach it to the developer accounts

individual developers will have AWS account root user-level access to their own accounts, the consultant wants to ensure that the mandatory AWS CloudTrail configuration that is applied to new developer accounts is not modified.


Service control policy (SCP) is a type of organization policy that you can use to manage permissions in your organization. SCPs offer central control over the maximum available permissions for all accounts in your organization. SCPs help you to ensure your accounts stay within your organization’s access control guidelines.

An SCP restricts permissions for IAM users and roles in member accounts, including the member account's root user. Any account has only those permissions permitted by every parent above it. If a permission is blocked at any level above the account, either implicitly (by not being included in an Allow policy statement) or explicitly (by being included in a Deny policy statement), a user or role in the affected account can't use that permission, even if the account administrator attaches the AdministratorAccess IAM policy with _/_ permissions to the user.

SCPs don't affect users or roles in the management account. They affect only the member accounts in your organization.


---

### 4. 🛑 Permissions Boundaries

Attach to: **IAM Users or Roles**

A **permissions boundary** sets the **maximum permissions** an IAM identity can have, regardless of what its policies allow.

1. The permissions boundary for an IAM entity (user or role) sets the maximum permissions that the entity can have. This can change the effective permissions for that user or role. The effective permissions for an entity are the permissions that are granted by all the policies that affect the user or role.
2. Within an account, the permissions for an entity can be affected by identity-based policies, resource-based policies, permissions boundaries, Organizations SCPs, or session policies.
3. **IAM permission boundaries are supported for users and roles (not groups).**
4. Advanced features to use a managed policy to set the maximum permissions an IAM entity can get.
#### Use case:

- Delegate permissions creation while ensuring no one grants themselves full admin access
    

![[Pasted image 20250722164338.png]]


![[Pasted image 20250722164627.png]]

---

| Concept              | IAM **Permissions Boundary**                   | **Service Control Policy (SCP)**               |
| -------------------- | ---------------------------------------------- | ---------------------------------------------- |
| **Scope of control** | Single **IAM role/user** in **one account**    | Entire **account** (users, roles, even root)   |
| **Level**            | **Account-level** IAM feature                  | **Organization-level** (via AWS Organizations) |
| **Target**           | Limits what a specific **IAM identity** can do | Limits what **anyone** in an account can do    |
| **Used for**         | Fine-grained, delegated permission control     | High-level governance and guardrails           |


### 1. **Si el boundary tiene solo declaraciones de `Allow` (sin `Deny`)**

- El boundary actúa como una **lista blanca**:  
    Solo lo que está en el `Allow` está permitido.
    
- Todo lo que **no esté explícitamente `Allow` dentro del boundary queda bloqueado** aunque la política IAM del rol lo permita.
    
- Esto significa que si solo permites `"ec2:*"` en el boundary, las acciones `s3:*` están bloqueadas.
    

### 2. **Si el boundary tiene un `Deny` explícito (y no tiene un `Allow`)**

- El boundary actúa como una **lista negra**:  
    Se bloquean las acciones explícitamente con `Deny`.
    
- Todo lo demás que **no esté negado explícitamente queda permitido, siempre que la política IAM del rol lo permita**.
    
- Por ejemplo, si tienes solo un `Deny` para `s3:*`, y nada más, entonces las acciones EC2 **sí estarán permitidas** porque no están negadas.



### 5. ⏳ Session Policies

Apply to: **STS sessions** (e.g., `AssumeRole`, `GetSessionToken`)

These are **temporary policies** applied when a session is started. They **limit permissions for that session** only.

#### Use case:

- Temporarily restrict what a federated user can do in a specific session
    

---

### 6. 🧾 Access Control Lists (ACLs) – _Legacy_

Attach to: **S3 objects**, **VPC flow logs**, and a few others

ACLs are an older way to grant permissions, mostly **account-to-account**, but they **lack flexibility and are being deprecated**.

> 🔥 **Avoid using ACLs**. Use resource-based policies instead.

![[Pasted image 20250721170427.png]]
AVOID THEM cause not provide enough granularity

---

### 7. 🧱 Boundary Policies (Optional)

An umbrella concept that includes:

- **Permissions boundaries** (on identities)
    
- **Service control policies** (on accounts)
    

They define **limits on what can be granted** by other policies.




## AWS Resource Access Manager (RAM)

1. Share AWS resources with other AWS accounts.
    
2. **Share with ANY account or those within your organization.**
    
3. Avoid resource duplication.
    
4. VPC subnets (most common)
    
    1. allow to have all the resources launched in the same subnet
    2. must be from the same AWS organizations
    3. cannot share security groups and default VPC
    4. participants can manage their own resources in there
5. In the following examples
    
    1. Account1 owns EC2 and ELB which cannot be modified by Account2 or owner
    2. But network is shared so they can talk to each other using private IP

![[Pasted image 20250722183641.png]]

---

## 🧮 Glossary & Core Concepts

|Term|Description|Use Case|
|---|---|---|
|**IAM Role**|A set of permissions assumed by trusted entities|Cross-account access, EC2/Lambda|
|**IAM Instance Profile**|A container for a role to be used with EC2|Assign role to EC2|
|**IAM Policy**|JSON document that defines permissions|Attach to users, groups, or roles|
|**Trust Policy**|Defines who can assume a role|Required for IAM roles|
|**AssumeRole**|API call to adopt the role’s permissions|Used by EC2, Lambda, federated users|

---

## 📊 Policy Type Comparison Table

|**Policy Type**|**Attached To**|**Grants Permissions**|**Restricts Permissions**|**Key Use Case**|
|---|---|---|---|---|
|Identity-based Policies|Users, Groups, Roles|✅ Yes|❌ No|Assign permissions to IAM identities|
|Resource-based Policies|Resources (S3, etc.)|✅ Yes|❌ No|Grant cross-account access|
|SCPs|AWS Organizations|❌ No|✅ Yes|Organization-wide permission governance|
|Permissions Boundaries|IAM Identities|❌ No|✅ Yes|Safe delegation of permission creation|
|Session Policies|Temporary Sessions|✅ Yes|✅ Yes (at session level)|Fine-grained control over temp access|
|ACLs (Legacy)|S3, VPC Flow Logs|✅ Yes|❌ No|Granular, legacy permissions (avoid)|

---

## ✅ Final Tips for the SAA-C03 Exam

- Know the **differences between identity-based and resource-based policies**
    
- Understand **SCPs don’t grant, only restrict**
    
- Be able to identify when to use **permissions boundaries**
    
- Prefer **roles with STS temporary credentials** over IAM users
    
- Avoid ACLs unless the scenario **explicitly requires them**
    
