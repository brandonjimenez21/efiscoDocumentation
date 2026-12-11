# Reservas y liquidación de impuestos (2026-10-07)

## Resumen Ejecutivo
- EFISCO calcula cuánto debe reservar cada taller para IVA, retenciones y renta a partir de su libro contable.
- La liquidación cierra un periodo de forma atómica: ningún asiento se liquida dos veces.
- Flujo de Caja muestra la caja realmente disponible después de las reservas.

## Qué calcula cada impuesto
Todo sale del libro contable (`cash_flow_ledger`) sin modificarlo, con las mismas categorías de ingresos y costos del motor financiero.

| Impuesto | Fórmula | Periodo |
|---|---|---|
| **IVA** | IVA generado − IVA reversado − retenciones de IVA a favor (netas de reversos) − IVA descontable − devoluciones de IVA. Positivo: a pagar. Negativo: saldo a favor (no genera reserva) | Bimestral (6 al año) o cuatrimestral (3), según la configuración del taller |
| **Retenciones** | Retefuente + ReteICA + ReteIVA practicadas a proveedores (pasivo con la DIAN) | Mensual |
| **Renta** | máx(0, ingresos operativos − costos) × tasa efectiva, menos las retenciones de renta a favor | Anual, o provisional (del 1 de enero a hoy) |

Fórmula técnica del IVA: `TAX_IVA − TAX_IVA_REV − (RET_IVA − RET_IVA_REV) − TAX_IVA_DEDUC − VAT_REFUND`.

**Sobre la renta:**
- La base es la utilidad operativa **antes de IVA**. No equivale a la "Utilidad Neta" en pantalla, que además resta el IVA.
- Los ingresos se toman sin IVA y excluyen los cobros de cuotas.
- Una pérdida no genera provisión.
- La **tasa efectiva** (0 a 100) la fija solo el contador. Si está vacía, no se provisiona y la pantalla lo avisa.

## Reservas a la fecha
- Por impuesto: lo pendiente de liquidar más lo liquidado y aún no pagado. El total nunca resta saldos negativos.
- Se muestran en la tarjeta "Reservas de impuestos acumulados a la fecha".
- Cuando el rango termina hoy: **Caja disponible real después de reservas** = saldo bancario − reservas.
- Sin liquidaciones, la parte de IVA coincide con "IVA Pendiente DIAN".

## Liquidación
La ejecuta el dueño o el contador (este, sobre la sede que esté consultando).

**Reglas:**
- Solo periodos cerrados (la renta provisional llega hasta hoy).
- Un periodo no se liquida dos veces, y un asiento no se liquida dos veces por el mismo impuesto.
- Sin movimientos pendientes no se genera el corte.
- Fechas en hora de Bogotá.

**Operaciones** (`/api/finance/tax/*`):

| Operación | Efecto |
|---|---|
| `preview` | Muestra el corte sin marcar nada |
| `liquidate` | Crea el corte en una sola transacción y marca los asientos incluidos |
| `periods` | Periodos del año con su estado |
| `liquidations` | Historial |
| `liquidations/:id/mark-paid` | Marca el corte como pagado y deja de reservarlo |

Cada liquidación y cada pago quedan en el [registro de auditoría](../negocio/payment-disputes.md) (`TAX_LIQUIDATED`, `TAX_LIQUIDATION_PAID`).

## Calidad
- Pruebas automáticas de cálculo, periodos, filtros, servicio y roles.
- Prueba de equivalencia en PostgreSQL 16 con 600 asientos aleatorios de 35 combinaciones de tipo e impacto: los resultados coincidieron con el motor financiero en tres rangos distintos.
- Auditoría financiera del 2026-10-07: fórmulas, signos, base de renta y control de doble liquidación coinciden con el motor. Antes de entregar se corrigieron cinco casos borde (periodos vacíos, vista multisede, atomicidad del monto, conceptos nulos y año por defecto).

## Límites conocidos
- Marcar una liquidación como pagada no registra el egreso a la DIAN: el usuario lo registra como egreso manual.
- La provisión de renta suma todo lo no liquidado desde el inicio; no separa años pendientes.
- La periodicidad del IVA (umbral de 92.000 UVT de ingresos) no se infiere: la elige el contador.
- La renta provisional y la anual comparten movimientos, y una pérdida posterior no reajusta lo ya liquidado. Conviene mantener una sola provisional abierta por año.
- En retenciones no se restan reversiones por devoluciones a proveedores.
