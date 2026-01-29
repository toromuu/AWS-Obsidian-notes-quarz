# IAM Password Policy & MFA

> [!NOTE] What are Password Policies and MFA?
> An IAM Password Policy allows you to enforce password complexity rules for your IAM users. Multi-Factor Authentication (MFA) adds a second layer of security on top of a username and password, requiring users to provide a unique authentication code from a physical or virtual device.

---

## I. IAM Password Policy

A strong password policy is the first line of defense for user-based authentication. It allows an administrator to set account-wide rules for IAM user passwords.

### Configurable Password Rules
-   **Minimum Length:** Enforce a minimum number of characters.
-   **Character Requirements:** Require specific character types:
    -   Uppercase letters (A-Z)
    -   Lowercase letters (a-z)
    -   Numbers (0-9)
    -   Non-alphanumeric characters (!@#$%)
-   **Password Expiration:** Force users to change their passwords after a specified number of days.
-   **Prevent Password Reuse:** Remember a specified number of previous passwords to prevent users from reusing them.
-   **Allow Users to Change Password:** You can grant or deny IAM users the ability to change their own passwords.

![[Pasted image 20250722153732.png]]

---

## II. Multi-Factor Authentication (MFA)

MFA is the single most effective way to enhance account security. It protects against compromised credentials by requiring a second factor of authentication that only the legitimate user possesses.

![[Pasted image 20250722153701.png]]

### Supported MFA Device Types

1.  **Virtual MFA Devices (Recommended)**
    -   An application that runs on a smartphone or computer and emulates a physical MFA device.
    -   **Examples:** Google Authenticator, Authy, Microsoft Authenticator.
    -   **How it works:** The app generates a time-based, six-digit code that the user enters during sign-in.
    -   **Best for:** Most use cases. It's free, easy to set up, and widely supported.
    ![[Pasted image 20250722153814.png]]

2.  **U2F (Universal 2nd Factor) Security Key**
    -   A physical USB device that supports the FIDO U2F standard.
    -   **Examples:** YubiKey.
    -   **How it works:** The user inserts the key into a USB port and taps it to authenticate.
    -   **Best for:** High-security environments. It's resistant to phishing attacks. A single device can be associated with multiple IAM or root users.
    ![[Pasted image 20250722153834.png]]

3.  **Hardware Key Fob MFA Device**
    -   A small, physical hardware device that generates a new numeric code every time a button is pressed.
    -   **Provider:** Gemalto.
    -   **Best for:** Situations where a smartphone or USB device is not practical.
    ![[Pasted image 20250722153848.png]]

---



## III. Well-Architected Framework & Best Practices

### 1. Security
-   **MFA on Root Account is MANDATORY:** The absolute first thing you should do after creating an AWS account is enable MFA on the root user.
-   **Enforce MFA for All IAM Users:** Enable and enforce MFA for all human users who have console access. You can create an IAM policy with a condition that denies all actions if `aws:MultiFactorAuthPresent` is `false`.
-   **Combine with a Strong Password Policy:** A strong password policy and MFA together provide robust protection for your user accounts.
-   **Root Account Access:** The root account cannot use federated login (SSO). It must always sign in with root credentials. This is why protecting it with MFA is critically important.

### 2. Operational Excellence
-   **Automate Compliance Checking:** Use AWS Config to deploy rules that continuously check for compliance with your password policy and verify that MFA is enabled on the root account.
-   **Clear User Guidance:** Provide clear instructions to your users on how to set up and use their MFA devices.

### 3. Reliability
-   **Backup MFA Devices:** For critical users (especially the root account), consider setting up a backup MFA device in case the primary one is lost or becomes unavailable. Users with virtual MFA devices should be encouraged to use apps that support cloud backup and sync (like Authy).
