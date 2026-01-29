
# AWS IAM Identity Center (formerly AWS SSO)
## TLDR
Similar to [[Cognito]] but for access and auth to AWS itself, rather then Applications running in AWS.

![[Pasted image 20250721155935.png]]

Azure AD (IdP) → SAML → Identity Center → AWS Accounts
Identity Center Built-in Directory (IdP) → Identity Center Service → AWS Accounts

AWS IAM Identity Center is a centralized identity service that provides single sign-on (SSO) access to multiple AWS accounts and cloud applications. It's a key component for implementing strong identity foundation at scale.


- With identity federation, external identities are granted secure access to resources in your AWS account without having to create IAM users. These external identities can come from your corporate identity provider (such as Microsoft Active Directory or from the AWS Directory Service) or from a web identity provider (such as Amazon Cognito, Login with Amazon, Facebook, Google, or any OpenID Connect-compatible provider).
- Federated users (aka external identities) are users you manage outside of AWS in your corporate directory, but to whom you grant access to your AWS account using temporary security credentials. **They differ from IAM users, which are created and maintained in your AWS account.**
- When you request temporary security credentials for your federated user using an `AssumeRole` API, you can optionally include an access policy with the request. **The federated user’s privileges are the intersection of permissions granted by the access policy passed with the request and the access policy attached to the IAM role that was assumed.**
- Once the identity federation console session times out, the user is presented with a message stating that the console session has timed out and that they need to request a new session.
- Prefer Cognito over `AssumeRoleWithWebIdentity` API.


### Key Features:

**Centralized Identity Management**: You can manage users and groups in one place, whether they're stored in Identity Center's internal directory or connected to external identity sources like Active Directory or third-party providers.

**Multi-Account Access**: Users can access multiple AWS accounts through a single sign-on experience. You assign users or groups to AWS accounts and define their permission levels through permission sets.

**Permission Sets**: These are templates that define what level of access users have in specific AWS accounts. They're essentially collections of policies that get applied when users assume roles in target accounts.

**Temporary Credentials**: When users sign in, they receive temporary, limited-time credentials rather than long-term access keys, enhancing security.

**Application Integration**: Beyond AWS accounts, Identity Center can provide SSO access to SAML-enabled cloud applications like Salesforce, Office 365, or custom applications.

![[Pasted image 20250721160917.png]]

IAM Identity Center can act as both:

**SAML Service Provider**: When integrated with external identity providers like Active Directory, Okta, or Azure AD. Your corporate IdP sends SAML assertions to Identity Center.

**SAML Identity Provider**: When providing SSO to external SAML-enabled applications. Identity Center generates SAML assertions for these applications.


### Traditional Single Account Approach

In a **single AWS account**, you would typically use:

- **Direct SAML Federation with IAM**: You configure SAML identity providers directly in IAM
- **IAM Roles for SAML**: Create IAM roles that trust your SAML IdP
- **Direct AssumeRoleWithSAML**: Users authenticate with your corporate IdP, receive SAML assertions, and use them to assume IAM roles directly

AWS recommends Identity Center as the **preferred approach** for:

- Multi-account environments
- SSO requirements
- Integration with external identity systems
- Simplified user management

The exam will likely favor Identity Center solutions over direct IAM federation when given architectural choices, as it aligns with AWS Well-Architected Framework principles of operational excellence and security.

**Bottom Line**: You can achieve strong identity foundation without Identity Center, but it's more complex to implement and maintain. Identity Center is the "AWS way" of simplifying identity management at scale.


# SAML (Security Assertion Markup Language)

SAML is an XML-based standard for exchanging authentication and authorization data between an identity provider (IdP) and service provider (SP).


### How SAML Works:

**Three Main Components**:

- **Identity Provider (IdP)**: Authenticates users and provides identity assertions (e.g., Active Directory Federation Services, Okta, Azure AD). AWS can use his own Identity provider call Directory service
- **Service Provider (SP)**: The application or service that relies on the IdP for authentication (e.g., AWS, Salesforce)
- **User/Principal**: The entity requesting access

**SAML Flow**:

1. User attempts to access a service (SP)
2. SP redirects user to configured IdP
3. User authenticates with IdP ( MFA claim --> pingID)
4. IdP creates a SAML assertion containing user identity and attributes
5. IdP sends assertion back to SP (usually via user's browser)
6. SP validates the assertion and grants access

![[Pasted image 20250721155603.png]]
### SAML Assertions:

SAML assertions are XML documents containing:

- **Authentication statements**: Confirming user authentication
- **Attribute statements**: User attributes (name, email, groups, etc.)
- **Authorization statements**: What the user is authorized to do


![[Pasted image 20250722170940.png]]
