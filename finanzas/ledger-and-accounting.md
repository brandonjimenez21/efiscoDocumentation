# Libro Contable (Ledger)

## Resumen Ejecutivo
- Todo movimiento de dinero del taller queda en un único libro con partida doble y número de comprobante.
- Distingue **caja real** (dinero que entra o sale) de asientos **informativos** (impuestos, costos, retenciones).
- Saldo real = saldo de caja − IVA por pagar, con el mismo criterio en todas las pantallas (2026-11-14).
- El Libro Mayor se exporta a Excel con los datos de terceros que exigen Siigo y Alegra.

Ver también: [Motor Financiero](./financial-engine-settlement.md) · [Devoluciones y notas](./adjustments-and-accounting-notes.md) · [Tableros](./workshop-finance-dashboards.md)

## 1. Caja real vs. informativo
Muchos asientos describen a dónde se fue el dinero, pero su efecto de caja **ya está incluido** en otro asiento. Sumarlos aparte los contaría dos veces.

| Concepto | Ejemplo |
|---|---|
| **Caja real** | Cobro de un servicio, pago a proveedor, sueldo pagado |
| **Informativo** | IVA generado, retenciones, comisión de pasarela, costo de ventas, comisión causada pero no pagada |

Hay dos bases contables que no son intercambiables:

| Base | Responde | Dónde se usa |
|---|---|---|
| Caja | ¿Cuánto dinero real hay? | Libros mensuales cerrados |
| Devengo | ¿Cuánto gané en el periodo? | Utilidad Neta y comparación mensual |

## 2. Saldos

### Fórmulas
```
Entradas        = Σ caja real en crédito (sin saldo inicial)
Salidas         = Σ caja real en débito  (sin saldo inicial)
Saldo de caja   = Entradas − Salidas + Saldo inicial
Saldo real      = Saldo de caja − IVA por pagar
```

- El saldo inicial (capital migrado del cuaderno o Excel) es caja real, pero se muestra aparte: no es una venta ni un gasto del periodo.
- Flujo de Caja arranca desde el saldo e IVA acumulados antes del rango, no desde cero.

### Saldo real: criterio único (2026-11-14)
| Regla | Detalle |
|---|---|
| IVA por pagar | Lo pendiente de liquidar (0 si da a favor) más lo liquidado y no pagado ([reservas de impuestos](./tax-reserves-and-liquidation.md)) |
| IVA ya pagado | No se resta otra vez |
| IVA a favor | Se informa aparte; no aumenta el disponible |
| Sin dato confiable | Se muestra "No disponible" |
| Fechas pasadas | Solo se calcula si el rango termina hoy |

Esto corrigió un cálculo anterior que descontaba dos veces el IVA ya pagado y sumaba el IVA a favor.

### Caja y Bancos por separado (2026-09-08)
- El saldo de cada cuenta suma todos los movimientos con su código PUC (débito suma, crédito resta).
- El saldo inicial se registra y corrige por canal (efectivo o banco) de forma independiente.
- Caja + Bancos puede no coincidir con el Saldo real: este resta el IVA. Los movimientos sin cuenta asignada se muestran como "otros".

### Flujo de caja (2026-11-14)
- **Flujo neto de efectivo** junto a la utilidad neta, para compararlos.
- **Por cobrar** y **Por pagar**: posición a hoy según las cuotas pendientes.
- Ajustes muestra "Saldo disponible hoy". Una compra no se refleja corrigiendo el saldo inicial; las correcciones posteriores al inicio de operaciones se señalan para revisión del contador y nunca se revierten solas.
- "Añadir stock" no es una compra: entra contra capital, sin tocar caja ni generar deuda.

### Contrapartidas automáticas

| Evento | Asientos |
|---|---|
| Compra de contado | `SUP_PAY` + `CASH_PAYMENT` a Caja o Bancos |
| Compra a crédito | `SUP_PAY` sin caja + `AP_RECOGNITION` (220505) + cuotas |
| Pago de cuota a proveedor | `SUP_PAY` (220505) + `CASH_PAYMENT` |
| Cobro de cuota de cliente | `INC_GROSS` (130505) + `CASH_RECEIPT` |

## 3. Tipos de movimiento

