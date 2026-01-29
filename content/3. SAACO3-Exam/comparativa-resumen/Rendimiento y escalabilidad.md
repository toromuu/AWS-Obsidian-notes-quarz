| Servicio                                      | Propósito principal                                                                | Nivel (Capa)            | Optimiza                      | Casos de uso clave                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------- | ----------------------------- | ----------------------------------------------------------------------------------- |
| **AWS Global Accelerator**                    | Mejora la disponibilidad y latencia a nivel global usando la red de AWS            | Red (TCP/UDP)           | Latencia, failover global     | Juegos en tiempo real, apps globales, alta disponibilidad multi-región              |
| **Amazon CloudFront**                         | CDN para distribución global de contenido web estático y dinámico                  | Capa de aplicación      | Tiempo de carga, caché        | Web apps, streaming de video, sitios estáticos, protección DDoS (con WAF)           |
| **Amazon ElastiCache**                        | Caché en memoria para acelerar bases de datos y aplicaciones                       | Base de datos / backend | Latencia de lectura/escritura | Apps con alta lectura (Redis/Memcached), sesiones, ranking, almacenamiento temporal |
| **Amazon Route 53**                           | DNS global con balanceo geográfico y resolución rápida                             | DNS / Red               | Tiempo de resolución          | Balanceo geográfico, health checks, enrutamiento inteligente                        |
| **Amazon API Gateway**                        | Endpoint para APIs con caching, throttling, aceleración                            | Backend/API             | Respuesta de APIs             | Microservicios, apps móviles/web, caché de respuestas                               |
| **Amazon CloudFront Functions / Lambda@Edge** | Ejecutar código cerca del usuario, manipular peticiones/respuestas                 | Capa de red / CDN       | Personalización en edge       | A/B testing, redirecciones geográficas, seguridad, headers dinámicos                |
| **AWS App Runner**                            | Despliegue automático con CDN y HTTPS para apps web y APIs                         | Backend/App             | Escalado automático           | Backend web sin preocuparse por infraestructura                                     |
| **AWS Aurora Global DB**                      | Base de datos relacional multi-región con replicación de baja latencia             | Base de datos           | Replicación y lectura global  | Apps globales que necesitan acceso rápido a una base de datos                       |
| **Amazon S3 Transfer Acceleration**           | Acelerar la transferencia de archivos hacia y desde S3 usando la red global de AWS | Capa de almacenamiento  | Latencia en transferencias    | Uploads/downloads rápidos a S3 desde ubicaciones globales, usuarios remotos         |


| Necesidad                                                             | Servicio recomendado                   |
| --------------------------------------------------------------------- | -------------------------------------- |
| Acelerar tráfico de red global con failover automático                | **AWS Global Accelerator**             |
| Acelerar contenido web estático y dinámico                            | **Amazon CloudFront**                  |
| Acelerar respuesta de bases de datos                                  | **ElastiCache (Redis)**                |
| Redirigir tráfico por geolocalización, failover, health checks        | **Amazon Route 53**                    |
| Acelerar y controlar acceso a APIs                                    | **API Gateway + caching**              |
| Ejecutar lógica personalizada en el edge (cookies, headers, rewrites) | **CloudFront Functions / Lambda@Edge** |
| App con despliegue automático, escalado y CDN integrado               | **AWS App Runner**                     |
| Replicar base de datos entre regiones con baja latencia               | **Aurora Global Database**             |
| Transferencia rápida de archivos hacia y desde S3 globalmente         | **Amazon S3 Transfer Acceleration**    |



| Servicio                            | Propósito principal                                                               | Enfoque principal                                        | Uso típico                                      | Mejora para...                        |
| ----------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------------------------- | ------------------------------------- |
| **AWS Global Accelerator**          | Mejora la latencia y disponibilidad global usando la red AWS                      | Performance global (latencia, failover)                  | Apps globales con usuarios distribuidos         | Usuarios finales, baja latencia       |
| **Amazon CloudFront**               | CDN para acelerar distribución de contenido web estático/dinámico                 | Performance global (carga y entrega)                     | Web, streaming, apps móviles                    | Usuarios finales, tiempos de carga    |
| **Amazon S3 Transfer Acceleration** | Acelerar transferencias de archivos hacia/desde S3 usando red AWS                 | Performance global (transferencia rápida)                | Upload/download de archivos globales            | Usuarios finales remotos              |
| **Amazon Route 53**                 | DNS con balanceo geográfico, health checks y enrutamiento inteligente             | Performance y resiliencia DNS                            | Balanceo tráfico, failover regional             | Usuarios finales, resolución DNS      |
| **Amazon ElastiCache**              | Caché en memoria para acelerar bases de datos y apps                              | Performance de backend (latencia DB)                     | Apps con alta lectura, caching                  | Aplicaciones, backend                 |
| **AWS Service Connect**             | Conectividad segura, privada y simplificada entre servicios y on-premises         | Conectividad privada y segura                            | Integración de apps on-premises y cloud         | Conectividad privada, seguridad       |
| **AWS Direct Connect**              | Conexión dedicada de red entre on-premises y AWS                                  | Conectividad dedicada, baja latencia                     | Transferencia datos grande volumen, VPN privado | Conectividad on-premises a AWS        |
| **AWS VPN**                         | Conexión segura IPsec entre on-premises y AWS                                     | Conectividad segura, cifrada                             | Acceso seguro remoto o integración con AWS      | Conectividad on-premises a AWS        |
| **Amazon API Gateway**              | Exposición de APIs con caching, throttling y seguridad                            | Performance API y seguridad                              | Microservicios, apps móviles/web                | APIs rápidas y seguras                |
| **AWS App Mesh / Service Connect**  | Malla de servicios para comunicación segura y observabilidad entre microservicios | Conectividad segura entre servicios, on-premises y cloud | Microservicios, integración híbrida             | Comunicación microservicios + on-prem |


| Categoría                                                        | Servicios principales                                                           | Qué mejoran                                                           | Ejemplo típico                                            |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------- |
| **Mejorar performance usuario final (latencia, carga, rapidez)** | Global Accelerator, CloudFront, S3 Transfer Acceleration, Route 53, ElastiCache | Latencia en acceso, velocidad de carga, transferencia rápida          | Juegos online, streaming, apps web globales               |
| **Mejorar conectividad segura y privada on-premises ↔ AWS**      | Service Connect, Direct Connect, VPN, App Mesh                                  | Conexión estable, privada, segura entre infraestructura local y cloud | Conectar DC local con apps cloud, microservicios híbridos |


- **Para mejorar la experiencia y velocidad de usuarios globales** → usa **Global Accelerator, CloudFront, S3 Transfer Acceleration, Route 53** (servicios de red y distribución que optimizan la ruta y el acceso).
    
- **Para conectar tu infraestructura on-premises con AWS de forma privada y segura** → usa **Service Connect, Direct Connect, VPN**, que están enfocados en **red privada, seguridad y estabilidad**.