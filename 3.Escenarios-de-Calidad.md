# Escenarios de Calidad del Sistema de Control de Gastos Personales

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|----------|---------|-----------|--------------------|-----------------|------------|
| 1 | Rendimiento | El usuario registra un nuevo gasto con descripción, categoría y valor | Usuario autenticado | Carga normal | El gasto se guarda correctamente en la base de datos | ≤ 2 s | Alta |
| 2 | Rendimiento | El usuario genera un informe mensual con gráficos de gastos e ingresos | Usuario autenticado | Carga media | Informe mostrado con datos correctos y sin demoras | ≤ 4 s | Alta |
| 3 | Disponibilidad | Se interrumpe temporalmente la conexión con MongoDB | Aplicación backend | Falla temporal BD | El sistema reintenta conexión y mantiene la sesión sin pérdida de datos | Reconexión ≤ 25 s | Alta |
| 4 | Seguridad | Un usuario intenta acceder al historial financiero de otro usuario | Cliente autenticado | Producción | El sistema rechaza la solicitud y muestra mensaje de acceso denegado | Datos protegidos por ID | Alta |
| 5 | Usabilidad | El usuario filtra sus gastos por mes, categoría y método de pago | Usuario | Web o móvil | Resultados filtrados correctamente con interfaz reactiva y clara | ≤ 3 clics | Alta |
| 6 | Usabilidad | El usuario edita o elimina un registro de gasto existente | Usuario | Web | Cambios guardados correctamente con confirmación visible | Error < 5 % | Media |
| 7 | Escalabilidad | Al menos 200 usuarios acceden simultáneamente a sus cuentas personales | Clientes autenticados | Servidor estándar | Sin degradación perceptible en la velocidad de respuesta | Latencia < 6 s | Alta |
| 8 | Interoperabilidad | Sincronizar datos con la versión móvil del sistema | Sistema externo | Desarrollo | Sincronización exitosa y coherente entre dispositivos | 100 % de registros coincidentes | Alta |
| 9 | Auditabilidad | El sistema registra cada cambio en el balance de usuario en una colección de logs | Aplicación | Producción | Registro con fecha, hora, ID de operación y usuario responsable | 100 % de modificaciones auditadas | Media |
| 10 | Recuperación ante fallos | Reinicio inesperado del servidor mientras se guarda una transacción | Sistema | Producción | Reanudación automática sin duplicar transacciones ni pérdida de datos | Reinicio ≤ 40 s | Alta |
| 11 | Mantenibilidad | Se actualiza el módulo de reportes sin alterar el funcionamiento general | Desarrollador | Entorno de pruebas | Despliegue exitoso sin errores en otros módulos ni reinicio del sistema | < 3 % de incidencias | Media |
| 12 | Portabilidad | Se migra la app de entorno local a un servidor en la nube | Administrador | Pruebas | El sistema funciona igual sin necesidad de modificar el código fuente | 100 % de funcionalidades activas | Media |
| 13 | Seguridad | Autenticación con token JWT durante el inicio de sesión | Usuario autenticado | Producción | Token generado, validado y almacenado correctamente | Autenticación ≤ 2 s | Alta |
| 14 | Rendimiento | El usuario consulta su balance general de ingresos y gastos | Usuario autenticado | Carga media | Balance mostrado correctamente con gráficos actualizados | ≤ 3 s | Alta |
| 15 | Usabilidad | El usuario exporta sus registros financieros en formato Excel | Usuario | Web | Archivo descargado correctamente y con datos completos | 100 % de descargas exitosas | Media |
| 16 | Disponibilidad | El sistema entra en modo mantenimiento programado | Administrador | Producción | Se notifica al usuario y el sistema vuelve estable tras mantenimiento | Interrupción ≤ 10 min | Baja |
