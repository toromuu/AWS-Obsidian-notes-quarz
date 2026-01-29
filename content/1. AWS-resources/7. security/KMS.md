
# AWS Key Management Service (KMS)

> [!NOTE] What is AWS KMS?
> AWS Key Management Service (KMS) makes it easy for you to create and manage cryptographic keys and control their use across a wide range of AWS services and in your applications.

> [!TIP] TLDR
> When you hear "encryption" for an AWS service, it's almost always KMS. It's a managed service for creating and controlling the keys that encrypt your data.

---
KMS + in S3

AWS KMS is a service that combines secure, highly available hardware and software to provide a key management system scaled for the cloud. Amazon S3 uses server-side encryption with AWS KMS (SSE-KMS) to encrypt your S3 object data. Also, when SSE-KMS is requested for the object, the S3 checksum as part of the object's metadata, is stored in encrypted form.

If you use KMS keys, you can use AWS KMS through the AWS Management Console or the AWS KMS API to do the following:

1. Centrally create, view, edit, monitor, enable or disable, rotate, and schedule deletion of KMS keys.
    
2. Define the policies that control how and by whom KMS keys can be used.
    
3. Audit their usage to prove that they are being used correctly. Auditing is supported by the AWS KMS API, but not by the AWS KMSAWS Management Console.
    

When you enable automatic key rotation for a KMS key, AWS KMS generates new cryptographic material for the KMS key every year.

AWS KMS keys: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q50-i2.jpg)

 via - [https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)

For the given use case, you can set up server-side encryption with AWS KMS Keys (SSE-KMS) with automatic key rotation.


## I. Encryption Fundamentals

-   **In-Flight Encryption (TLS/SSL):** Protects data as it moves between a client and a server, preventing Man-in-the-Middle (MITM) attacks.
-   **Server-Side Encryption (SSE):** Data is encrypted *after* it is received by the server (at rest). The service (e.g., S3, EBS) manages the encryption and decryption transparently, often using KMS.
-   **Client-Side Encryption:** Data is encrypted by the client *before* it is sent to the server. The server never sees the unencrypted data. This often involves using a client-side library and can leverage envelope encryption.

---

## II. KMS Overview

![[Pasted image 20250724102201.png]]

-   **Centralized Key Management:** Provides a single point of control to manage cryptographic keys.
-   **IAM Integration:** Fully integrated with AWS IAM for authentication and authorization.
-   **Service Integration:** Seamlessly integrated into many AWS services, including:
    -   Amazon S3
    -   Amazon EBS
    -   Amazon RDS
    -   Amazon Redshift
-   **Auditability:** All API calls to KMS are logged in AWS CloudTrail for security and regulatory compliance.
-   **Regional Service:** KMS keys are **bound to a specific AWS Region** and cannot be used in other regions.

### Customer Master Keys (CMKs)

A CMK is the primary resource in KMS, used to generate, encrypt, and decrypt data keys.

| Type | Description | Use Case | Key Access |
| :--- | :--- | :--- | :--- |
| **Symmetric (AES-256)** | A single key is used for both encryption and decryption. | The standard for most AWS services and required for envelope encryption. | You never get direct access to the unencrypted key material; you must call the KMS API. |
| **Asymmetric (RSA & ECC)** | A mathematically related public key (for encryption) and private key (for decryption) pair. | Used for signing operations or for encryption when you cannot call the KMS API directly (e.g., with an offline client). | The public key is downloadable, but the private key remains within KMS. |

### Types of CMKs by Management

1.  **AWS Managed CMK:** Created, managed, and used on your behalf by an AWS service integrated with KMS. (Free)
2.  **Customer Managed CMK:** Created, owned, and managed by you. You have full control over the key policy, rotation, etc. ($1/month)
3.  **Imported Key Material:** You can import your own 256-bit symmetric key material into a CMK. ($1/month)

> [!IMPORTANT]
> KMS is designed for encrypting small amounts of data (up to 4 KB) per API call. For data larger than 4 KB, you must use **envelope encryption**.

---

## III. KMS Key Policies

-   **Primary Access Control:** Key policies are the primary way to control access to your CMKs. They are similar to S3 bucket policies. **You cannot control access without them.**
-   **Default Key Policy:** If you don't provide a policy, a default one is created that gives the AWS account (root user) full access to the key.
-   **Custom Key Policy:** Allows you to define specific users and roles that can use or manage the key. This is essential for implementing the principle of least privilege and for enabling cross-account access.

