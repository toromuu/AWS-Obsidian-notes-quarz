
|Servicio|Propósito principal|Tipo de seguridad|Ámbito|Casos de uso clave|Integración multi-cuenta|
|---|---|---|---|---|---|
|**AWS Shield**|Protección contra ataques DDoS|Red / Infraestructura|Global|Proteger ALB, CloudFront, Route 53, Global Accelerator contra DDoS|✅ (Shield Advanced con Firewall Manager)|
|**AWS WAF**|Filtrado de tráfico HTTP/S|Aplicación / Capa 7|Regional|Bloquear bots, inyecciones SQL, IP maliciosas en ALB, API Gateway, CloudFront|✅ (con Firewall Manager)|
|**AWS Firewall Manager**|Gestión centralizada de reglas de WAF, Shield, SGs, rutas|Orquestación de políticas|Organizacional|Aplicar políticas de seguridad consistentes en múltiples cuentas/regiones|✅ Nativamente|
|**Amazon Macie**|Descubrimiento y protección de datos sensibles (P. ej., PII)|Protección de datos|Regional|Escanear S3 para datos sensibles como tarjetas, direcciones, claves|✅ (con Organizations)|
|**Amazon Inspector**|Análisis automatizado de vulnerabilidades en instancias y contenedores|Seguridad en workloads|Regional|Detectar paquetes inseguros, CVEs en EC2 y contenedores ECR|✅ (con Organizations)|
|**Amazon GuardDuty**|Detección de amenazas mediante análisis de logs (SIEM-lite)|Inteligencia de amenazas|Regional|Identificar comportamientos anómalos, malware, conexiones sospechosas|✅ (con Organizations)|


|Necesidad|Servicio recomendado|
|---|---|
|Proteger contra ataques DDoS|**Shield** (Standard o Advanced)|
|Bloquear tráfico HTTP malicioso o sospechoso|**WAF**|
|Aplicar políticas de seguridad en muchas cuentas|**Firewall Manager**|
|Identificar datos sensibles en buckets S3|**Macie**|
|Analizar vulnerabilidades en EC2 o imágenes de contenedor|**Inspector**|
|Detectar actividad maliciosa o comportamiento anómalo|**GuardDuty**|