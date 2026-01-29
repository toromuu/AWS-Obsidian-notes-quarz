| Característica                  | **VPN (Site-to-Site)**                   | **Direct Connect (DX)**                       | **DX + VPN de respaldo**                 | **VPN CloudHub**                         | **Client VPN**                               | **Transit Gateway (TGW)**                            | **Direct Connect Gateway (DXGW)**                  |
| ------------------------------- | ---------------------------------------- | --------------------------------------------- | ---------------------------------------- | ---------------------------------------- | -------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------- |
| 🔌 **Tipo de conexión**         | Túnel IPsec sobre **Internet**           | **Conexión física privada** a AWS             | DX como principal + VPN como backup      | VPN múltiple entre sitios vía AWS        | VPN SSL por cliente individual               | Enrutamiento centralizado entre VPCs, VPNs, DX       | Conecta DX a múltiples VPCs en diferentes regiones |
| 🔐 **Seguridad**                | Cifrado IPsec                            | No cifrado, pero es privado y dedicado        | VPN cifrada, DX privada                  | IPsec                                    | Cifrado TLS (SSL)                            | Se integra con IPsec y DX, control mediante rutas    | Seguridad basada en conexiones DX y políticas VPC  |
| 🌐 **Medio de transporte**      | Internet público                         | Red privada dedicada de AWS Partner           | Ambos                                    | Internet                                 | Internet                                     | Red privada (DX) o Internet (VPN), según adjuntos    | Red privada (DX)                                   |
| 🚀 **Velocidad / Latencia**     | Variable (depende del Internet)          | Baja latencia, alto rendimiento               | Alta con failover automático             | Igual que VPN                            | Variable (según red del usuario)             | Alta eficiencia para múltiples conexiones            | Alta (según DX)                                    |
| 📦 **Ancho de banda**           | Hasta 1.25 Gbps (teórico)                | Desde 50 Mbps hasta 100 Gbps                  | Igual que DX principal                   | Limitado por Internet                    | Limitado por usuario                         | Escalable según enlaces DX/VPN conectados            | Depende del Direct Connect usado                   |
| 💰 **Costo**                    | Bajo (solo tráfico y túneles)            | Alto (conexión física, puerto, transferencia) | Medio (más costoso que solo VPN)         | Bajo                                     | Por conexión por usuario                     | Medio (coste por adjuntos, tráfico entre VPCs)       | Bajo por sí solo; depende del DX asociado          |
| 🕒 **Tiempo de implementación** | Rápido (en minutos)                      | Lento (puede tardar semanas)                  | Medio (requiere ambas configuraciones)   | Rápido                                   | Rápido (cliente instala VPN)                 | Medio (requiere configuración de adjuntos)           | Medio (requiere DX y asociación de VPCs)           |
| 🧰 **Casos de uso típicos**     | Conexión básica o respaldo de DX         | Producción crítica, Big Data, backups masivos | Alta disponibilidad en entornos críticos | Conectar varias oficinas a través de AWS | Teletrabajo, accesos móviles                 | Conectar múltiples VPCs y redes híbridas             | Conectar DX a varias VPCs/regiones desde on-prem   |
| 🧠 **Administra acceso a VPC**  | Sí, mediante VPN Gateway                 | Sí, mediante Virtual Interface (VIF)          | Sí                                       | Sí, con múltiples túneles                | Sí, mediante políticas de cliente            | Sí, centraliza acceso a muchas VPCs y conexiones     | Sí, permite acceso a varias VPCs mediante DX       |
| 🧭 **Requiere hardware local?** | Sí, router/firewall compatible con IPsec | Sí, router físico o conexión con proveedor    | Sí, ambos                                | Sí, en cada sitio remoto                 | No (cliente se conecta desde su dispositivo) | No necesariamente (se conecta a VPN o DX ya activos) | Sí, necesita infraestructura para DX               |
| 🌍 **Tránsito entre regiones**  | No (una VPN es regional)                 | No directamente                               | No                                       | No                                       | No                                           | **Sí, soporta múltiples regiones**                   | **Sí, conecta regiones distintas con DX**          |
## 🧠 **Resumen del caso**