### Granting Access to a KMS Key

To give an IAM principal (user or role) access to a KMS key, you must ensure **both** of the following are true:
1.  The **KMS Key Policy** must grant the principal the necessary permissions.
2.  The principal's **IAM Policy** must allow the required KMS API actions (e.g., `kms:Decrypt`, `kms:GenerateDataKey`).

### Cross-Account Snapshot Sharing Example

1.  Create a snapshot of an EBS volume encrypted with your **Customer Managed CMK**.
2.  Attach a **KMS Key Policy** to your CMK that allows the target AWS account to use the key.
3.  Share the encrypted snapshot with the target account.
4.  In the target account, create a **copy** of the shared snapshot. During the copy process, re-encrypt it using a CMK that belongs to the target account.
5.  Create a new EBS volume from the copied and re-encrypted snapshot.

---

## IV. Envelope Encryption

When your data is larger than 4 KB, you use envelope encryption:
1.  You request a new data key from KMS by calling the `GenerateDataKey` API.
2.  KMS uses your CMK to generate a new data key. It returns two versions: a **plaintext** version and a **ciphertext** (encrypted) version.
3.  You use the **plaintext data key** to encrypt your large data object locally.
4.  You then discard the plaintext data key from memory.
5.  You store the **encrypted data key** alongside your encrypted data.
6.  To decrypt, you retrieve the encrypted data key, send it to the KMS `Decrypt` API, and KMS uses your CMK to decrypt it, returning the plaintext data key. You can then decrypt your large data object.

---

USE CASE

A company has historically operated only in the `us-east-1` region and stores encrypted data in Amazon S3 using SSE-KMS. As part of enhancing its security posture as well as improving the backup and recovery architecture, the company wants to store the encrypted data in Amazon S3 that is replicated into the `us-west-1` AWS region. The security policies mandate that the data must be encrypted and decrypted using the same key in both AWS regions.

Which of the following represents the best solution to address these requirements?


**Create a new Amazon S3 bucket in the `us-east-1` region with replication enabled from this new bucket into another bucket in `us-west-1` region. Enable SSE-KMS encryption on the new bucket in `us-east-1` region by using an AWS KMS multi-region key. Copy the existing data from the current Amazon S3 bucket in `us-east-1` region into this new Amazon S3 bucket in `us-east-1` region**

AWS KMS supports multi-region keys, which are AWS KMS keys in different AWS regions that can be used interchangeably – as though you had the same key in multiple regions. Each set of related multi-region keys has the same key material and key ID, so you can encrypt data in one AWS region and decrypt it in a different AWS region without re-encrypting or making a cross-region call to AWS KMS.

You can use multi-region AWS KMS keys in Amazon S3. However, Amazon S3 currently treats multi-region keys as though they were single-region keys, and does not use the multi-region features of the key.

Multi-region AWS KMS keys: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q46-i1.jpg)

 via - [https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html)

For the given use case, you must create a new bucket in the `us-east-1` region with replication enabled from this new bucket into another bucket in `us-west-1` region. This would ensure that the data is available in another region for backup and recovery purposes. You should also enable SSE-KMS encryption on the new bucket in `us-east-1` region by using an AWS KMS multi-region key so that the data can be encrypted and decrypted using the same key in both AWS regions. Since the existing data in the current bucket was encrypted using the AWS KMS key restricted to the `us-east-1` region, so data must be copied to the new bucket in `us-east-1` region for replication as well as multi-region KMS key based encryption to kick-in.

To require server-side encryption of all objects in a particular Amazon S3 bucket, you can use a policy. For example, the following bucket policy denies the upload object (s3:PutObject) permission to everyone if the request does not include the x-amz-server-side-encryption header requesting server-side encryption with SSE-KMS.

```
{
   "Version":"2012-10-17",
   "Id":"PutObjectPolicy",
   "Statement":[{
         "Sid":"DenyUnEncryptedObjectUploads",
         "Effect":"Deny",
         "Principal":"*",
         "Action":"s3:PutObject",
         "Resource":"arn:aws:s3:::DOC-EXAMPLE-BUCKET1/*",
         "Condition":{
            "StringNotEquals":{
               "s3:x-amz-server-side-encryption":"aws:kms"
            }
         }
      }
   ]
}
```

The following example IAM policies show statements for using AWS KMS server-side encryption with replication.

In this example, the encryption context is the object ARN. If you use SSE-KMS with an Amazon S3 Bucket Key enabled, you must use the bucket ARN as the encryption context.

