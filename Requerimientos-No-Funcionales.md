## 2. Requerimientos No Funcionales (RNF)

---

### 2.1 Plataforma y Arquitectura

#### RNF1  
| Identificador | RNF-001 |  
|----------------|----------|  
| **Nombre** | Plataforma de desarrollo |  
| **Descripción** | El sistema debe desarrollarse en Java utilizando Spring Boot para el backend. |  
| **Medición** | Cumplimiento total si el proyecto compila y ejecuta bajo Spring Boot 3.x. |  

---

#### RNF2  
| Identificador | RNF-002 |  
|----------------|----------|  
| **Nombre** | Base de datos |  
| **Descripción** | El sistema debe usar MongoDB como base de datos para almacenar información de usuarios, gastos e ingresos. |  
| **Medición** | Conexión estable y consultas exitosas en la base de datos. |  

---

#### RNF3  
| Identificador | RNF-003 |  
|----------------|----------|  
| **Nombre** | Patrón de arquitectura |  
| **Descripción** | El sistema debe seguir el patrón MVC para mantener la separación entre la lógica, los datos y la presentación. |  
| **Medición** | Revisión estructural del código y carpetas. |  

---

#### RNF4  
| Identificador | RNF-004 |  
|----------------|----------|  
| **Nombre** | Servicios REST |  
| **Descripción** | El backend debe exponer sus funcionalidades mediante servicios REST para realizar operaciones CRUD. |  
| **Medición** | Respuesta HTTP 200 OK en endpoints de prueba. |  

---

### 2.2 Seguridad

#### RNF5  
| Identificador | RNF-005 |  
|----------------|----------|  
| **Nombre** | Validación de credenciales |  
| **Descripción** | El sistema debe validar las credenciales del usuario antes de permitir el acceso a su información personal. |  
| **Medición** | Validación correcta del usuario en ≤ 2 segundos. |  

---

#### RNF6  
| Identificador | RNF-006 |  
|----------------|----------|  
| **Nombre** | Validación de formularios |  
| **Descripción** | Los formularios deben validar que no existan campos vacíos o datos inválidos antes de enviarse. |  
| **Medición** | Tasa de errores de validación ≤ 5%. |  

---

### 2.3 Rendimiento

#### RNF7  
| Identificador | RNF-007 |  
|----------------|----------|  
| **Nombre** | Tiempo de respuesta del sistema |  
| **Descripción** | El sistema debe responder en menos de 2 segundos por solicitud en condiciones normales (hasta 30 usuarios concurrentes). |  
| **Medición** | Pruebas de carga simples con Postman. |  

---

#### RNF8  
| Identificador | RNF-008 |  
|----------------|----------|  
| **Nombre** | Rendimiento de base de datos |  
| **Descripción** | Las operaciones de lectura y escritura en la base de datos deben completarse en ≤ 1.5 segundos. |  
| **Medición** | Promedio medido en registros del servidor. |  

---

### 2.4 Usabilidad y Documentación

#### RNF9  
| Identificador | RNF-009 |  
|----------------|----------|  
| **Nombre** | Interfaz intuitiva |  
| **Descripción** | La interfaz del sistema debe ser sencilla e intuitiva, permitiendo que un usuario nuevo aprenda a usarla en menos de 5 minutos. |  
| **Medición** | Prueba con 2–3 usuarios nuevos. |  

---

#### RNF10  
| Identificador | RNF-010 |  
|----------------|----------|  
| **Nombre** | Mensajes de error claros |  
| **Descripción** | El sistema debe mostrar mensajes de error claros en caso de fallos o datos inválidos. |  
| **Medición** | Revisión visual durante pruebas funcionales. |  

---

#### RNF11  
| Identificador | RNF-011 |  
|----------------|----------|  
| **Nombre** | Documentación de endpoints |  
| **Descripción** | El sistema debe incluir documentación básica de los endpoints mediante Swagger o Postman. |  
| **Medición** | Documentación disponible en /swagger-ui o exportada. |  

---

### 2.5 Mantenibilidad

#### RNF12  
| Identificador | RNF-012 |  
|----------------|----------|  
| **Nombre** | Buenas prácticas de código |  
| **Descripción** | El código debe seguir buenas prácticas básicas de Java, como nombres claros y comentarios en clases principales. |  
| **Medición** | Revisión del código y estilo. |  

---

#### RNF13  
| Identificador | RNF-013 |  
|----------------|----------|  
| **Nombre** | Extensibilidad del sistema |  
| **Descripción** | La estructura del sistema debe permitir agregar nuevas funciones, como alertas o recordatorios, sin modificar gran parte del código. |  
| **Medición** | Extensibilidad sin reescribir más del 30% del código actual. |  
