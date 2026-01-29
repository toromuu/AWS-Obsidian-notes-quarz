
1. **IAM is a free service.**
    
2. To sign in to the AWS Management Console as an IAM user, you must provide your account ID or account alias in addition to your user name and password.
    
3. To sign in programmatically (CLI and API), you must provide access key ID and secret access key.
    
4. If a company is using Microsoft Active Directory which implements Security Assertion Markup Language (SAML), you can set up a SAML-Based Federation for API Access to your AWS cloud. In this way, you can easily connect to AWS using the login credentials of your on-premises network.
    
5. Access keys → API calls; Key pair → logging in EC2
    
6. **You can assign a role to an EC2 instance that is already running. Only one role per EC2.**
    
7. You must grant an IAM user two distinct permissions to successfully launch EC2 instances with roles:
    
    1. Permission to launch EC2 instances.
    2. Permission to associate an IAM role with EC2 instances.
8. **You can create a managed policy and assign it to the group of users and the role on the Amazon EC2 instance.**
    
9. **Can users SSH to EC2 instances using their AWS username and password? No, you need the key pair!**
    
10. We can utilize AWS Config to check for compliance on the password policy by configuring the Config rule to check the `IAM_PASSWORD_POLICY` on an account.
    
11. IAM is eventually consistent.
    
12. APIs can be enabled to use MFA protection.
    
13. **Users, roles, federated users and applications are all "principals". Your root account is your "first principal".**
    
14. **By default, a brand new IAM user has NO permissions. You must grant access keys and attach necessary permissions to enable them to take any action.**
    
15. AWS Service Role is a role that a service assumes to perform actions in your account on your behalf.
    
16. You can manage and rotate programmatically a user's access keys and X.509 certificates via the IAM APIs, AWS CLI, or IAM console.
    
17. **AWS recommend that you use the AWS SDKs to make programmatic API calls to IAM. However, you can also use the IAM Query API to make direct calls to the IAM web service. An access key ID and secret access key must be used for authentication when using the Query API.**
    
18. Currently, IAM users can use their SSH keys only with AWS CodeCommit to access their repositories.
    
19. You assume an IAM role by calling the AWS Security Token Service (STS) AssumeRole APIs (in other words, `AssumeRole`, `AssumeRoleWithWebIdentity`, and `AssumeRoleWithSAML`). These APIs return a set of temporary security credentials that applications can then use to sign requests to AWS service APIs.
    
20. **There is no limit to the number of IAM roles you can assume, but you can only act as one IAM role when making requests to AWS services.**
    
21. You can log IAM actions, STS actions, and AWS Management Console sign-ins by activating AWS CloudTrail.
    
22. If you got your certificate from a third-party CA, import the certificate into **AWS Certificate Manager** OR upload it to the **IAM Certificate Store**.

[Techniques for writing least privilege IAM policies | AWS Security Blog](https://aws.amazon.com/blogs/security/techniques-for-writing-least-privilege-iam-policies/)


1. Don’t use the root account except for AWS account setup
    
2. **"Users" and "Groups" are for people
    
3. "Permissions" are governed by "Policies" which are in JSON format.
    
4. An IAM group is a collection of IAM users. Groups let you specify permissions for multiple users, which can make it easier to manage the permissions for those users.
    
    1. Groups are collections of users and have policies attached to them
    2. **A group is not an identity and cannot be identified as a principal in an IAM policy**
    3. Use groups to assign permissions to users
    4. IAM groups cannot be used to group EC2 instances
    5. **Groups cannot belong to other groups i.e. no nesting!**
    6. **CANNOT add role to a group**
    7. Only users and services can assume a role to take on permissions (NOT groups)

		![[Pasted image 20250722124101.png]]


5. IAM comes with managed policies.
    
6. **It's best to give users least amount of permissions they need to perform their job.**
    
7. IAM Federation - Big enterprises have their own repo of users that can be integrated with IAM. This way, one can login into AWS using their company credentials (SAML).
    
8. **One IAM user per physical person.**
    
9. **IAM roles cannot make direct requests to AWS services**; **they are meant to be assumed** by authorized entities, such as IAM users, applications, or AWS services such as EC2. Use IAM roles to delegate access within or between AWS accounts.
    
10. IAM credentials should never be shared.
    
11. Never use root account except for initial setup.
    
12. Always create an IAM user when setting up AWS!
    


• Users: mapped to a physical user, has a password for AWS Console
• Groups: contains users only
• Policies: JSON document that outlines permissions for users or groups
• Roles: for EC2 instances or AWS services
• Security: MFA + Password Policy
• AWS CLI: manage your AWS services using the command-line
• AWS SDK: manage your AWS services using a programming language
• Access Keys: access AWS using the CLI or SDK
• Audit: IAM Credential Reports & IAM Access Advisor