### Ventas e ingresos
| Tipo | Impacto | Caja real | Descripción |
|---|---|---|---|
| `INC_GROSS` | Crédito | Sí | Ingreso por servicio. En ventas a crédito vale 0 al liquidar; cada cuota cobrada genera otro |
| `TAX_IVA` | Crédito | No | IVA generado (solo si es mayor a $0) |
| `AR_RECOGNITION` | Débito | No | Reconocimiento de la cartera |
| `CASH_RECEIPT` | Débito | No | Entrada a Caja o Bancos |
| `RET_FUENT` / `RET_ICA` / `RET_IVA` | Débito | No | Retenciones practicadas por el cliente |
| `GW_FEE` / `GW_VAT` | Débito | No | Comisión de pasarela y su IVA |
| `GW_RET_RENTA` / `GW_RET_IVA` / `GW_RET_ICA` | Débito | No | Retención de la pasarela |
| `SALES_DISCOUNT` | Débito | No | Descuento comercial (`417595`) |
| `NON_OP_INC` | Crédito | Sí | Ingreso no operacional |
| `VAT_REFUND` | Crédito | Sí | Devolución de IVA (`135520`) |
| `MAN_INC` | Crédito | Sí | Ingreso manual |
| `REFERRAL` | Crédito | Sí | Comisión por referido |

### Compras y gastos
| Tipo | Impacto | Caja real | Descripción |
|---|---|---|---|
| `SUP_PAY` | Débito | Sí | Pago a proveedor (a plazos vale 0 al registrar) |
| `AP_RECOGNITION` | Crédito | No | Reconocimiento de cuentas por pagar |
| `CASH_PAYMENT` | Crédito | No | Salida de Caja o Bancos |
| `TAX_IVA_DEDUC` | Débito | No | IVA descontable |
| `RET_FUENT_COMPRA` / `RET_ICA_COMPRA` / `RET_IVA_COMPRA` | Crédito | No | Retenciones a proveedores (pasivo con la DIAN) |
| `SW_EXPENSE` | Débito | Sí | Suscripción de software EFISCO (`5145`) |
| `MAN_EGR` | Débito | Sí | Egreso manual o costo fijo |
| `TAX_GMF` | Débito | Sí | GMF 4x1000 |
| `CARD_FEE` | Débito | Sí | Costo de transacción con tarjeta |

### Costos y nómina
| Tipo | Impacto | Caja real | Descripción |
|---|---|---|---|
| `INV_COGS` | Débito y crédito | No | Costo del repuesto vendido (`6135` contra `1435`), reconocido al liquidar |
| `MECH_COMMISSION` | Débito y crédito | No | Comisión causada (`510506` contra `233525`) |
| `MECH_COMMISSION_PAY` | Débito | Sí | Pago de la comisión (cancela `233525`) |
| `MECH_SALARY_PAY` | Débito | Sí | Sueldo pagado |

La comisión corresponde al 100% de la mano de obra de los servicios asignados a cada mecánico, sin incluir margen de repuestos (desde 2026-09-18). Lo pendiente de pago es lo causado menos lo pagado.

### Saldos iniciales
| Tipo | Impacto | Caja real | Descripción |
|---|---|---|---|
| `OPENING_BALANCE` | Débito o crédito | Sí (aparte) | Saldo inicial de Caja o Bancos |
| `OPENING_BALANCE_EQUITY` | Opuesto | No | Contrapartida en capital (`3705`) |
| `INV_OPENING_BALANCE` | Débito | No | Inventario que entra sin compra (`1435`) |
| `INV_OPENING_BALANCE_EQUITY` | Crédito | No | Contrapartida en capital |

Una importación masiva desde Excel genera un solo comprobante por archivo.

### Devoluciones y ajustes
| Tipo | Impacto | Caja real | Descripción |
|---|---|---|---|
| `SALE_RETURN` | Débito | Sí (lo reembolsado) | Devolución o ajuste (`4175`, `415505` o `417595`) |
| `TAX_IVA_REV`, `RET_*_REV` | Según el caso | No | Reversión proporcional de IVA y retenciones |
| `INV_COGS_REV` | Débito y crédito | No | El repuesto vuelve al inventario |
| `INV_RETURN_LOSS` | Débito | No | Repuesto devuelto defectuoso (`531095`) |
| `INV_SHRINKAGE` | Débito y crédito | No | Merma o daño en bodega (`531095` contra `1435`) |
| `MECH_COMMISSION_REV` | Débito y crédito | No | Reversión de comisión; puede dejar saldo en contra del mecánico |
| `AR_REDUCTION` | Crédito | No | Rebaja de cartera (`130505`) |
| `ACC_NOTE` | Débito o crédito | No | Nota del contador: afecta el Libro Mayor, no la utilidad del dueño |

