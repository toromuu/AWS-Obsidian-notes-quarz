# EC2 Instance Connect

![[Pasted image 20221030212844.png]]

> [!NOTE] What is EC2 Instance Connect?
> EC2 Instance Connect provides a simple and secure way to connect to your Linux instances using Secure Shell (SSH). It uses IAM policies to control SSH access and removes the need to manage and share SSH keys.

> [!TIP] TLDR
> It allows you to SSH into your EC2 instances directly from the AWS Console or using the AWS CLI, without managing SSH keys.

---

## I. Core Concepts for a Solutions Architect

-   **How it Works:** When you request to connect, Instance Connect generates a new, one-time-use SSH public key. It pushes this key to the instance's metadata, where it remains for 60 seconds. The IAM permissions of the user making the request are validated, and if authorized, the user can connect using the corresponding private key.
-   **Key-less Access:** The primary benefit is eliminating the need for users to manage their own persistent SSH key pairs. This significantly improves the security posture.
-   **Two Ways to Connect:**
    1.  **AWS Console:** A browser-based SSH client is available directly in the EC2 console.
    2.  **CLI:** Use the `aws ec2-instance-connect ssh` command.

---

## II. Requirements & Setup

-   **Supported AMIs:** The EC2 instance must be running a supported Linux distribution (e.g., Amazon Linux 2, Ubuntu). The EC2 Instance Connect agent is pre-installed on many modern AMIs.
-   **IAM Permissions:** The IAM user or role needs specific permissions:
    -   `ec2-instance-connect:SendSSHPublicKey`: This allows the user to push the one-time public key to the instance.
    -   You can add a condition to restrict access to specific instances based on tags or other attributes.
-   **Network Path:** There must be a network path from the user to the instance's SSH port (port 22).
    -   If the instance has a public IP, the user connects over the internet. The instance's Security Group must allow inbound traffic on port 22 from the user's IP address.
    -   If the instance is in a private subnet, the user must have a path to it (e.g., via a VPN or Direct Connect).

---

## III. Well-Architected Framework & Best Practices

### 1. Security
-   **Centralized Access Control:** Access is controlled entirely through IAM policies, not static SSH keys distributed among users. This makes it easy to grant and revoke access centrally.
-   **Auditing:** Every connection attempt is logged in AWS CloudTrail. This provides a clear audit trail of who accessed which instance and when, which is crucial for security monitoring and compliance.
-   **Eliminates Shared Keys:** It solves the security problem of multiple administrators sharing the same SSH key (`.pem` file), which makes auditing and revocation difficult.
-   **Short-Lived Keys:** The use of one-time, 60-second keys drastically reduces the risk of a compromised key being used for unauthorized access.
-   **Alternative to Bastion Hosts:** For simple SSH access, Instance Connect can be a more secure and less complex alternative to setting up and managing a traditional bastion host.

### 2. Operational Excellence
-   **Simplified Onboarding:** Granting SSH access to a new developer is as simple as adding them to the appropriate IAM group. There is no need to securely distribute key files.
-   **Reduced Management Overhead:** Eliminates the operational burden of rotating, revoking, and managing SSH keys for your entire team.

### 3. Reliability
-   **Dependency:** The service relies on the instance's ability to communicate with the EC2 metadata service and the Instance Connect service endpoint. Ensure your network configuration (Security Groups, Network ACLs) allows this communication.