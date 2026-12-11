# Pruebas y Monitoreo

## Resumen Ejecutivo
- **340 suites y 3.163 pruebas automáticas**, todas en verde (2026-11-07).
- Ningún cambio llega a producción si las pruebas fallan.
- Prueba de carga sin fallos: 1.080 usuarios virtuales en local y 495 en producción.
- Monitoreo con 20 alertas en tiempo real, que nunca incluyen datos de clientes.

Ver también: [Arquitectura](../arquitectura/architecture-overview.md) · [Seguridad](../SEGURIDAD.md)

## 1. Pruebas automáticas

- Backend con **Jest**; la base de datos y la autenticación se simulan, así que las pruebas no tocan datos reales.
- Se ejecutan en integración continua y el despliegue solo ocurre si pasan.

### Evolución de la cobertura

| Fecha | Suites | Pruebas |
|---|---|---|
| 2026-09-21 (integración continua, ejecución #165) | 144 | 763 |
| 2026-09-26 | 156 | 823 |
| 2026-10-05 | 229 | 1.792 |
| 2026-11-05 | 315 | 2.808 |
| 2026-11-07 | **340** | **3.163** |

### Qué se prueba

| Área | Ejemplos de lo que se garantiza |
|---|---|
| Motor financiero | Liquidación de servicios y compras, IVA, retenciones según el régimen de cada parte, comisiones de pasarela |
| Contabilidad | Todo asiento cuadra en partida doble (tolerancia de 2 centavos) antes de guardarse; consecutivos sin saltos de formato; Libro Mayor con tercero completo |
| Finanzas | Libros mensuales, punto de equilibrio, productividad, resumen del Dashboard, hora de Colombia |
| Órdenes y bahías | Varios servicios y mecánicos, horario del taller, órdenes finalizadas bloqueadas |
| Comisiones | Cada mecánico comisiona solo sobre la mano de obra de sus servicios |
| Inventario | Stock mínimo, kardex, consumo gradual de lubricantes y químicos |
| Facturación electrónica | Facturas y documentos soporte DIAN comparados campo a campo |
| Cuotas y cobros | Reparto exacto de cuotas, abonos parciales |
| Permisos | Cada rol solo ve y modifica lo que le corresponde; protección contra intentos repetidos |
| Consentimiento legal | La aceptación y el rechazo del cliente quedan registrados |
| Suscripción | Descuentos por referidos, pagos y comisiones |
| Comprobantes PDF | Motor principal y respaldo, fotos, plantillas personalizadas sin inyección de código |

### Motor de puntaje
- Pruebas de la escala 50 a 250, ventana de 90 días, historial nuevo (arranca en 50) y datos inválidos.
- **Simulación Monte Carlo** del motor real sobre 10.000 perfiles en 5 grupos (sin historial, élite, mora crítica, atípicos y ruido): ningún error ni puntaje fuera de rango.

### Base de datos real
Desde 2026-11-07, las devoluciones tienen además un banco de pruebas sobre un PostgreSQL desechable: partida doble, inventario, permisos por fila, inmutabilidad, reversas, idempotencia y saldo a favor.

## 2. Prueba de carga

Realizada con [Artillery](https://www.artillery.io/) sobre negocios desechables, sin emitir documentos reales ante la DIAN.

| Entorno | Usuarios virtuales | Fallos | Tiempo de respuesta (p95) |
|---|---|---|---|
| Local | 1.080 | 0 | 1,5 s |
| Producción, a media escala | 495 | 0 | 2,3 s |

**Escenarios:** Bahía (35%), Recepción (30%), registro público (20%) e Inventario (15%).

Las dos modalidades de facturación electrónica se validaron además contra la DIAN, ambas aceptadas.

## 3. Monitoreo y alertas

Las alertas llegan al equipo EFISCO por un canal de Telegram separado del que usan los clientes: una falla en uno no afecta al otro.

### Privacidad
**Ninguna alerta contiene datos de los clientes de un negocio.**
- Los errores internos se depuran antes de enviarse.
- El texto de errores de proveedores externos se omite por completo, porque puede citar datos personales.
- Como máximo, la alerta identifica el negocio afectado.

### Catálogo: 20 puntos de alerta

| Categoría | Alertas | Qué detecta |
|---|---|---|
| Infraestructura | 5 | Errores del servidor, fallas no controladas, base de datos sin respuesta (se revisa cada 5 minutos) y reinicios o despliegues |
| Pagos | 3 | Confirmaciones fallidas de Bold, Addi o Mercado Pago |
| Facturación electrónica | 2 | Facturas que no se pudieron emitir |
| Mensajes a clientes | 4 | Códigos de verificación, reportes o solicitudes que no se pudieron enviar |
| Contabilidad interna | 2 | Gasto de suscripción o comisión de referido sin registrar |
| Accesos | 2 | Bloqueos por intentos repetidos |
| Altas | 2 | Negocios nuevos registrados |

Un mismo error no se repite más de una vez cada 5 minutos.

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-23 | Costo de repuestos en el margen |
| 2026-07-25 | Forma de pago obligatoria en compras |
| 2026-07-26 | Alertas internas y protección de accesos |
| 2026-07-28 | Numeración de comprobantes |
| 2026-07-29 | Eliminación protegida de cuentas |
| 2026-07-30 | Partida doble obligatoria |
| 2026-08-09 | Mensajes por Telegram |
| 2026-08-14 | Pruebas organizadas por módulo |
| 2026-08-18 | Correo obligatorio en el registro de clientes |
| 2026-08-19 | Corrección: la integración continua pasa a ejecutar todas las pruebas |
| 2026-08-24 | Recuperación de contraseña de empleados y permisos de catálogo |
| 2026-09-07 | Cada mecánico ve solo sus órdenes |
| 2026-09-08 | Saldos de Caja y Bancos |
| 2026-09-10 | Retiro de los kits por servicio de la interfaz |
| 2026-09-17 | Último día del cálculo anterior de comisiones |
| 2026-09-18 | Comisión por servicio |
| 2026-09-19 | Cálculos del Dashboard en la base de datos |
| 2026-09-27 | Diagnóstico de memoria del servidor |
| 2026-09-29 | IVA incluido en el precio |
| 2026-10-02 | Datos de prueba fuera del puntaje |
| 2026-10-03 | Módulo de bicicletas |
| 2026-10-04 | Motor de puntaje |
| 2026-10-10 | Cobro del Puntaje B2B |
| 2026-11-18 | Nuevo motor de PDF |
