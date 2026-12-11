# Seguridad: resumen de controles

## Resumen Ejecutivo
- Cada taller ve únicamente sus datos: control en la aplicación y seguridad a nivel de fila en la base de datos.
- Sesiones en cookie `httpOnly`, segundo factor disponible, cifrado AES-256-GCM y auditoría inmutable.
- Datos personales tratados con consentimiento versionado (Ley 1581 de 2012).

> El detalle operativo (configuración, rutas internas y procedimientos) se mantiene en documentación privada.

## Aislamiento entre talleres

| Control | Cómo funciona |
|---|---|
| Multi-tenant en la aplicación | El taller y el rol se toman de la sesión, nunca de un dato enviado por el cliente |
| Seguridad a nivel de fila (RLS) | Negación por defecto: las tablas nuevas no tienen acceso público y todo pasa por el backend. Cada migración que crea tablas se audita |

## Autenticación y sesiones

| Control | Cómo funciona |
|---|---|
| Sesión | JWT propio en cookie `httpOnly`, inaccesible para el JavaScript de la página |
| Panel de administración | Autenticación separada, con otro secreto y otra cookie |
| Roles | Dueño, administrador, mecánico y contador, con vistas restringidas por empleado |
| Segundo factor | TOTP (RFC 6238) disponible para todas las cuentas, con códigos de recuperación de un solo uso. Su obligatoriedad se activa por política del negocio |
| Contraseñas | Requisitos visibles en pantalla y PIN de bloqueo por inactividad |
| Restablecimiento | Enlaces de un solo uso que no sirven como sesión |

## Protección de datos

| Control | Cómo funciona |
|---|---|
| Cifrado en reposo | AES-256-GCM para secretos de terceros, con llave fuera del código y rotación soportada |
| Contraseñas propias | Hash con sal (scrypt) |
| Archivos | Comprobantes y contratos en almacenamiento privado, con URLs firmadas de corta duración |
| Consentimiento | Cada texto legal tiene versión; un cambio sustancial exige nueva autorización (Ley 1581 de 2012) |

## Prevención de abuso y trazabilidad

| Control | Cómo funciona |
|---|---|
| Límites de intentos | Inicio de sesión, códigos de un solo uso, restablecimiento y límite global por IP (no falsificable con encabezados) |
| Auditoría | Registro inmutable con cadena de hashes: cualquier alteración se detecta |
| Alertas | Aviso automático ante patrones anómalos (varias IPs contra una cuenta, ráfagas de consultas) |
| Webhooks de pago | Verificación en tiempo constante y rechazo por defecto si falta configuración |
| Documentos | HTML escapado en todo lo que se convierte a PDF o correo |

## Proceso
- Las migraciones de base de datos se revisan y ejecutan manualmente; el código no altera el esquema.
- Los scripts que escriben datos reales exigen confirmación explícita y usan modo de prueba por defecto.
- Los controles de seguridad (sesiones, permisos, límites, cifrado, segundo factor) tienen pruebas automáticas en integración continua.
