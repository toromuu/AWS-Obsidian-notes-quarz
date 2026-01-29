## ✅ Tipos de Placement Groups en EC2

### 1. **Cluster Placement Group**

- 🔹 **Definición**: Agrupa instancias dentro de una misma **Availability Zone**, en una red con **alta densidad de ancho de banda**.
    
- 🔹 **Ventajas**:
    
    - **Baja latencia**
        
    - **Alto throughput** (hasta 10 Gbps por flujo TCP/IP)
        
    - Ideal para **HPC**, Big Data, y cargas que requieren comunicación intensiva entre nodos.
        
- 🔹 **Recomendaciones**:
    
    - Usa una sola solicitud de lanzamiento.
        
    - Mismo tipo de instancia para evitar errores de capacidad.
        
- ✅ **Ideal para**: aplicaciones que necesitan **baja latencia y alto rendimiento de red entre nodos**, como el caso del enunciado.
    

---

### 2. **Partition Placement Group**

- 🔹 **Definición**: Divide las instancias en **particiones lógicas**, cada una en racks físicos distintos.
    
- 🔹 **Ventajas**:
    
    - Aislamiento frente a fallos de hardware.
        
    - Se puede usar en una o varias Availability Zones.
        
- 🔹 **Visibilidad**: puedes saber qué instancias están en qué partición.
    
- ✅ **Ideal para**: bases de datos distribuidas como **HDFS, HBase, Cassandra**, donde la disponibilidad es crítica y se requiere replicación por rack.
    

---

### 3. **Spread Placement Group**

- 🔹 **Definición**: Distribuye instancias en **racks distintos**, uno por rack.
    
- 🔹 **Ventajas**:
    
    - Minimiza el riesgo de fallo simultáneo.
        
    - Apto para instancias críticas individuales.
        
- 🔹 **Limitaciones**:
    
    - **Máx. 7 instancias por Availability Zone**.
        
    - Riesgo de errores por falta de hardware único disponible.
        
- ✅ **Ideal para**: cargas con **pocas instancias críticas** que no deben compartir hardware.