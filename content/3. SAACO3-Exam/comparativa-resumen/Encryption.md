
1. **En tránsito (in transit)**:  
    Usando **SSL/TLS** (https), o cifrado del lado del cliente antes de enviarlos.
    
2. **En reposo (at rest)**:  
    Cifrando los datos **cuando están almacenados** en discos dentro de AWS.
    

---

## 🧩 Tipos de cifrado en Amazon S3

### 🏢 **1. Server-Side Encryption (SSE)**

Amazon S3 se encarga del cifrado y descifrado. Tú subes el archivo normalmente y S3 lo encripta por ti.

Hay 3 variantes:

|Método|¿Quién gestiona la clave?|Características principales|
|---|---|---|
|**SSE-S3**|AWS|S3 usa claves gestionadas automáticamente.|
|**SSE-KMS**|AWS KMS + tú|Puedes controlar acceso a la clave mediante IAM y CloudTrail.|
|**SSE-C**|Tú|Proporcionas tu propia clave con cada solicitud. AWS no la guarda.|

---

### 👤 **2. Client-Side Encryption (CSE)**

Tú cifras el archivo **antes de enviarlo a S3**. S3 almacena el archivo **ya cifrado**, sin saber cómo está cifrado ni con qué clave.

Hay 2 variantes:

|Método|¿Quién gestiona la clave?|
|---|---|
|**CSE + KMS**|AWS KMS + tú|
|**CSE + Clave Maestra personalizada**|Tú|

---

## 🔄 ¿Se pueden combinar SSE y CSE?

❌ **No. Son mutuamente excluyentes.**

- Si **usas Client-Side Encryption**, **S3 ya no cifra nuevamente el archivo**. El objeto se guarda **ya cifrado**, y **S3 lo almacena tal cual**.
    
- No puedes usar **SSE y CSE al mismo tiempo** porque:
    
    - SSE espera datos sin cifrar para cifrarlos por ti.
        
    - CSE ya cifra los datos antes del envío.
        

---

## ✅ ¿Cuándo usar SSE o CSE?

### ✅ Usa **SSE** cuando:

- Quieres simplicidad y que AWS se encargue del cifrado.
    
- Quieres integrar con **KMS** y tener registros de uso de claves.
    
- Necesitas cumplimiento con normativas como PCI, HIPAA, etc.
    

### ✅ Usa **CSE** cuando:

- Tus datos son **altamente sensibles** y **no confías plenamente** en que AWS gestione las claves.
    
- Ya tienes una solución de cifrado local.
    
- Necesitas encriptar datos antes de que toquen la red.
    

---

## 🔑 Relación con AWS KMS

AWS KMS puede usarse en:

- **SSE-KMS**: AWS cifra los objetos en el servidor usando claves de KMS.
    
- **CSE + KMS**: El cliente solicita a KMS una clave de datos y cifra el objeto **antes de subirlo**.
    

En ambos casos se usa AWS KMS, pero en:

- SSE-KMS, el cifrado lo hace **Amazon S3**.
    
- CSE + KMS, el cifrado lo haces tú.
    

---

## 🧠 Resumen final

| Opción                     | ¿Cifra S3? | ¿Cifra el cliente? | ¿Usa KMS? |
| -------------------------- | ---------- | ------------------ | --------- |
| SSE-S3                     | ✅          | ❌                  | ❌         |
| SSE-KMS                    | ✅          | ❌                  | ✅         |
| SSE-C                      | ✅          | ❌                  | ❌         |
| Client-Side + KMS          | ❌          | ✅                  | ✅         |
| Client-Side + Clave propia | ❌          | ✅                  | ❌         |



A company is generating confidential data that is saved on its on-premises data center. As a backup solution, the company wants to upload its data to an Amazon S3 bucket. In compliance with its internal security mandate, the encryption of the data must be done before sending it to S3. The company must spend time managing and rotating the encryption keys as well as controlling who can access those keys.

Which of the following methods can achieve this requirement? (Select TWO.)

- Set up Server-Side Encryption (SSE) with Amazon EC2 key pair.
- Set up Client-Side Encryption using a client-side master key.
- Set up Client-Side Encryption with S3 managed encryption keys.
- Set up Client-Side Encryption with AWS KMS key.
- Set up Server-Side Encryption with keys stored in a separate S3 bucket.

Correct

Data protection refers to protecting data while in transit (as it travels to and from Amazon S3) and at rest (while it is stored on disks in Amazon S3 data centers). You can protect data in transit by using SSL or by using client-side encryption. You have the following options for protecting data at rest in Amazon S3:

**Use Server-Side Encryption** – You request Amazon S3 to encrypt your object before saving it on disks in its data centers and decrypt it when you download the objects.

1. Use Server-Side Encryption with Amazon S3-Managed Keys (SSE-S3)
2. Use Server-Side Encryption with AWS KMS Keys (SSE-KMS)
3. Use Server-Side Encryption with Customer-Provided Keys (SSE-C)

**Use Client-Side Encryption** – You can encrypt data client-side and upload the encrypted data to Amazon S3. In this case, you manage the encryption process, the encryption keys, and related tools.

1. Use Client-Side Encryption with AWS KMS key
2. Use Client-Side Encryption Using a Client-Side Master Key

![Client-Side Encryption with AWS KMS key and client-side master key](https://media.tutorialsdojo.com/bucket_policies_defense_s3.43e6c93a095f2f55b33b30276f4782ab9ec79f47.png)

Hence, the correct answers are:

**– Set up Client-Side Encryption with AWS KMS key.**

**– Set up Client-Side Encryption using a client-side master key.**

The option that says: **Set up Server-Side Encryption with keys stored in a separate S3 bucket** is incorrect because you typically have to use AWS KMS to store your encryption keys or alternatively, choose an AWS managed keys instead to properly implement Server-Side Encryption in Amazon S3. In addition, storing any type of encryption key in Amazon S3 is actually a security risk and is not recommended.

The option that says: **Set up Client-Side encryption with S3 managed encryption keys** is incorrect because you can’t have an Amazon S3 managed encryption key for client-side encryption. As its name implies, an Amazon S3 managed key is fully managed by AWS and also rotates the key automatically without any manual intervention. For this scenario, you have to set up a KMS key that you can manage, rotate, and audit or alternatively, use a client-side master key that you manually maintain.

The option that says: **Set up Server-Side encryption (SSE) with Amazon EC2 key pair** is incorrect because you can’t simply use a key pair of your Amazon EC2 instance for encrypting your S3 bucket. You have to use a client-side master key or a KMS key primarily.

**References:**

[http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingEncryption.html](http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingEncryption.html)

[https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingClientSideEncryption.html](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingClientSideEncryption.html)

[https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)

**Check out this Amazon S3 Cheat Sheet:**

[https://tutorialsdojo.com/amazon-s3/](https://tutorialsdojo.com/amazon-s3/)