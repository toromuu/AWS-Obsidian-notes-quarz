| Característica             | **EBS (Elastic Block Store)**                          | **EFS (Elastic File System)**               | **FSx (File System for Windows/Linux)**                  | **Instance Store**                                     |
| -------------------------- | ------------------------------------------------------ | ------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------ |
| **Tipo de almacenamiento** | Bloques persistentes                                   | Archivos distribuidos                       | Archivos gestionados (Windows o Lustre)                  | Bloques efímeros (almacenamiento local)                |
| **Persistencia**           | ✅ Persistente                                          | ✅ Persistente                               | ✅ Persistente                                            | ❌ No persistente (se borra al detener/terminar EC2)    |
| **Acceso simultáneo**      | 1 instancia EC2 a la vez                               | Múltiples instancias simultáneamente        | Múltiples instancias (SMB/NFS dependiendo del tipo)      | Solo desde la instancia EC2 asociada                   |
| **Protocolos**             | Bloque (como un disco duro virtual)                    | NFSv4                                       | SMB (FSx for Windows) / NFS (FSx for Lustre/Linux)       | Bloque (no se accede vía red)                          |
| **Casos de uso comunes**   | Bases de datos, sistemas de archivos, apps monolíticas | Web hosting, apps compartidas, backups, EDA | Windows apps, HPC, procesamiento científico o multimedia | Caché temporal, scratch data, rendimiento ultra-rápido |
| **Performance**            | Alta (con gp3, io2, etc.)                              | Escalable según demanda                     | Alto rendimiento (especialmente con FSx for Lustre)      | Muy alto (baja latencia)                               |
| **Durabilidad**            | Alta (replicado dentro de AZ)                          | Alta (multi-AZ opcional)                    | Alta (según configuración)                               | Baja (sin replicación, ni respaldo)                    |
| **Escalabilidad**          | Manual (creas/expandes volúmenes)                      | Automática (crece con los datos)            | Manual por configuración                                 | No escalable                                           |
| **Pago por uso**           | Por GB aprovisionado + IOPS                            | Por GB usado + throughput opcional          | Por GB usado (según tipo)                                | Incluido en el costo de la instancia EC2               |
| **Zona de disponibilidad** | Solo en una AZ                                         | Multi-AZ (opcional)                         | Según tipo, puede ser multi-AZ                           | Solo disponible en una AZ específica                   |



| Necesidad                                             | Servicio recomendado         |
| ----------------------------------------------------- | ---------------------------- |
| Disco persistente para EC2 (como un SSD/HDD)          | **EBS**                      |
| Compartir archivos entre muchas instancias            | **EFS**                      |
| Reemplazar Windows File Server o alto rendimiento HPC | **FSx for Windows / Lustre** |
| Almacenamiento temporal de alto rendimiento           | **Instance Store**           |