Una aseguradora usa **SAP HANA on-premises** y **NO puede migrarlo** a la nube por requisitos del cliente. Sin embargo, necesita integrarlo con sistemas ya desplegados en AWS en una **VPC**.

La solución propuesta es una **VPN Site-to-Site**, que permite conexión **segura, cifrada y directa** entre la red local y la VPC de AWS.

---

## ✅ **Pregunta: Qué se necesita configurar _fuera de la VPC_** para que esta conexión VPN funcione correctamente?

### ✅ **Respuesta correcta:**

> **Una dirección IP estática, enrutada por Internet, del dispositivo de red (Customer Gateway) on-premises.**

---

## 📡 **Arquitectura típica de Site-to-Site VPN en AWS**

|Lado AWS (VPC)|Lado on-premises|
|---|---|
|**Virtual Private Gateway (VGW)**|**Customer Gateway (CGW)**|
|VPN administrada por AWS (IPsec)|Router/firewall con IP pública (static)|
|Route table → apunta al VGW|Debe aceptar tráfico y túnel hacia AWS|

---

### 🔄 **Flujo simplificado**

1. Tú configuras un **Customer Gateway (CGW)** en AWS con la IP **estática y pública** del dispositivo on-premises.
    
2. AWS crea un **Virtual Private Gateway (VGW)** y lo asocia a la VPC.
    
3. Se establece la **VPN IPsec** entre VGW y CGW.
    
4. En la **Route Table de la VPC**, las rutas hacia la red on-premises apuntan al **VGW**.
    

---

## 📘 **Conceptos clave relacionados**

|Componente|Función|
|---|---|
|**Customer Gateway (CGW)**|Representa el dispositivo local (firewall/router) en tu red on-premises|
|**Virtual Private Gateway**|Punto de entrada en AWS para la VPN (lado VPC)|
|**Internet Gateway (IGW)**|Permite tráfico a/desde Internet para instancias con IP pública|
|**Elastic IP (EIP)**|IP pública estática usada por recursos como NAT Gateway o EC2|
|**Network Interface (ENI)**|Adaptador de red virtual asociado a instancias EC2 u otros recursos|
|**NAT Instance/Gateway**|Permite tráfico saliente desde subredes privadas, pero no necesario aquí|

