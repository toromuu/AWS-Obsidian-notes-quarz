# AWS Security Token Service (STS)

> [!NOTE] What is AWS STS?
> AWS Security Token Service (STS) is a web service that enables you to request temporary, limited-privilege credentials for AWS Identity and Access Management (IAM) users or for users that you authenticate (federated users).

---

## I. Core Concepts

-   **Temporary Credentials:** The primary function of STS is to grant temporary security credentials that control access to your AWS resources.
-   **Functionality:** These temporary credentials work almost identically to the long-term access key credentials that standard IAM users possess, but they expire after a defined period.
-   **Use Cases:**
    -   **Cross-Account Access:** Allowing users or services in one AWS account to access resources in another.
    -   **Identity Federation:** Granting access to users from an external identity provider (like Active Directory or a web identity provider like Google/Facebook).
    -   **IAM Roles:** Providing temporary permissions to services running on EC2 instances or other AWS resources.

---

## II. Key API Calls

-   **`AssumeRole`:**
    -   The most common STS API call.
    -   Used to obtain temporary security credentials for an IAM role.
    -   Returns an Access Key ID, a Secret Access Key, and a Session Token.
-   **`GetFederationToken`:**
    -   Used to obtain temporary credentials for a federated user.
-   **`GetSessionToken`:**
    -   Used to get temporary credentials for an existing IAM user. Useful for providing an extra layer of security or for users in untrusted environments.

---

## III. How it Works (Example: `AssumeRole`)

1.  An IAM principal (user or service) makes an `sts:AssumeRole` API call to AWS.
2.  STS authenticates the principal and verifies that it has permission to assume the specified role.
3.  STS returns a set of temporary credentials (Access Key ID, Secret Access Key, Session Token).
4.  The principal uses these temporary credentials to make API calls to AWS services. The permissions are defined by the IAM role that was assumed.
5.  The credentials automatically expire after the specified duration (e.g., 1 hour).