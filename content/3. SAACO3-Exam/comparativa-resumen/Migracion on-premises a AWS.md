
| Servicio                       | Propósito principal                                                  | Tipo de datos               | Dirección del flujo       | Casos de uso clave                                                                | Conectividad requerida            |
| ------------------------------ | -------------------------------------------------------------------- | --------------------------- | ------------------------- | --------------------------------------------------------------------------------- | --------------------------------- |
| **AWS DataSync**               | Transferencia rápida de archivos on-premises ↔ S3, EFS, FSx          | Archivos                    | Bidireccional             | Migración de NAS, backup rápido, sincronización periódica                         | Red (VPN/Direct Connect/Internet) |
| **AWS Storage Gateway**        | Integración local con almacenamiento en la nube (S3, EBS, Glacier)   | Archivos, volúmenes, cintas | Bidireccional             | Backup y cache local, reemplazo de cintas físicas                                 | Red                               |
| **AWS Snow Family**            | Transferencia física de datos mediante dispositivos portátiles       | Archivos, objetos           | On-prem → AWS             | Migración masiva (TBs–PBs), entornos desconectados                                | Offline (envío físico)            |
| **AWS DMS**                    | Migración de bases de datos relacionales/noSQL a la nube             | Bases de datos              | On-prem → AWS / AWS ↔ AWS | Migración en línea con replicación continua                                       | Red                               |
| **AWS Outposts**               | Extiende servicios de AWS a on-premises (infraestructura gestionada) | Cualquiera                  | Híbrido completo          | Latencia ultrabaja, cumplimiento local, procesamiento local con integración cloud | Conexión directa a AWS            |
| **AWS Transfer Family**        | Servidor administrado para SFTP, FTP, FTPS directo a S3              | Archivos                    | On-prem → AWS             | Reemplazar servidores FTP/SFTP, intercambio seguro de archivos                    | Internet o VPN                    |
| **Amazon Kinesis (con Agent)** | Streaming de datos en tiempo real desde sistemas locales             | Logs, métricas, eventos     | On-prem → AWS             | Ingesta de logs, métricas, eventos para análisis en tiempo real                   | Red                               |


| Necesidad                                                      | Servicio ideal                       |
| -------------------------------------------------------------- | ------------------------------------ |
| Transferencia rápida de archivos con comparación incremental   | **AWS DataSync**                     |
| Acceso local a almacenamiento en la nube con cache o backup    | **Storage Gateway**                  |
| Transferir cientos de TB o PB de datos sin depender de red     | **Snowcone / Snowball / Snowmobile** |
| Migrar bases de datos con mínima interrupción                  | **AWS DMS**                          |
| Ejecutar AWS services on-prem con baja latencia                | **AWS Outposts**                     |
| Aceptar archivos desde clientes vía SFTP/FTP directamente a S3 | **Transfer Family**                  |
| Ingestar datos en streaming desde sistemas on-premises         | **Kinesis + Agent**                  |

### ✅ **AWS DataSync**

- **¿Qué hace?**  
    Transfiere **archivos** entre almacenamiento on-premises y servicios de almacenamiento en la nube (S3, EFS, FSx), o entre servicios dentro de AWS.
    
- **Tipos de datos:**  
    Archivos (imágenes, documentos, backups, logs, etc.)
    
- **Casos de uso:**
    
    - Migración de datos de archivos a S3.
        
    - Sincronización de directorios entre servidores on-prem y AWS.
        
    - Backups de archivos grandes o estructuras de carpetas.
        
- **Protocolos soportados:**  
    NFS, SMB, Amazon S3, Amazon EFS, Amazon FSx.
    
- **Frecuencia:**  
    Puede ser **una vez**, programado o continuo.
    

---

### ✅ **AWS Database Migration Service (DMS)**

- **¿Qué hace?**  
    Migra **bases de datos** de un origen a un destino, permitiendo mover los datos de forma segura y en tiempo real o por lotes.
    
- **Tipos de datos:**  
    Datos estructurados (tablas, registros) en bases de datos relacionales o NoSQL.
    
- **Casos de uso:**
    
    - Migración de bases de datos entre entornos (on-prem → AWS, AWS → AWS).
        
    - Replicación continua para alta disponibilidad o migración sin downtime.
        
    - Cambio de motor de base de datos (por ejemplo, Oracle → Aurora).
        
- **Sistemas soportados:**  
    MySQL, PostgreSQL, Oracle, SQL Server, MongoDB, Amazon Aurora, etc.
    
- **Frecuencia:**  
    Puede ser **una vez (full load)** o con **replicación continua (CDC – Change Data Capture).**
    

---

### 📌 Resumen Rápido

|Característica|**AWS DataSync**|**AWS DMS**|
|---|---|---|
|Tipo de datos|Archivos|Bases de datos|
|Fuente/destino|NFS, SMB, S3, EFS, FSx|RDS, bases de datos on-premises o EC2|
|Replicación continua|Opcional (programada)|Sí (CDC)|
|Cambia el motor|❌ No|✅ Sí (Oracle → Aurora, etc.)|
|Ideal para|Migración de archivos|Migración de datos estructurados|