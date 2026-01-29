
|Servicio|Tipo de servicio|Casos de uso principales|Procesamiento|Administración|Escalabilidad|Lenguajes / Tools|Notas clave|
|---|---|---|---|---|---|---|---|
|**AWS Glue**|ETL serverless|Transformación y carga de datos (ETL), catálogos de datos|Batch y streaming|Serverless|Automática|Python (PySpark), SQL, Glue Studio|Glue Data Catalog y Glue Jobs|
|**Amazon EMR**|Clúster Hadoop/Spark administrado|Procesamiento Big Data con Spark, Hive, Presto, HBase, etc.|Batch o interactivo|Semi-administrado|Manual o auto-scaling|Spark, Hive, Hadoop, Scala, Python|Más flexible, pero complejo|
|**Amazon Kinesis**|Ingesta y análisis en tiempo real|Streaming, logs, IoT, clickstreams, video|Streaming (real-time)|Serverless o admin|Alta (shards o autoscale)|KCL, KPL, SQL (Data Analytics)|Kinesis Data Streams, Firehose, Video, Analytics|
|**Amazon Athena**|SQL interactivo sobre S3|Consultas ad hoc, análisis sobre datos en S3|Query on demand|Serverless|N/A (por consulta)|ANSI SQL|Ideal para Data Lake queries|
|**AWS Redshift**|Data warehouse columnar|Análisis de grandes volúmenes estructurados|Batch / consultivo|Administrado|RA3 y escalado elástico|SQL, Redshift Spectrum|Alta performance en BI/OLAP|
|**AWS Data Pipeline**|Orquestación ETL|Movimiento de datos entre servicios (S3, RDS, Redshift, etc.)|Batch|Semi-administrado|Limitado|JSON para definir pipelines|En desuso frente a Glue / Step Functions|
|**Amazon OpenSearch (ex Elasticsearch)**|Búsqueda y análisis de logs|Observabilidad, búsqueda y dashboards tipo Kibana|Near real-time|Administrado o serverless|Escalable|OpenSearch DSL, Kibana|Ideal para logs y métricas|
|**AWS Lake Formation**|Gestión de Data Lake|Seguridad, gobernanza y catálogo de datos centralizados|N/A (es gestión)|Serverless|N/A|Integrado con Glue/Athena|Seguridad centralizada para datos en S3|



| Necesidad                                         | Servicios recomendados                        |
| ------------------------------------------------- | --------------------------------------------- |
| ETL serverless, automático                        | **AWS Glue**                                  |
| Big Data con Spark/Hadoop personalizado           | **Amazon EMR**                                |
| Ingesta y procesamiento de datos en tiempo real   | **Amazon Kinesis (Data Streams / Analytics)** |
| Consultas SQL directas a datos en S3              | **Amazon Athena**                             |
| Data warehouse para BI (e.g. Tableau, QuickSight) | **Amazon Redshift**                           |
| Análisis de logs y texto                          | **Amazon OpenSearch Service**                 |
| Gobernanza de datos (autorizaciones, permisos)    | **AWS Lake Formation**                        |

## 🔍 Comparativa rápida

| Característica     | **Kinesis Data Streams**                     | **Kinesis Data Firehose**                                                                                                                                                                  |
| ------------------ | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tipo               | Plataforma de streaming **en tiempo real**   | Servicio de entrega de datos totalmente gestionado                                                                                                                                         |
| Retención de datos | Hasta 7 días                                 | Buffer temporal (segundos a minutos)                                                                                                                                                       |
| Procesamiento      | Requiere desarrollo propio (SDK, Lambda)     | Gestionado, opcional transformación con Lambda                                                                                                                                             |
| Destinos           | Personalizado por el usuario                 | S3, Redshift, OpenSearch, Splunk                                                                                                                                                           |
| Casos de uso       | Análisis en tiempo real, ML, fraud detection | Ingesta y almacenamiento de logs, pipelines de datos                                                                                                                                       |
| Administración     | Manual (shards, consumidores)                | Automático                                                                                                                                                                                 |
| Latencia           | **Milisegundos**                             | **Segundos (buffering)**                                                                                                                                                                   |
|                    |                                              | Amazon S3, Amazon Redshift, Amazon OpenSearch Service, and Splunk, enabling near real-time analytics with existing business intelligence tools and dashboards you are already using today. |

---

## 🧠 ¿Cuándo usar uno u otro?

- ✅ **Usa Kinesis Data Streams** si necesitas:
    
    - Procesamiento en tiempo real con baja latencia.
        
    - Control sobre cómo se consumen y procesan los datos.
        
    - Manejo de datos complejos o lógica personalizada.
        
- ✅ **Usa Kinesis Firehose** si necesitas:
    
    - Entregar datos a S3, Redshift, etc. **sin preocuparte por infraestructura**.
        
    - Una solución simple para almacenar logs y analizarlos luego.
        
    - Transformar datos en el camino sin lógica compleja.