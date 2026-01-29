| Servicio                            | Propósito principal                                              | Tipo de vista o control                    | Casos de uso comunes                                            |
| ----------------------------------- | ---------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------- |
| **AWS Cost Explorer**               | Visualizar, analizar y filtrar el uso y los costos               | **Gráficos interactivos**                  | Identificar tendencias de gasto, costos por servicio o etiqueta |
| **AWS Budgets**                     | Establecer alertas personalizadas de uso y costos                | **Alertas y umbrales configurables**       | Avisar si se excede un presupuesto mensual o diario             |
| **AWS Billing Dashboard**           | Vista general del estado de facturación                          | **Resumen gráfico + detalles por factura** | Consultar facturas, métodos de pago, cargos actuales            |
| **AWS Cost and Usage Report (CUR)** | Reporte detallado a nivel de recurso/sesión                      | **Archivo CSV/Parquet en S3**              | Análisis avanzado en Athena, Redshift o herramientas externas   |
| **Savings Plans**                   | Descuentos en uso de EC2, Lambda y Fargate por compromiso        | **Panel de recomendaciones + compras**     | Ahorro flexible frente a Reservas tradicionales                 |
| **Reserved Instances (RIs)**        | Descuentos por compromiso en instancias EC2 específicas          | **Reporte de cobertura y uso de RIs**      | Ahorro para workloads constantes y previsibles                  |
| **AWS Compute Optimizer**           | Recomendaciones para reducir costos de cómputo                   | **Recomendaciones automáticas**            | Derechosizing de EC2, Lambda, EBS y Autoscaling                 |
| **AWS Cost Anomaly Detection**      | Detectar patrones de gasto inusuales                             | **Alertas automáticas vía ML**             | Detectar aumentos inesperados de uso en servicios específicos   |
| **AWS Application Cost Profiler**   | Analiza costo por cuenta/servicio para aplicaciones distribuidas | **Coste por microservicio/código/usuario** | Multi-tenant SaaS apps, cost allocation por equipo o cliente    |
| **AWS Pricing Calculator**          | Estimar costos antes de lanzar servicios                         | **Herramienta web interactiva**            | Planificación y comparación de costos antes de desplegar        |
| **Billing Conductor**               | Gestión de facturación personalizada para múltiples cuentas      | **Facturación agrupada y simulada**        | MSPs, resellers o cuentas con separación de entornos internos   |



| Necesidad clave                                 | Servicio recomendado               |
| ----------------------------------------------- | ---------------------------------- |
| Ver gráficos de consumo por servicio o etiqueta | Cost Explorer                      |
| Establecer alertas de presupuesto               | AWS Budgets                        |
| Crear reportes de facturación detallados        | Cost and Usage Report (CUR)        |
| Detectar anomalías en gasto                     | Cost Anomaly Detection             |
| Ahorro con compromisos                          | Savings Plans / Reserved Instances |
| Optimizar recursos infrautilizados              | Compute Optimizer                  |
| Control de costes en apps SaaS o multi-equipo   | Application Cost Profiler          |