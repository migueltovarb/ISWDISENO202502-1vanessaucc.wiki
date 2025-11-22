# Requerimientos Funcionales - Sistema de Control de Gastos Personales

## 1. Gestión de Usuarios  

### RF1  
| Identificador | RF-001 |  
|----------------|---------|  
| **Nombre** | Registro de usuario |  
| **Descripción** | El sistema debe permitir a los usuarios registrarse proporcionando nombre completo, correo electrónico y contraseña, validando que el correo no esté duplicado y tenga un formato válido. |  
| **Prioridad** |  Alta |

---

### RF2  
| Identificador | RF-002 |  
|----------------|---------|  
| **Nombre** | Inicio de sesión |  
| **Descripción** | El sistema debe permitir a los usuarios iniciar sesión ingresando su correo electrónico y contraseña previamente registrados. |  
| **Prioridad** |  Alta |

---

### RF3  
| Identificador | RF-003 |  
|----------------|---------|  
| **Nombre** | Recuperación de contraseña |  
| **Descripción** | El sistema debe permitir recuperar la contraseña mediante el envío de un enlace de restablecimiento al correo electrónico registrado. |  
| **Prioridad** |  Media |

---

### RF4  
| Identificador | RF-004 |  
|----------------|---------|  
| **Nombre** | Cierre de sesión |  
| **Descripción** | El sistema debe permitir cerrar sesión de forma segura, invalidando la sesión activa del usuario. |  
| **Prioridad** |  Alta |

---

## 2. Gestión de Movimientos Financieros  

### RF5  
| Identificador | RF-005 |  
|----------------|---------|  
| **Nombre** | Registro de gastos |  
| **Descripción** | El sistema debe permitir registrar gastos indicando categoría, monto, fecha y descripción opcional. |  
| **Prioridad** |  Alta |

---

### RF6  
| Identificador | RF-006 |  
|----------------|---------|  
| **Nombre** | Registro de ingresos |  
| **Descripción** | El sistema debe permitir registrar ingresos indicando monto, fuente, fecha y descripción opcional. |  
| **Prioridad** |  Alta |

---

### RF7  
| Identificador | RF-007 |  
|----------------|---------|  
| **Nombre** | Edición de movimientos |  
| **Descripción** | El sistema debe permitir editar la información de un gasto o ingreso previamente registrado por el usuario. |  
| **Prioridad** |  Media |

---

### RF8  
| Identificador | RF-008 |  
|----------------|---------|  
| **Nombre** | Eliminación de movimientos |  
| **Descripción** | El sistema debe permitir eliminar un gasto o ingreso registrado por el usuario, previa confirmación. |  
| **Prioridad** |  Media |

---

### RF9  
| Identificador | RF-009 |  
|----------------|---------|  
| **Nombre** | Visualización de movimientos |  
| **Descripción** | El sistema debe mostrar una lista con todos los gastos e ingresos registrados, permitiendo filtrarlos por fecha, categoría o tipo (ingreso/gasto). |  
| **Prioridad** |  Alta |

---

## 3. Gestión de Categorías  

### RF10  
| Identificador | RF-010 |  
|----------------|---------|  
| **Nombre** | Creación de categorías personalizadas |  
| **Descripción** | El sistema debe permitir crear categorías personalizadas para clasificar los gastos e ingresos según las preferencias del usuario. |  
| **Prioridad** |  Media |

---

### RF11  
| Identificador | RF-011 |  
|----------------|---------|  
| **Nombre** | Edición y eliminación de categorías |  
| **Descripción** | El sistema debe permitir editar o eliminar las categorías personalizadas creadas por el usuario. |  
| **Prioridad** |  Media |

---

### RF12  
| Identificador | RF-012 |  
|----------------|---------|  
| **Nombre** | Visualización de categorías |  
| **Descripción** | El sistema debe mostrar las categorías disponibles al registrar o filtrar gastos e ingresos. |  
| **Prioridad** |  Baja |

---

## 4. Reportes y Estadísticas  

### RF13  
| Identificador | RF-013 |  
|----------------|---------|  
| **Nombre** | Generación de reportes mensuales |  
| **Descripción** | El sistema debe permitir generar reportes mensuales con el resumen de ingresos, gastos y balance general del usuario. |  
| **Prioridad** |  Alta |

---

### RF14  
| Identificador | RF-014 |  
|----------------|---------|  
| **Nombre** | Visualización de gráficos |  
| **Descripción** | El sistema debe mostrar gráficos estadísticos que representen los gastos por categoría, ingresos por fuente y evolución mensual del balance. |  
| **Prioridad** |  Media |

---

### RF15  
| Identificador | RF-015 |  
|----------------|---------|  
| **Nombre** | Exportar reportes |  
| **Descripción** | El sistema debe permitir exportar los reportes en formato PDF o Excel para que el usuario pueda guardarlos o compartirlos. |  
| **Prioridad** |  Baja |

---

## 5. Configuración y Seguridad  

### RF16  
| Identificador | RF-016 |  
|----------------|---------|  
| **Nombre** | Control de acceso y seguridad |  
| **Descripción** | El sistema debe proteger la información del usuario mediante cifrado de contraseñas, uso de protocolos seguros y control de acceso autenticado. |  
| **Prioridad** |  Alta |
