# Escenarios de Calidad del Sistema de Control de Gastos Personales

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|----------|---------|-----------|--------------------|-----------------|------------|
| 1 | Rendimiento | Registrar un nuevo gasto o ingreso | Usuario autenticado | Carga normal (100 registros) | Operación guardada sin error | ≤ 3 s | Alta |
| 2 | Rendimiento | Consultar historial de transacciones | Usuario autenticado | Carga media | Listado mostrado completo | ≤ 5 s | Alta |
| 3 | Disponibilidad | Fallo temporal en conexión con MongoDB | Aplicación backend | Falla temporal BD | Reintento automático de conexión | Reconexión ≤ 30 s | Alta |
| 4 | Seguridad | Usuario intenta acceder a datos de otro usuario | Cliente autenticado | Producción | Respuesta HTTP 403 (prohibido) | Datos aislados por ID de usuario | Alta |
| 5 | Usabilidad | Filtrar gastos por categoría o fecha | Usuario | Web o móvil | Muestra lista filtrada correctamente | ≤ 3 clics | Alta |
| 6 | Usabilidad | Crear una nueva categoría personalizada | Usuario | Web | Interfaz clara con validación | Error < 10 % | Media |
| 7 | Escalabilidad | 100 usuarios autenticados simultáneamente | Clientes autenticados | Servidor estándar | Sin degradación notable en la respuesta | Latencia < 8 s | Alta |
| 8 | Interoperabilidad | Integrar API REST con frontend React | Sistema externo | Desarrollo | Comunicación exitosa vía JSON | 100 % de endpoints funcionales | Alta |
| 9 | Auditabilidad | Registrar cada transacción con marca de tiempo | Aplicación | Producción | Registro completo en historial | 100 % de operaciones logueadas | Media |
| 10 | Recuperación ante fallos | Reinicio del backend durante operación | Sistema | Producción | Reanudación automática del servicio | Reinicio ≤ 60 s | Media |
| 11 | Mantenibilidad | Actualización del código en un módulo del sistema | Desarrollador | Entorno de desarrollo | Despliegue sin afectar otros módulos | < 5 % de incidencias | Media |
| 12 | Portabilidad | Migrar el sistema a otro entorno (Windows/Linux) | Administrador del sistema | Pruebas | Ejecución sin errores en nuevo entorno | 100 % de funcionalidades activas | Baja |
| 13 | Seguridad | Ingreso mediante autenticación JWT | Usuario autenticado | Producción | Token válido y verificado en backend | Autenticación en ≤ 2 s | Alta |
| 14 | Rendimiento | Generar reporte mensual de gastos e ingresos | Usuario | Carga alta (datos de 12 meses) | Reporte generado sin fallos | ≤ 7 s | Media |
| 15 | Usabilidad | Exportar reporte en formato PDF o Excel | Usuario | Web | Archivo descargado correctamente | 100 % de descargas exitosas | Media |
| 16 | Disponibilidad | Mantenimiento programado del sistema | Administrador | Producción | Notificación previa y retorno estable | Interrupción ≤ 10 min | Baja |