![](https://media.tutorialsdojo.com/2018-10-27_22-45-01-dbcb3de60063eaba73e8d2d12c61d6dc.png)



![[Pasted image 20250728182737.png]]


## 🛡️ **Security Group (SG)**

### 📍 Nivel:

- **A nivel de instancia** (asociado a la ENI – Elastic Network Interface).
    

### 📋 Características:

- **Stateful** (con estado):  
    Si permites el tráfico de entrada, la respuesta de salida es permitida automáticamente (y viceversa).
    
- Solo contiene **reglas de permitir** (no se pueden escribir reglas de denegación).
    
- Se aplica por instancia o ENI.
    

### Ejemplo:

Si permites el puerto 22 (SSH) en entrada, no necesitas agregar una regla para permitir la salida; la respuesta saldrá sin problema.

---

## 🌐 **Network ACL (nACL)**

### 📍 Nivel:

- **A nivel de subred** (subnet-level).
    

### 📋 Características:

- **Stateless** (sin estado):  
    Si permites entrada, debes permitir explícitamente la salida.
    
- Puedes escribir **reglas de permitir y denegar**.
    
- Las reglas tienen un **número de orden (priority rule number)** y se evalúan en orden ascendente (de menor a mayor).
    

### Ejemplo:

Si permites tráfico entrante en el puerto 80 pero no permites explícitamente la salida, la respuesta no se enviará.

---

## 🔄 ¿Cuál se evalúa primero?

### ✅ **El orden de evaluación es:**

1. **nACL** (Network ACL)
    
2. **Security Group**
    

Cuando un paquete llega:

- Primero pasa por la **Network ACL** asociada a la **subred**.
    
- Si el tráfico es permitido por la nACL, luego se evalúa por el **Security Group** asociado a la **instancia EC2**.
    

---

## 🧠 Resumen comparativo

|Característica|Security Group|Network ACL|
|---|---|---|
|Nivel|Instancia (ENI)|Subred|
|Stateful|✅ Sí|❌ No|
|Reglas de denegación|❌ No|✅ Sí|
|Evaluación de reglas|Todas las reglas se aplican|Por orden de número de regla|
|Uso común|Control de acceso a instancias|Protección general por subred|
|Evaluado primero|❌|✅|

---

## 🧪 Ejemplo práctico

Imagina que tienes una instancia EC2 en una subred pública:

- La **nACL** permite tráfico de entrada en el puerto 443.
    
- El **Security Group** **no** permite el puerto 443.
    

Resultado: **El tráfico será bloqueado**, ya que aunque la nACL lo permite, el **Security Group lo niega al no tener una regla de permiso**.

An aerospace engineering company recently adopted a hybrid cloud infrastructure with AWS. One of the Solutions Architect’s tasks is to launch a VPC with both public and private subnets for their EC2 instances as well as their database instances.

Which of the following statements are true regarding Amazon VPC subnets? (Select TWO.)

- EC2 instances in a private subnet can communicate with the Internet only if they have an Elastic IP.
- Each subnet maps to a single Availability Zone.
- The allowed block size in VPC is between a /16 netmask (65,536 IP addresses) and /27 netmask (32 IP addresses).
- Every subnet that you create is automatically associated with the main route table for the VPC.
- Each subnet spans to 2 Availability Zones.

Incorrect

A **VPC** spans all the Availability Zones in the region. After creating a VPC, you can add one or more subnets in each Availability Zone. When you create a subnet, you specify the CIDR block for the subnet, which is a subset of the VPC CIDR block. Each subnet must reside entirely within one Availability Zone and cannot span zones. Availability Zones are distinct locations that are engineered to be isolated from failures in other Availability Zones. By launching instances in separate Availability Zones, you can protect your applications from the failure of a single location.

![](https://media.tutorialsdojo.com/subnets-diagram.png)

Below are the important points you have to remember about subnets:

**– Each subnet maps to a single Availability Zone.**

**– Every subnet that you create is automatically associated with the main route table for the VPC.**

– If a subnet’s traffic is routed to an Internet gateway, the subnet is known as a public subnet.

The option that says: **EC2 instances in a private subnet can communicate with the Internet only if they have an Elastic IP** is incorrect. EC2 instances in a private subnet can communicate with the Internet not just by having an Elastic IP, but also with a public IP address via a NAT Instance or a NAT Gateway. Take note that there is a distinction between private and public IP addresses. To enable communication with the Internet, a public IPv4 address is mapped to the primary private IPv4 address through network address translation (NAT).

The option that says: **The allowed block size in VPC is between a /16 netmask (65,536 IP addresses) and /27 netmask (32 IP addresses)** is incorrect because the allowed block size in VPC is between a /16 netmask (65,536 IP addresses) and /28 netmask (16 IP addresses) and not /27 netmask.

The option that says: **Each subnet spans to 2 Availability Zones** is incorrect because each subnet must reside entirely within one Availability Zone and cannot span zones.




Category: CSAA – Design Cost-Optimized Architectures

A company has established a dedicated network connection from its on-premises data center to AWS Cloud using AWS Direct Connect (DX). The core network services, such as the Domain Name System (DNS) service and Active Directory services, are all hosted on-premises. The company has new AWS accounts that will also require consistent and dedicated access to these network services.

Which of the following can satisfy this requirement with the LEAST amount of operational overhead and in a cost-effective manner?

- Set up another Direct Connect connection for each and every new AWS account that will be added.
- Set up a new Direct Connect gateway and integrate it with the existing Direct Connect connection. Configure a VPC peering connection between AWS accounts and associate it with Direct Connect gateway.
- Create a new Direct Connect gateway and integrate it with the existing Direct Connect connection. Set up a Transit Gateway between AWS accounts and associate it with the Direct Connect gateway.
- Create a new AWS VPN CloudHub. Set up a Virtual Private Network (VPN) connection for additional AWS accounts.

Incorrect

**AWS Transit Gateway** provides a hub and spoke design for connecting VPCs and on-premises networks. You can attach all your hybrid connectivity (VPN and Direct Connect connections) to a single Transit Gateway consolidating and controlling your organization’s entire AWS routing configuration in one place. It also controls how traffic is routed among all the connected spoke networks using route tables. This hub and spoke model simplifies management and reduces operational costs because VPCs only connect to the Transit Gateway to gain access to the connected networks.

![](https://media.tutorialsdojo.com/image11.png)

By attaching a transit gateway to a Direct Connect gateway using a transit virtual interface, you can manage a single connection for multiple VPCs or VPNs that are in the same AWS Region. You can also advertise prefixes from on-premises to AWS and from AWS to on-premises.

The AWS Transit Gateway and AWS Direct Connect solution simplify the management of connections between an Amazon VPC and your networks over a private connection. It can also minimize network costs, improve bandwidth throughput, and provide a more reliable network experience than Internet-based connections.

Hence, the correct answer is: **Create a new Direct Connect gateway and integrate it with the existing Direct Connect connection.** **Set up a Transit Gateway between AWS accounts and associate it with the Direct Connect gateway.**

The option that says: **Set up another Direct Connect connection for each and every new AWS account that will be added** is incorrect because this solution entails a significant amount of additional cost. Setting up a single DX connection requires a substantial budget and takes a lot of time to establish. It also has high management overhead since you will need to manage all of the Direct Connect connections for all AWS accounts.

The option that says: **Create a new AWS VPN CloudHub. Set up a Virtual Private Network (VPN) connection for additional AWS accounts** is incorrect because a VPN connection is not capable of providing consistent and dedicated access to the on-premises network services. Take note that a VPN connection traverses the public Internet and doesn’t use a dedicated connection.

The option that says: **Set up a new Direct Connect gateway and integrate it with the existing Direct Connect connection. Configure a VPC peering connection between AWS accounts and associate it with Direct Connect gateway** is incorrect because VPC peering is not supported in a Direct Connect connection. VPC peering does not support transitive peering relationships.




### 🔷 **1. Gateway Endpoint (para Amazon S3 y DynamoDB)**

- **Qué es**: Un **target lógico** que se configura en una tabla de rutas del VPC.
    
- **Funcionamiento**: El tráfico se enruta de forma interna dentro de la red de AWS, **sin pasar por Internet ni NAT Gateway**.
    
- **Coste**: **Gratis** (no hay cargo por el uso del endpoint en sí).
    
- **IP usada**: **No usa IP privada** ni Elastic Network Interfaces (ENI); solo modifica las rutas.
    
- **Casos de uso típicos**:
    
    - Instancias EC2 que necesitan acceder a S3 sin salir a Internet.
        
    - Ambientes con políticas de seguridad estrictas (sin IGW o NAT).
        
- **Limitación**: Solo disponible para **S3 y DynamoDB**.
    

🟢 **Ejemplo**: EC2 en una subred privada accede a un bucket S3 sin necesidad de un NAT Gateway.

---

### 🔶 **2. Interface Endpoint (powered by AWS PrivateLink)**

- **Qué es**: Una **Elastic Network Interface (ENI)** en una subred dentro de tu VPC que se conecta al servicio mediante **PrivateLink**.
    
- **Funcionamiento**: Usa una dirección IP privada dentro de tu VPC para conectar al servicio (S3 en este caso).
    
- **Coste**: **Tiene costo adicional** por hora por cada ENI + por GB de datos transferidos.
    
- **IP usada**: Usa IP privada y permite conectividad cruzada desde on-premises, peering, etc.
    
- **Casos de uso típicos**:
    
    - Cuando necesitas **conexión privada desde on-premises**, peering VPC o desde otra región.
        
    - Escenarios donde necesitas integración con AWS **Service Control Policies, IAM más avanzadas o Logging en ENI**.
        

🟠 **Ejemplo**: Acceso privado a S3 desde una red on-premises conectada vía Direct Connect o VPN.

---

### ✅ ¿Cuál deberías usar?

- Usa **Gateway Endpoint** para **casos simples y dentro de la misma región/VPC**, como instancias EC2 que acceden a S3.
    
- Usa **Interface Endpoint** si necesitas:
    
    - **Acceso desde fuera del VPC** (otra VPC, otra región, on-prem).
        
    - **Control granular de tráfico**, logs, o políticas más avanzadas.
        
    - Acceder a **servicios que no son S3 ni DynamoDB** (como Secrets Manager, SQS, etc.)
        

---

### 🧠 En resumen:

|Característica|Gateway Endpoint|Interface Endpoint|
|---|---|---|
|Servicios compatibles|Solo S3 y DynamoDB|Casi todos los servicios de AWS|
|IPs privadas|No|Sí (usa ENI)|
|Costo del endpoint|Gratis|Con coste adicional|
|Ruta|Mediante route table|Mediante ENI en la subred|
|Conectividad desde on-prem|No directamente|Sí (vía Direct Connect / VPN)|
|Seguridad avanzada|Limitada (solo política de endpoint)|Sí (con PrivateLink y Security Groups)|





### 🛰️ **¿Qué es AWS Global Accelerator?**

- **Es un acelerador de red a nivel global** que mejora el rendimiento y disponibilidad de las aplicaciones globales al enrutar el tráfico de los usuarios a través de la red global de AWS.
    
- Usa direcciones IP estáticas **anycast** para enrutar usuarios al endpoint más cercano y saludable (por ejemplo, balanceadores de carga o instancias EC2 en diferentes regiones).
    
- Se basa en **la red backbone de AWS** para evitar congestión en Internet pública.
    

---

### 🆚 Comparación conceptual

|Característica|**Global Accelerator (GA)**|**VPN / DX / TGW / Client VPN / DXGW**|
|---|---|---|
|🎯 **Propósito principal**|Mejorar **rendimiento, latencia y disponibilidad** del tráfico entrante global|Conectividad segura y privada entre **infraestructura on-premises y AWS**|
|🌍 **Optimización de tráfico**|Sí, enruta por la red de AWS global (backbone)|No, el tráfico pasa por Internet (VPN) o enlaces dedicados (DX)|
|💡 **Casos de uso**|Aplicaciones globales (web apps, APIs, juegos) que necesitan baja latencia y failover|Migraciones, integración híbrida, backups, acceso remoto|
|📡 **Direcciones IP fijas**|Sí, proporciona direcciones IP anycast fijas para toda la aplicación|No, normalmente se usan IPs variables (VPN) o por interfaz (DX)|
|🔁 **Failover regional**|Automático entre regiones y endpoints|No directamente (solo algunos con respaldo manual o con TGW + routing)|
|⚙️ **Tipo de tráfico**|Tráfico de cliente **entrante (frontend)** hacia aplicaciones hospedadas en AWS|Tráfico **saliente y entrante** entre on-prem y AWS o entre redes privadas|
|🔐 **Seguridad**|No cifra por sí mismo; depende de los endpoints (por ejemplo, usar TLS con tu app)|VPN cifra (IPSec, SSL), DX no (pero es privado), TGW centraliza control|
|🛠️ **Configuración**|Fácil de usar; se configura sobre ALBs, NLBs, EC2, etc.|Requiere más configuración, redes, gateways y enrutamiento|

---

### 🔍 ¿Cuándo usar cada uno?

|Necesitas...|Usa...|
|---|---|
|Baja latencia global para tu aplicación web/API|🌐 **Global Accelerator**|
|Conectar tu red local o sede a AWS|🛠️ **VPN o Direct Connect**|
|Red híbrida entre múltiples oficinas/VPCs|🌐 **Transit Gateway**|
|Conexión segura por usuario remoto|🧑‍💻 **Client VPN**|
|Alta disponibilidad entre DX y VPN|🔁 **DX + VPN de respaldo**|
|Tráfico entre múltiples regiones con DX|🌍 **Direct Connect Gateway**|
|VPN múltiple para varias oficinas|🛰️ **VPN CloudHub**|

---

### 💬 Conclusión

**Global Accelerator no es una solución de conectividad híbrida**, sino una solución de **rendimiento y disponibilidad para aplicaciones globales**. No reemplaza VPN, DX o TGW, pero **los complementa** si tienes una arquitectura distribuida que necesita alta disponibilidad y rápida respuesta desde cualquier lugar del mundo.

¿Quieres que te ayude a decidir entre estas opciones para un caso específico (por ejemplo, acceso remoto, app global, red híbrida)?