**Anulaciones:** se registra el mismo asiento con montos negativos, así todos los totales se cancelan solos.

## 4. Comprobantes

| Prefijo | Se muestra como | Categoría |
|---|---|---|
| `FV-` | `FV-0038` | Ventas |
| `CP-` | `CP-0004` | Compras a proveedores |
| `CE-` | `CE-0001` | Egresos: nómina, gastos y salidas manuales |
| `ASI-` | `ASI-0005` | Saldos iniciales y ajustes de inventario |
| `CC-` | `RC-0012` entrada / `CE-0001` salida | Movimientos manuales |
| `AJV-` | `NC-0001` | Devoluciones y ajustes de venta |
| `NTC-` | `NTC-0001` | Notas contables |

- Cada taller tiene su consecutivo por prefijo.
- El número se asigna una sola vez, al registrar, y nunca se recalcula al exportar.
- La asignación y el registro ocurren en una misma transacción, así que no hay números desordenados (2026-07-29).
- Las cuotas de una venta o compra comparten el comprobante original.

## 5. Libro Mayor exportable

### Quién es el tercero
| Prioridad | Caso | Tercero |
|---|---|---|
| 1 | Orden de un cliente | El cliente, o "Cliente Ocasional" |
| 2 | Compra | El proveedor |
| 3 | Pago a empleado | El empleado |
| 4 | Ingreso por referido | Quien refirió |
| 5 | Venta de mostrador | "Cliente Ocasional" |
| 6 y 7 | Capital y movimientos sin tercero externo | El propio taller |

### Datos incluidos
Tipo de documento, tipo de contribuyente, dirección, ciudad, correo y teléfono.

| Regla | Detalle |
|---|---|
| Ciudad del cliente | La del taller (desde 2026-08-18) |
| Dirección y celular del cliente | De la orden; si faltan, del dato más reciente del mismo cliente (2026-10-12) |
| Tipo de contribuyente del taller | Se deduce del identificador: NIT con dígito de verificación o 9 dígitos es persona jurídica; otro largo, persona natural |
| Ventas de mostrador y referidos | Sin datos de contacto |
| Empleados y proveedores | Según su ficha |

## 6. Presentación en pantalla
- En cuentas de activo, un débito se muestra en verde (entrada). En ingresos, costos y pasivos, el crédito es positivo.
- El IVA descontable y los cobros de cartera siempre se muestran en positivo.
- A los talleres no responsables de IVA no se les muestra la línea "IVA Generado".

## 7. Correcciones relevantes

| Fecha | Corrección |
|---|---|
| 2026-07-25 | El punto de equilibrio duplicaba el costo de repuestos (un taller veía $54.448.158 con el doble del costo real) |
| 2026-07-26 | Signo y color invertidos en cuentas de activo; filas de IVA en $0 |
| 2026-07-28 | Saldo inicial e inventario inicial sin partida doble (el Libro Mayor mostraba bancos o inventario en negativo) |
| 2026-07-30 | Retenciones de compra registradas del lado equivocado |
| 2026-07-31 | La Utilidad Neta ahora resta el IVA del mismo periodo |
| 2026-11-14 | Criterio único de Saldo real |

Los datos históricos se corrigieron con procesos que primero simulan el cambio y no duplican registros al repetirse.

## Referencias técnicas
| Área | Código |
|---|---|
| Cálculo de saldos | `backend/utils/financialEngine.js` (`calculateGlobalHealth`, `calculateCashAccountBalances`, `calculateOperatingProfit`) |
| Etiquetas y signos | `frontend/src/utils/ledgerLabels.js` |
| Numeración | `backend/utils/documentNumbering.js` |
| Exportación | `finance.controller.js` (`generateLedgerBook`) |
| Endpoints | `/api/finance/dashboard-summary`, `/api/finance/cashflow`, `/api/finance/opening-balance`, `/api/finance/ledger-book` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-23 | Separación entre libros mensuales de caja y resultados causados |
| 2026-08-08 | Un solo comprobante de inventario inicial al importar archivos |
| 2026-08-16 | Registro contable del descuento negociado |
| 2026-09-02 | El gasto de software tiene su propio tipo de movimiento |
| 2026-09-17 | Último día del reparto proporcional de comisiones |
| 2026-09-27 | Registro contable de devoluciones de venta |
| 2026-09-28 | Registro de merma de inventario |
