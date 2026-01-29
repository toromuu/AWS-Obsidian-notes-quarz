# AWS CloudHSM

![[Pasted image 20221101124807.png]]

> [!NOTE] What is AWS CloudHSM?
> AWS CloudHSM is a cloud-based hardware security module (HSM) that enables you to easily generate and use your own encryption keys on the AWS Cloud.

> [!TIP] TLDR
> A dedicated hardware security device in the cloud for storing and securely using cryptographic keys.

---

## I. Core Concepts

-   **Single-Tenant Hardware:** Unlike AWS KMS, CloudHSM provides you with dedicated, single-tenant HSM instances. You have exclusive access to the hardware.
-   **Compliance:** Meets common regulatory requirements for data security by using FIPS 140-2 Level 3 validated HSMs.
-   **Key Management:** You control the generation and management of your cryptographic keys. AWS manages the hardware, but has no access to your keys.
-   **Key Portability:** Keys can be imported and exported to most other commercially available HSMs.

---

## II. Key Features & Considerations

-   **High Availability:** It is **strongly recommended** to deploy a multi-AZ CloudHSM cluster to prevent key loss and ensure high availability. If a single HSM instance fails and it's not part of a cluster, the keys on it are permanently lost.
-   **No Recovery:** If you delete your keys from a CloudHSM cluster, they are **permanently destroyed** and cannot be recovered. There is no backup or restore mechanism provided by AWS for the key material itself.
-   **Use Cases:**
    -   Offloading SSL/TLS processing for web servers.
    -   Protecting private keys for a certificate authority (CA).
    -   Enabling Transparent Data Encryption (TDE) for Oracle databases.
    -   Any application that requires operations with keys stored in a dedicated, validated hardware device.


A company requires all the data stored in the cloud to be encrypted at rest. To easily integrate this with other AWS services, they must have full control over the encryption of the created keys and also the ability to immediately remove the key material from AWS KMS. The solution should also be able to audit the key usage independently of AWS CloudTrail.

Which of the following options will meet this requirement?

- Use AWS Key Management Service to create a KMS key in a custom key store and store the non-extractable key material in Amazon S3.
- Use AWS Key Management Service to create a KMS key in a custom key store and store the non-extractable key material in AWS CloudHSM.
- Use AWS Key Management Service to create AWS owned Keys and store the non-extractable key material in AWS CloudHSM.
- Use AWS Key Management Service to create AWS managed keys and store the non-extractable key material in AWS CloudHSM.


|Característica|AWS Owned Keys|AWS Managed Keys|Customer Managed Keys|
|---|---|---|---|
|Visible en KMS|❌ No|✅ Sí|✅ Sí|
|Control de acceso|❌ Ninguno|⚠️ Limitado|✅ Completo|
|Rotación automática|❌ No|✅ Cada 1 año|✅ Opcional|
|Coste|✅ Gratis|✅ Gratis|⚠️ **Cobran**|
|Soporte para CloudTrail|❌ No|✅ Limitado|✅ Detallado|
|Recomendado para producción|❌ No|⚠️ Básico|✅ Sí|

The **AWS Key Management Service (KMS)** custom key store feature combines the controls provided by **AWS CloudHSM** with the integration and ease of use of AWS KMS. You can configure your own CloudHSM cluster and authorize AWS KMS to use it as a dedicated key store for your keys rather than the default AWS KMS key store. When you create keys in AWS KMS you can choose to generate the key material in your CloudHSM cluster. KMS Keys that are generated in your custom key store never leave the HSMs in the CloudHSM cluster in plaintext and all AWS KMS operations that use those KMS keys are only performed on your HSMs.

![Figure 1: A cluster of two CloudHSM instances is connected to the KMS front-end hosts to create a customer controlled key store](https://media.tutorialsdojo.com/KMS_01.png)

AWS KMS can help you integrate with other AWS services to encrypt the data that you store in these services and control access to the keys that decrypt it. To immediately remove the key material from AWS KMS, you can use a custom key store. Take note that each custom key store is associated with an AWS CloudHSM cluster in your AWS account. Therefore, when you create an AWS KMS Key in a custom key store, AWS KMS generates and stores the non-extractable key material for the KMS key in an AWS CloudHSM cluster that you own and manage. This is also suitable if you want to be able to audit the usage of all your keys independently of AWS KMS or AWS CloudTrail.

Since you control your AWS CloudHSM cluster, you have the option to manage the lifecycle of your KMS keys independently of AWS KMS. Here are the criteria why you might find a custom key store useful:

1. You have encryption keys that must be safeguarded within a dedicated hardware security module (HSM) under your direct control, adhering to strict single-tenancy requirements.
2. You require the capability to promptly and independently revoke and remove key material from AWS KMS, exercising complete control over the key lifecycle.
3. Your compliance obligations mandate independent auditing and monitoring of all key usage activities, beyond the logging provided by AWS KMS and AWS CloudTrail.

Hence, the correct answer in this scenario is: **Use AWS Key Management Service to create a KMS key in a custom key store and store the non-extractable key material in AWS CloudHSM**.

The option that says: **Use AWS Key Management Service to create a KMS key in a custom key store and store the non-extractable key material in Amazon S3** is incorrect. Amazon S3 is primarily for general storage purposes and does not provide the required level of security and control needed for cryptographic key management. You have to use AWS CloudHSM instead.

The options that says: **Use AWS Key Management Service to create AWS owned Keys and store the non-extractable key material in AWS CloudHSM** and **Use AWS Key Management Service to create AWS managed Keys and store the non-extractable key material in AWS CloudHSM** are both incorrect because the scenario primarily requires you to have full control over the encryption of the created key. AWS owned Keys, and AWS managed Keys are managed by AWS. Moreover, these options do not allow you to audit the key usage independently of AWS CloudTrail.

**References:**

[https://docs.aws.amazon.com/kms/latest/developerguide/custom-key-store-overview.html](https://docs.aws.amazon.com/kms/latest/developerguide/custom-key-store-overview.html)

[https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html)

[https://aws.amazon.com/blogs/security/are-kms-custom-key-stores-right-for-you/](https://aws.amazon.com/blogs/security/are-kms-custom-key-stores-right-for-you/)

**Check out this AWS KMS Cheat Sheet:**

[https://tutorialsdojo.com/aws-key-management-service-aws-kms/](https://tutorialsdojo.com/aws-key-management-service-aws-kms/)