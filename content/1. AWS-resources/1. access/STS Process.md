
# AWS Security Token Service (STS)

> [!NOTE] What is AWS STS?
> The AWS Security Token Service (STS) is a web service that enables you to request temporary, limited-privilege credentials for AWS Identity and Access Management (IAM) users or for users that you authenticate (federated users).

> [!TIP] TLDR
> STS provides temporary credentials to users and services. This is the core service that enables IAM Roles to work for both AWS services and external users.

---

## I. Core Concepts for a Solutions Architect

-   **Temporary Credentials:** The fundamental purpose of STS is to grant temporary access. Unlike long-lived access keys associated with an IAM user, STS credentials expire after a defined period (from 15 minutes to 36 hours, depending on the operation).
-   **AssumeRole:** This is the most important STS API call for a Solutions Architect to understand. It allows an IAM identity (a user or a role) to assume a different IAM Role. When assumed, the role provides a set of temporary credentials (Access Key ID, Secret Access Key, and a Session Token) that grant the permissions defined in that role.
-   **Session Token:** When you use temporary credentials from STS, you receive an extra piece of information: a `Session Token`. All API requests made with these temporary credentials **must** include this session token. AWS uses it to validate that the temporary credentials are still valid.

![[Pasted image 20250722150251.png]]

---

## II. Key STS API Operations

| STS API Call                | Use Case                                                              | Default Duration | Max Duration (Configurable) |
| --------------------------- | --------------------------------------------------------------------- | ---------------- | --------------------------- |
| `AssumeRole`                | An IAM identity assuming a role (e.g., cross-account access, EC2 role) | 1 hour           | 12 hours                    |
| `AssumeRoleWithSAML`        | For users federated via a SAML 2.0 identity provider (e.g., ADFS)     | 1 hour           | 12 hours                    |
| `AssumeRoleWithWebIdentity` | For users federated via a Web Identity Provider (e.g., Cognito, Google) | 1 hour           | 1 hour (fixed)              |
| `GetSessionToken`           | For an IAM user to get temporary credentials for themselves (e.g., for MFA) | 12 hours         | 36 hours                    |

---

## III. Common Use Cases

1.  **Cross-Account Access:** A user in Account A assumes a role in Account B to manage resources in Account B. This is the standard, secure way to grant access between AWS accounts.
2.  **IAM Roles for AWS Services:** When you assign an IAM Role to an EC2 instance (via an instance profile), the EC2 service calls `AssumeRole` on behalf of the instance to get temporary credentials. The application running on the instance then uses these credentials.
3.  **Identity Federation:**
    -   **Enterprise Federation (SAML):** An employee logs in via their corporate identity provider (like Active Directory). The provider authenticates the user and then allows them to call `AssumeRoleWithSAML` to get temporary credentials to access AWS.
    -   **Web Identity Federation:** A user signs into a mobile app using Google, Facebook, or Amazon Cognito. The app then uses the token from the provider to call `AssumeRoleWithWebIdentity` to get temporary AWS credentials.
4.  **Enforcing MFA:** The `GetSessionToken` call can be used to get temporary credentials for an IAM user that are only granted *after* the user has authenticated with their Multi-Factor Authentication (MFA) device.

---

## IV. Well-Architected Framework & Best Practices

### 1. Security
-   **Always Prefer Temporary Credentials:** This is the single most important security principle related to access management. Always use IAM Roles and STS to grant temporary access instead of creating long-lived IAM users with access keys.
-   **Identity Federation:** For human users, always prefer federation (SAML or Web Identity) over creating individual IAM users. This allows you to manage user identities in your existing identity provider and removes the need to manage user passwords and access keys in AWS.
-   **Scoped-Down Permissions:** When defining an IAM Role, always apply the principle of least privilege. The temporary credentials provided by STS will only have the permissions that the role allows.
-   **Auditing:** All STS API calls are logged in AWS CloudTrail. This allows you to audit who is requesting access, which roles are being assumed, and from where.

### 2. Operational Excellence
-   **Centralized Access Control:** Using roles for cross-account access simplifies management. Instead of managing hundreds of users in multiple accounts, you manage a few roles and control access to them from a central account.

### 3. Reliability
-   **Credential Caching:** The AWS SDKs automatically handle the process of calling STS, retrieving temporary credentials, and caching them until they expire. This is a critical feature that makes using roles seamless for applications. Developers do not need to manually manage the credential rotation process.

