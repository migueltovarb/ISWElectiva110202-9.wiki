# Requisitos Funcionales Sofware DubleSSInventary

## Historias de Usuario

| ID  | Historias de Usuario |
|-----|---------------------|
| [HU001](https://github.com/migueltovarb/ISWElectiva110202-9/issues/1) | Registrar productos en el inventario |
| [HU002](https://github.com/migueltovarb/ISWElectiva110202-9/issues/2) | Modificar información de productos |
| [HU003](https://github.com/migueltovarb/ISWElectiva110202-9/issues/3) | Registrar la venta de productos |
| [HU004](https://github.com/migueltovarb/ISWElectiva110202-9/issues/4) | Generar reportes de ventas y stock |
| [HU005](https://github.com/migueltovarb/ISWElectiva110202-9/issues/5) | Alertar cuando el stock de un producto sea bajo |
| [HU006](https://github.com/migueltovarb/ISWElectiva110202-9/issues/6) | Registrar un Usuario en el Sistema |
| [HU007](https://github.com/migueltovarb/ISWElectiva110202-9/issues/7) | Iniciar Sesión en el Sistema |
| [HU008](https://github.com/migueltovarb/ISWElectiva110202-9/issues/8) | Registro de Auditoría de Actividades del Usuario |
| [HU009](https://github.com/migueltovarb/ISWElectiva110202-9/issues/9) | Registrar la Entrada de Productos Comprados a Proveedores |
| [HU010](https://github.com/migueltovarb/ISWElectiva110202-9/issues/10) | Controlar la Caducidad de Productos Perecederos |
| [HU011](https://github.com/migueltovarb/ISWElectiva110202-9/issues/11) | Aplicar Descuentos Automáticos por Volumen de Compra |
| [HU012](https://github.com/migueltovarb/ISWElectiva110202-9/issues/12) | Consultar Historial de Movimientos de un Producto |
| [HU013](https://github.com/migueltovarb/ISWElectiva110202-9/issues/13) | Bloquear Ventas de Productos sin Stock Suficiente |
| [HU014](https://github.com/migueltovarb/ISWElectiva110202-9/issues/14) | Registrar Perfil de Clientes |
| [HU015](https://github.com/migueltovarb/ISWElectiva110202-9/issues/15) | Registrar Pagos Parciales de Clientes con Crédito |
| [HU016](https://github.com/migueltovarb/ISWElectiva110202-9/issues/16) | Configurar Promociones y Descuentos Especiales |
| [HU017](https://github.com/migueltovarb/ISWElectiva110202-9/issues/17) | Generar Reportes Personalizados de Ventas |
| [HU018](https://github.com/migueltovarb/ISWElectiva110202-9/issues/18) | Realizar Ventas de Productos |
| [HU019](https://github.com/migueltovarb/ISWElectiva110202-9/issues/19) | Generar Factura en PDF |

# User Story Map

Este es el **User Story Map** para el proyecto actual. Puedes acceder al tablero de Miro usando el siguiente enlace:

[Acceder al User Story Map en Miro](https://miro.com/welcomeonboard/S21WOHdvT3BiR3JPdDcvc2FGcEFRenBFQ2dzUmF3R0FCdlpXaHNpOUtEKzYzUDVTWHFSZjZweDlKWXhBQmRWbDBXU1dWNWhtbUZ3N25oMGFLTVQ3L3Y5SVZjbUZvakxkcHJRbFlwMm9KNzhxMlpCc29JRHE3VzQ1ZHFxV1hmaUR0R2lncW1vRmFBVnlLcVJzTmdFdlNRPT0hdjE=?share_link_id=747204227377)

# Requisitos No Funcionales Arquitectura y Escenarios de Calidad

# Arquitectura del Programa

---

## 1. **Objetivo de Negocio**
El objetivo principal del sistema de gestión de inventario es **optimizar y automatizar los procesos de control de inventario, ventas y compras**, con el fin de mejorar la eficiencia operativa, reducir errores humanos y aumentar la rentabilidad del negocio. Esto se logra mediante:

- **Registro preciso de productos**: Mantener un control detallado de entradas, salidas y stock disponible.
- **Gestión de ventas y compras**: Facilitar la venta de productos y la compra a proveedores, con integración de descuentos y promociones.
- **Reportes y análisis**: Generar reportes personalizados para la toma de decisiones estratégicas.
- **Seguridad y confiabilidad**: Proteger los datos sensibles y garantizar la disponibilidad del sistema en todo momento.

El sistema está diseñado para ser utilizado por **administradores, vendedores y encargados de almacén**, que aseguran un uso adecuado y seguro.

---

## 2. **Restricciones**
El desarrollo del sistema está sujeto a las siguientes restricciones:

### Restricciones de Negocio:
- **Presupuesto limitado**: El proyecto debe desarrollarse dentro de un presupuesto ajustado, priorizando funcionalidades críticas.
- **Tiempo de entrega**: El sistema debe estar operativo en un plazo máximo de 4 meses.
- **Cumplimiento normativo**: Debe cumplir con las regulaciones locales de facturación electrónica y protección de datos.
- **Escalabilidad**: El sistema debe poder crecer junto con el negocio, soportando un aumento en el número de usuarios y transacciones.

### Restricciones de Usuario:
- **Facilidad de uso**: La interfaz debe ser intuitiva y fácil de usar para usuarios con distintos niveles de conocimiento técnico.
- **Acceso multiplataforma**: El sistema debe ser accesible desde dispositivos móviles.

### Restricciones de Calidad:
- **Disponibilidad**: El sistema debe tener un tiempo de disponibilidad del 99.9%.
- **Rendimiento**: Las consultas y transacciones deben completarse en menos de 5 segundos.
- **Seguridad**: Debe garantizar la protección de datos sensibles y prevenir accesos no autorizados.

---

## 3. **Restricciones Tecnológicas**
El desarrollo del sistema está sujeto a las siguientes restricciones tecnológicas:

### Infraestructura:
- **Servidores**: El sistema debe ser compatible con servidores Linux (Ubuntu) y Windows Server.
- **Base de datos**: Debe utilizar una base de datos relacional (PostgreSQL) para garantizar la integridad de los datos.
- **Almacenamiento en la nube**: Opcionalmente, debe poder migrar a un entorno en la nube (AWS, Azure o Google Cloud).

### Tecnologías de Desarrollo:
- **Frontend**: Debe desarrollarse utilizando tecnologías modernas de React.js para garantizar una interfaz de usuario dinámica y responsive.
- **Backend**: Debe implementarse en un lenguaje robusto de Python (Django) para garantizar escalabilidad y rendimiento.
- **API**: Debe exponer una API RESTful para permitir la integración con otros sistemas (ERP, contabilidad, etc.).

### Seguridad:
- **Autenticación**: Debe implementar autenticación basada en tokens (JWT) para garantizar la seguridad de las sesiones.
- **Cifrado**: Todos los datos sensibles deben cifrarse tanto en tránsito (HTTPS) como en reposo (AES-256).
- **Auditoría**: Debe registrar todas las acciones realizadas por los usuarios para facilitar la auditoría y el seguimiento.

### Compatibilidad:
- **Navegadores**: Debe ser compatible con los navegadores más utilizados (Chrome, Firefox, Edge y Safari).

### Mantenibilidad:
- **Documentación**: El código debe estar completamente documentado para facilitar su mantenimiento y actualización.
- **Pruebas**: Debe incluir pruebas unitarias, de integración y de rendimiento para garantizar la calidad del software.

---

## 4. **Resumen de la Arquitectura**
La arquitectura del sistema se basa en los siguientes principios:

- **Modularidad**: El sistema está dividido en módulos independientes (inventario, ventas, compras, reportes) que pueden actualizarse o escalarse por separado.
- **Escalabilidad**: Diseñado para soportar un crecimiento en el número de usuarios y transacciones sin degradación del rendimiento.
- **Seguridad**: Implementa medidas robustas de autenticación, cifrado y auditoría para proteger los datos sensibles.
- **Interoperabilidad**: Expone una API RESTful para integrarse con otros sistemas externos (ERP, contabilidad, etc.).
- **Usabilidad**: Ofrece una interfaz intuitiva y responsive que facilita su uso en diferentes dispositivos.

Esta arquitectura garantiza que el sistema cumpla con los **objetivos de negocio**, respete las **restricciones** impuestas y utilice **tecnologías modernas y confiables** para su implementación.

---
### Escenarios de calidad 
## 1. **Seguridad**
El sistema debe garantizar la protección de datos sensibles y prevenir accesos no autorizados.

### Escenario 1: Acceso no autorizado

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario no autorizado (externo o interno).                                      |
| **Estímulo**          | Intento de acceso no autorizado al sistema o a datos sensibles.                 |
| **Artefacto**         | Sistema de autenticación y control de acceso.                                   |
| **Ambiente**          | Entorno de producción o desarrollo.                                             |
| **Respuesta**         | El sistema bloquea el acceso y registra el intento en un log de seguridad.      |
| **Medida de Respuesta**| El acceso no autorizado es bloqueado en menos de 2 segundos.                    |

### Escenario 2: Ataque de fuerza bruta

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Atacante externo.                                                               |
| **Estímulo**          | Múltiples intentos fallidos de inicio de sesión en un corto período de tiempo.  |
| **Artefacto**         | Sistema de autenticación y bloqueo de cuentas.                                  |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema bloquea la cuenta temporalmente y notifica al administrador.         |
| **Medida de Respuesta**| La cuenta se bloquea después de 5 intentos fallidos en menos de 1 minuto.       |

### Escenario 3: Fuga de datos

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario interno con acceso no autorizado.                                       |
| **Estímulo**          | Intento de exportar datos sensibles (ejemplo: lista de clientes).               |
| **Artefacto**         | Sistema de monitoreo y prevención de fugas de datos.                            |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema bloquea la acción y notifica al administrador.                       |
| **Medida de Respuesta**| La acción se bloquea en menos de 1 segundo.                                     |

---

## 2. **Disponibilidad**
El sistema debe estar disponible el 99.9% del tiempo, incluso durante horas pico.

### Escenario 1: Solicitud durante horas pico

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario del sistema.                                                            |
| **Estímulo**          | Solicitud de acceso al sistema durante horas pico.                              |
| **Artefacto**         | Servidor de aplicaciones y base de datos.                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema está disponible y responde en un tiempo aceptable.                   |
| **Medida de Respuesta**| El sistema tiene un tiempo de disponibilidad del 99.9% (menos de 9 horas de inactividad al año). |

### Escenario 2: Caída del servidor

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Fallo en el servidor.                                                           |
| **Estímulo**          | Caída del servidor principal.                                                   |
| **Artefacto**         | Sistema de redundancia y balanceo de carga.                                     |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema se redirige automáticamente a un servidor de respaldo.               |
| **Medida de Respuesta**| El tiempo de recuperación es menor a 1 minuto.                                  |

### Escenario 3: Mantenimiento programado

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de TI.                                                                   |
| **Estímulo**          | Mantenimiento programado del servidor.                                          |
| **Artefacto**         | Sistema de notificaciones y planificación de mantenimiento.                     |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | Los usuarios son notificados con anticipación y el sistema se desconecta temporalmente. |
| **Medida de Respuesta**| El tiempo de inactividad no supera las 2 horas.                                 |

---

## 3. **Rendimiento**
El sistema debe responder rápidamente, incluso bajo carga pesada.

### Escenario 1: Consulta compleja

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario del sistema.                                                            |
| **Estímulo**          | Realización de una consulta compleja (ejemplo: reporte de ventas anuales).      |
| **Artefacto**         | Base de datos y servidor de aplicaciones.                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema procesa la consulta y devuelve los resultados.                        |
| **Medida de Respuesta**| La consulta se completa en menos de 5 segundos.                                 |

### Escenario 2: Carga de datos masiva

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario del sistema.                                                            |
| **Estímulo**          | Carga de un archivo con 10,000 registros de productos.                          |
| **Artefacto**         | Sistema de procesamiento de datos.                                              |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema procesa los datos y los almacena en la base de datos.                 |
| **Medida de Respuesta**| La carga se completa en menos de 10 minutos.                                    |

### Escenario 3: Uso intensivo de la interfaz

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario del sistema.                                                            |
| **Estímulo**          | Navegación intensiva en la interfaz (ejemplo: búsqueda y filtrado de productos). |
| **Artefacto**         | Interfaz de usuario y servidor de aplicaciones.                                 |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | La interfaz responde sin retrasos.                                              |
| **Medida de Respuesta**| El tiempo de respuesta es menor a 1 segundo.                                    |

---

## 4. **Usabilidad**
El sistema debe ser fácil de usar para todos los usuarios.

### Escenario 1: Registro de venta

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Vendedor.                                                                       |
| **Estímulo**          | Necesidad de registrar una venta rápidamente.                                   |
| **Artefacto**         | Interfaz de usuario (UI).                                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El usuario completa la venta sin necesidad de asistencia.                        |
| **Medida de Respuesta**| El 90% de los usuarios completan la tarea en menos de 3 minutos.                |

### Escenario 2: Consulta de inventario

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Encargado de almacén.                                                           |
| **Estímulo**          | Necesidad de consultar el stock de un producto.                                 |
| **Artefacto**         | Interfaz de usuario (UI).                                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El usuario encuentra la información en menos de 3 clics.                        |
| **Medida de Respuesta**| El 95% de los usuarios encuentran la información en menos de 1 minuto.          |

### Escenario 3: Configuración de promociones

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Administrador.                                                                  |
| **Estímulo**          | Necesidad de configurar una promoción.                                          |
| **Artefacto**         | Interfaz de usuario (UI).                                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El usuario completa la configuración sin errores.                                |
| **Medida de Respuesta**| El 85% de los usuarios completan la tarea en menos de 5 minutos.                |

---

## 5. **Escalabilidad**
El sistema debe soportar un crecimiento en el número de usuarios y transacciones.

### Escenario 1: Aumento de usuarios

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Aumento en el número de usuarios.                                               |
| **Estímulo**          | Incremento del 50% en el número de usuarios concurrentes.                       |
| **Artefacto**         | Infraestructura del sistema (servidores, base de datos, etc.).                  |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema maneja la carga adicional sin degradación del rendimiento.            |
| **Medida de Respuesta**| El tiempo de respuesta no aumenta más del 10% bajo carga adicional.             |

### Escenario 2: Expansión a nuevas sucursales

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Expansión del negocio.                                                          |
| **Estímulo**          | Apertura de 3 nuevas sucursales.                                                |
| **Artefacto**         | Sistema de gestión de inventario.                                               |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema soporta la operación de las nuevas sucursales sin problemas.          |
| **Medida de Respuesta**| El tiempo de respuesta se mantiene estable.                                      |

### Escenario 3: Crecimiento de transacciones

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Aumento en el volumen de ventas.                                                |
| **Estímulo**          | Incremento del 100% en el número de transacciones diarias.                      |
| **Artefacto**         | Base de datos y servidor de aplicaciones.                                       |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema procesa las transacciones sin retrasos.                               |
| **Medida de Respuesta**| El tiempo de procesamiento no aumenta más del 5%.                               |

---

## 6. **Mantenibilidad**
El sistema debe ser fácil de mantener y actualizar.

### Escenario 1: Corrección de errores

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de desarrollo.                                                           |
| **Estímulo**          | Necesidad de corregir un error en el módulo de ventas.                          |
| **Artefacto**         | Código fuente y documentación del sistema.                                      |
| **Ambiente**          | Entorno de desarrollo.                                                          |
| **Respuesta**         | El equipo realiza los cambios en un tiempo razonable.                            |
| **Medida de Respuesta**| El tiempo promedio para corregir un error es de 4 horas o menos.                |

### Escenario 2: Actualización de funcionalidades

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de desarrollo.                                                           |
| **Estímulo**          | Necesidad de agregar una nueva funcionalidad (ejemplo: reporte de ventas).      |
| **Artefacto**         | Código fuente y documentación del sistema.                                      |
| **Ambiente**          | Entorno de desarrollo.                                                          |
| **Respuesta**         | El equipo implementa la funcionalidad sin afectar el sistema existente.          |
| **Medida de Respuesta**| La funcionalidad se implementa en menos de 2 días.                              |

### Escenario 3: Refactorización de código

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de desarrollo.                                                           |
| **Estímulo**          | Necesidad de mejorar la estructura del código.                                  |
| **Artefacto**         | Código fuente.                                                                  |
| **Ambiente**          | Entorno de desarrollo.                                                          |
| **Respuesta**         | El código se refactoriza sin introducir nuevos errores.                         |
| **Medida de Respuesta**| El tiempo de refactorización es menor a 1 día.                                  |

---

## 7. **Fiabilidad**
El sistema debe ser confiable y recuperarse rápidamente de fallos.

### Escenario 1: Recuperación de fallos

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Fallo en el hardware o software.                                                |
| **Estímulo**          | Caída del servidor o error en la base de datos.                                 |
| **Artefacto**         | Sistema de respaldo y recuperación.                                             |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema se recupera automáticamente y restaura los datos.                     |
| **Medida de Respuesta**| El tiempo de recuperación es menor a 10 minutos.                                |

### Escenario 2: Validación de datos

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Usuario del sistema.                                                            |
| **Estímulo**          | Ingreso de datos incorrectos en un formulario.                                  |
| **Artefacto**         | Sistema de validación de datos.                                                 |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema detecta el error y solicita corrección.                               |
| **Medida de Respuesta**| El error se detecta en menos de 1 segundo.                                      |

### Escenario 3: Pruebas de estrés

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de pruebas.                                                              |
| **Estímulo**          | Ejecución de pruebas de estrés en el sistema.                                   |
| **Artefacto**         | Sistema de gestión de inventario.                                               |
| **Ambiente**          | Entorno de pruebas.                                                             |
| **Respuesta**         | El sistema no falla y mantiene su funcionalidad bajo carga extrema.             |
| **Medida de Respuesta**| El sistema soporta 1,000 usuarios concurrentes sin fallos.                      |

---

## 8. **Portabilidad**
El sistema debe poder migrarse a diferentes entornos sin problemas.

### Escenario 1: Migración a nuevo servidor

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de TI.                                                                   |
| **Estímulo**          | Necesidad de migrar el sistema a un nuevo servidor.                             |
| **Artefacto**         | Aplicación y base de datos.                                                     |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema se migra sin errores y funciona correctamente en el nuevo entorno.    |
| **Medida de Respuesta**| La migración se completa en menos de 2 horas.                                   |

### Escenario 2: Cambio de sistema operativo

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de TI.                                                                   |
| **Estímulo**          | Necesidad de cambiar el sistema operativo del servidor.                         |
| **Artefacto**         | Aplicación y base de datos.                                                     |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema funciona correctamente en el nuevo sistema operativo.                |
| **Medida de Respuesta**| El tiempo de adaptación es menor a 4 horas.                                     |

### Escenario 3: Migración a la nube

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Equipo de TI.                                                                   |
| **Estímulo**          | Necesidad de migrar el sistema a un entorno en la nube.                         |
| **Artefacto**         | Aplicación y base de datos.                                                     |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema se migra a la nube sin problemas.                                    |
| **Medida de Respuesta**| La migración se completa en menos de 8 horas.                                   |

---

## 9. **Interoperabilidad**
El sistema debe poder integrarse con otros sistemas externos.

### Escenario 1: Integración con ERP

| **Elemento**         | **Descripción**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Fuente**            | Sistema externo (ERP).                                                          |
| **Estímulo**          | Necesidad de intercambiar datos con el sistema de inventario.                  |
| **Artefacto**         | API o interfaz de integración.                                                  |
| **Ambiente**          | Entorno de producción.                                                          |
| **Respuesta**         | El sistema intercambia datos correctamente con el ERP.                          |
| **Medida de Respuesta**| El intercambio de datos se completa en menos de 1 segundo.                      |

---

### Diagrama de escenarios de calidad 
![WhatsApp Image 2025-02-28 at 7 16 59 AM](https://github.com/user-attachments/assets/ba904048-ce83-4a73-b076-cb076a62ae6e)
