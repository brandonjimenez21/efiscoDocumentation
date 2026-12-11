# Disputas de pago y auditoría inmutable (2026-10-07)

## Resumen Ejecutivo
- El cliente reporta desde "Mi Puntaje" un pago no reflejado; mientras se revisa, esa cuota no cuenta como mora.
- El taller tiene 5 días hábiles para aprobar o rechazar; si no responde, el reclamo se aprueba solo.
- Cada acción queda en un registro de auditoría que no se puede editar ni borrar (cadena de hashes SHA-256).

## Flujo del reclamo

| Paso | Quién | Qué ocurre |
|---|---|---|
| 1. Reporte | Cliente (Mi Puntaje) | En "Tus movimientos" (cuotas de toda la red), cada cuota pendiente sin reclamo ofrece "¿Reportar inconsistencia o pago no reflejado?" |
| 2. Ticket e inmunidad | Sistema | Crea el ticket `DISP-0001`, marca la cuota `EN_DISPUTA` y fija un plazo de 5 días hábiles |
| 3. Revisión | Taller (`/pagos-por-verificar`) | El dueño o un administrador aprueba o rechaza con motivo |
| 4. Vencimiento | Proceso automático (cada hora) | Escala el caso y, vencido el plazo, lo aprueba |

### 1. Reporte del cliente
| Campo | Regla |
|---|---|
| Tipo | `pago_no_registrado`, `monto_incorrecto` u `otro` |
| Comprobante | JPG, PNG, WEBP o PDF, máx. 5 MB. Obligatorio salvo en `otro` |
| Fecha y monto pagado | Opcionales |
| Observación | 5 a 500 caracteres |

Límite: 5 reclamos por cédula cada 15 minutos.

### 2. Ticket e inmunidad
- El ticket sale de una secuencia de la base de datos (puede haber saltos si falla una inserción).
- Plazo: 5 días hábiles (lunes a viernes, sin contar festivos).
- Mientras la disputa está abierta, la cuota **no cuenta como mora, cartera castigada ni aceleración de deuda**. La deuda sí cuenta para el IEA, y el puntaje muestra la bandera `DISPUTA_ABIERTA`.
- Solo puede haber una disputa abierta por cuota, y un reclamo rechazado no se puede volver a presentar.

### 3. Revisión del taller
- El menú muestra el contador "X pagos por verificar", también en las alertas del Dashboard. Desde el 2026-10-17 el rol contador no ve ese ítem ni la ruta: solo dueño y administrador.
- El comprobante se abre con una URL firmada válida 10 minutos.
- **Aprobar** registra el cobro con la misma lógica de un pago normal y usa la fecha declarada por el cliente, para que la demora del taller no le cuente como mora.
- **Rechazar** exige un motivo y la cuota vuelve a contar.
- El contador y el mecánico solo consultan.
- En `monto_incorrecto` con un monto menor al saldo, se abona solo ese monto. Un reclamo `otro` se cierra sin mover la caja.

### 4. Vencimiento
- Con 2 días hábiles o menos: un único aviso (`DISPUTE_ESCALATED`) por correo al contador y alerta por Telegram.
- Plazo vencido: aprobación automática (`AUTO_APPROVED_TIMEOUT`, medio `banco`), registro del cobro y aviso al contador.

## Auditoría inmutable (`audit_events`)
- **Solo inserción:** la base de datos rechaza modificar, borrar o vaciar la tabla.
- **Encadenada:** cada registro guarda el hash del anterior y el propio (SHA-256). La función `verify_audit_chain()` devuelve la primera fila alterada.
- **Eventos:** `DISPUTE_CREATED`, `DISPUTE_PROOF_VIEWED`, `DISPUTE_APPROVED`, `DISPUTE_REJECTED`, `DISPUTE_ESCALATED`, `AUTO_APPROVED_TIMEOUT`.
- **Datos de cada evento:** fecha y hora, actor (`client`, `workshop_user` o `system`), taller, cuota y SHA-256 del comprobante.
- **Modo estricto:** si un evento crítico no se puede registrar, la acción no se completa. Si el dinero ya se movió, se envía una alerta.
- **Comprobantes:** almacenamiento privado, tipo validado por el contenido del archivo (no por su nombre) y hash guardado junto al reclamo.

## Datos de prueba
- "Tus movimientos" tiene un botón **Actualizar** que recarga la lista sin cerrar la sesión.
- Los movimientos de talleres de prueba solo los ven las cuentas de demostración, marcados "Movimiento de prueba, no afecta tu puntaje". Para un cliente real se ocultan.

## Endpoints

| Método | Ruta | Acceso | Función |
|---|---|---|---|
| GET | `/api/clients/score-portal/movements` | Sesión del portal | Cuotas del cliente con el estado del reclamo |
| POST | `/api/clients/score-portal/disputes` | Sesión del portal | Crea el reclamo |
| GET | `/api/disputes?status=` | Taller | Lista con días hábiles restantes |
| GET | `/api/disputes/pending-count` | Taller | Cantidad pendiente |
| GET | `/api/disputes/:id/proof` | Taller | URL firmada del comprobante (la consulta queda auditada) |
| POST | `/api/disputes/:id/approve` | Dueño o administrador | Aprueba (`cash_channel`: `banco` o `efectivo`) |
| POST | `/api/disputes/:id/reject` | Dueño o administrador | Rechaza (`reason`: 5 a 500 caracteres) |

## Calidad
Pruebas automáticas de servicio, controladores, flujo HTTP y cálculo de días hábiles (`backend/tests/disputes/`). La cadena de auditoría, la inmutabilidad, la numeración de tickets y la unicidad se verificaron contra un PostgreSQL 16 desechable. El registro del cobro se simula en las pruebas.