```
{
    "Version": "2012-10-17",
    "Statement": [{
            "Action": ["kms:Decrypt"],
            "Effect": "Allow",
            "Resource": "List of AWS KMS key ARNs used to encrypt source objects.",
            "Condition": {
                "StringLike": {
                    "kms:ViaService": "s3.source-bucket-region.amazonaws.com",
                    "kms:EncryptionContext:aws:s3:arn": "arn:aws:s3:::source-bucket-name/key-prefix1/*"
                }
            }
        },

        {
            "Action": ["kms:Encrypt"],
            "Effect": "Allow",
            "Resource": "AWS KMS key ARNs (for the AWS Region of the destination bucket 1). Used to encrypt object replicas created in destination bucket 1.",
            "Condition": {
                "StringLike": {
                    "kms:ViaService": "s3.destination-bucket-1-region.amazonaws.com",
                    "kms:EncryptionContext:aws:s3:arn": "arn:aws:s3:::destination-bucket-name-1/key-prefix1/*"
                }
            }
        },
        {
            "Action": ["kms:Encrypt"],
            "Effect": "Allow",
            "Resource": "AWS KMS key ARNs (for the AWS Region of destination bucket 2). Used to encrypt object replicas created in destination bucket 2.",
            "Condition": {
                "StringLike": {
                    "kms:ViaService": "s3.destination-bucket-2-region.amazonaws.com",
                    "kms:EncryptionContext:aws:s3:arn": "arn:aws:s3:::destination-bucket-2-name/key-prefix1*"
                }
            }
        }
    ]
}
```

Incorrect options:

**Change the AWS KMS single region key used for the current Amazon S3 bucket into an AWS KMS multi-region key. Enable Amazon S3 batch replication for the existing data in the current bucket in `us-east-1` region into another bucket in `us-west-1` region** - Amazon S3 batch replication can certainly be used to replicate the existing data in the current bucket in `us-east-1` region into another bucket in `us-west-1` region.

**However, you cannot convert an existing single-Region key to a multi-Region key.** This design ensures that all data protected with existing single-Region keys maintain the same data residency and data sovereignty properties. So this option is incorrect.

**Enable replication for the current bucket in `us-east-1` region into another bucket in `us-west-1` region. Share the existing AWS KMS key from `us-east-1` region to `us-west-1` region** - You cannot share an AWS KMS key to another region, so this option is incorrect.




## V. KMS vs. CloudHSM

| Feature | AWS KMS | AWS CloudHSM |
| :--- | :--- | :--- |
| **Tenancy** | Multi-tenant | **Single-tenant (dedicated hardware)** |
| **Management**| AWS manages the key infrastructure (software-based). | You manage the keys, AWS manages the hardware. |
| **Control** | High-level control via IAM and key policies. | Direct control over keys and cryptographic operations. |
| **Compliance** | FIPS 140-2 Level 2 | **FIPS 140-2 Level 3** |
5. HSM device is tamper resistant, FIPS 140-2 Level 3 compliance
6. HSM clusters are spread across multi-AZ (must setup yourself)
7. Supports both symmetric and asymmetric keys
8. No free tier available
9. Must use the CloudHSM client software
10. Supported by Redshift
11. Good option to use along side SSE-C encryption
12. **If the HSM is zeroized and you did not have a copy of keys stored somewhere else, they are lost permanently. AWS cannot recover it.**

# AWS Key Managed Service
- create and manage cryptographic keys
- control use of keys
- FIPS 140-2 valid
- used for ebs encryption
- integrated with iam for auth
- Can audit use of keys via CloudTrail
- 3 cent per 10000 api calls
- scoped per region
## Key Types

### Symetric
- AES256 keys
- single key to encrypt and decrypt
- AWS services which use KMS use this
- you can only get this key via api call

### Asymetric
- public key (encrypt)
- private key (decrypt)
- can download public key
- private key only api
- use case: encryption outside of aws which access to api

### Free
- aws managed
### Customer Manged Key (CMK)
- 1 dollar a month
- created or imported in kms

## Key Rotation

### AWS Manged key
- automatic every 1 year

### CMK
- must be enabled
- automatic very uear
- if importet only manual rotation with use of alias

## Key Policies
- similar to s3 policies
- controll access to kms
- default = everyone in this account can use the key
- use for cross account

## Multi Region Keys
- keys are replicated with same id into diffrent region
- encrypt and decypt in other keys
- use case to encrypt global services (auroa global, dynamo global tables)