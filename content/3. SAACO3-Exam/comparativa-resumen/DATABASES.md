
|Tipo|Servicio AWS|Descripción breve|
|---|---|---|
|**SQL**|**Amazon RDS**|Servicio gestionado para MySQL, PostgreSQL, SQL Server, Oracle, MariaDB|
||**Amazon Aurora**|DB relacional compatible con MySQL/PostgreSQL, altamente disponible|
||**Amazon Redshift**|Data warehouse relacional para análisis masivos en SQL|
|**NoSQL**|**Amazon DynamoDB**|NoSQL clave-valor y documento, ultrarrápido, escalable, sin servidor|
||**Amazon DocumentDB**|Compatible con MongoDB, orientado a documentos|
||**Amazon Keyspaces**|Compatible con Apache Cassandra (base de datos wide-column)|
||**Amazon Neptune**|Base de datos para grafos (con Gremlin y SPARQL)|
||**Amazon Timestream**|Optimizado para datos de series temporales (IoT, métricas)|

|Necesidad|Tipo|Servicio recomendado|
|---|---|---|
|Relaciones complejas entre entidades|SQL|Aurora, RDS|
|Alta velocidad y bajo mantenimiento para clave-valor|NoSQL|DynamoDB|
|Lecturas analíticas a gran escala con SQL|SQL|Redshift|
|Documentos JSON semi estructurados|NoSQL|DocumentDB|
|Escalabilidad masiva horizontal|NoSQL|DynamoDB, Keyspaces|
|Grafo social, redes, relaciones N a N|NoSQL|Neptune|
|Tiempos de serie (IoT, sensores, logs)|NoSQL|Timestream|