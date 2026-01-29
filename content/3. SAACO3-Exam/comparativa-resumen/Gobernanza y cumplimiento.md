





|Servicio|Propósito principal|Alcance|Tipo de servicio|Casos de uso clave|Integración con múltiples cuentas|
|---|---|---|---|---|---|
|**AWS Control Tower**|Automatiza la creación y gobernanza de cuentas AWS seguras|Multi-cuenta|Orquestación + Setup|Landing zones, cuentas con buenas prácticas, guardrails|✅ Sí|
|**AWS Config**|Registro y evaluación de configuración de recursos en AWS|Regional/global|Monitoreo de estado|Auditoría de recursos, compliance, reglas de seguridad|✅ Sí (aggregators)|
|**AWS Security Lake**|Centraliza logs de seguridad en formato estandarizado (Open Cybersecurity Schema Framework)|Organización completa|Data lake de seguridad|SIEM, detección de amenazas, análisis de seguridad|✅ Sí|
|**AWS CloudTrail**|Registro de todas las acciones en cuentas (API calls, consola, CLI)|Por cuenta o multi-cuenta|Auditoría de eventos|Forense, investigación de incidentes, monitoreo de acceso|✅ Sí (organización)|
|**AWS Organizations**|Agrupación y control de múltiples cuentas AWS|Organización entera|Gestión de cuentas|Estructuración por unidades, políticas SCP, consolidación|✅ Es el núcleo|
|**AWS Audit Manager**|Automatiza auditorías y cumplimiento normativo|Cuenta / Organización|Evaluación de cumplimiento|PCI-DSS, ISO 27001, SOC 2, generación automática de evidencias|✅ Sí|


|Necesidad|Servicio ideal|
|---|---|
|Crear múltiples cuentas con gobernanza preconfigurada|**Control Tower**|
|Monitorear la configuración de recursos y cumplimiento continuo|**AWS Config**|
|Centralizar y analizar logs de seguridad en formato estándar|**Security Lake**|
|Auditar acciones de usuarios y servicios (API Calls)|**CloudTrail**|
|Administrar jerarquías de cuentas y aplicar políticas restrictivas|**Organizations**|
|Automatizar auditorías con estándares de cumplimiento|**Audit Manager**|