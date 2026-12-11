# Devoluciones, notas contables y bolsas de gasto

## Resumen Ejecutivo
- Las devoluciones, rebajas y descuentos posteriores se registran como contrasiento; la factura original nunca se modifica.
- El taller opera con opciones simples, sin códigos contables; el contador asigna cuentas, crea notas y audita.
- Disponible desde el 2026-09-27 (talleres) y ampliado a aseo y alimentos en noviembre de 2026.
- Pendiente: nota crédito electrónica DIAN (pausada) y validación contable de las cuentas provisionales.

Ver también: [Libro Contable](./ledger-and-accounting.md) · [Motor Financiero](./financial-engine-settlement.md)

## Estado

| Función | Estado |
|---|---|
| Devoluciones y ajustes de venta, con PDF | Disponible (2026-09-27) |
| Bolsas de gasto con cuenta PUC | Disponible (2026-09-27) |
| Notas contables del contador | Disponible (2026-09-27) |
| Libro Mayor con tipo de asiento, documento afectado y observaciones | Disponible (2026-09-27) |
| Rediseño de devoluciones, merma, comisiones y vista del contador | Disponible (2026-09-28) |
| Descuento de saldo en contra sobre el sueldo | Disponible (decisión del 2026-10-27) |
| Devoluciones de aseo y alimentos | Disponible, desactivado por defecto |
| Nota crédito electrónica DIAN | **Pausada** |

## 1. Devoluciones y ajustes a comprobantes de venta

### Qué se puede ajustar

| Tipo | Qué es | Cuenta |
|---|---|---|
| Devolución de repuesto | Unidades enteras, hasta lo no devuelto | `4175` |
| Rebaja de mano de obra | Antes de IVA, global o por servicio | `415505` |
| Descuento posterior | Antes de IVA | `417595` |
| Anular factura completa | Devuelve todo lo restante en un solo comprobante | Las anteriores |

Un ajuste puede combinar varios y recibe su propio número (visible como `NC-0001`).

### Reglas de cálculo
- Se calcula sobre las líneas originales de la venta, no sobre la configuración actual.
- Precio neto del descuento original; IVA a la tasa de la venta.
- Las retenciones del cliente se reversan en proporción: recibe base + IVA − lo que él retuvo.
- Comisiones y retenciones de pasarela no se reversan.
- Nunca se devuelve más de lo vendido ni más del total facturado.
- El asiento debe cuadrar al centavo y se aplica en una sola transacción.

### Decisiones de negocio

| Situación | Tratamiento |
|---|---|
| Venta a crédito | Se descuenta de las cuotas pendientes, de la última hacia atrás. El excedente se devuelve por Caja o Bancos |
| Repuesto revendible | Vuelve al inventario al costo de la venta original (`1435`) |
| Repuesto defectuoso | No vuelve; su costo va a pérdida (`531095`) |
| Rebaja de mano de obra | La comisión del mecánico se reversa en proporción, aunque ya esté pagada; el exceso queda como saldo en su contra |
| Varios mecánicos en un servicio | Cada uno asume su proporción |
| Factura electrónica (CUFE) | Se registra y queda marcada "Nota Crédito DIAN pendiente" |
| Fecha | Hoy o un mes aún no cerrado |

### Asientos que genera

| Tipo | Impacto | Efecto |
|---|---|---|
| `SALE_RETURN` | Débito | Resta ingreso; sale de caja solo lo reembolsado |
| `TAX_IVA_REV` | Débito | Reversa el IVA |
| `RET_FUENT_REV`, `RET_IVA_REV`, `RET_ICA_REV` | Crédito | Reversan retenciones |
| `INV_COGS_REV` | Débito y crédito | Reversa el costo (`1435` / `6135`) |
| `INV_RETURN_LOSS` | Débito | Pérdida por defectuoso |
| `MECH_COMMISSION_REV` | Débito y crédito | Reversa la comisión (`233525`) |
| `AR_REDUCTION` | Crédito | Rebaja la cartera (`130505`) |
| `CASH_PAYMENT` | Crédito | Reembolso desde Caja o Bancos |

### Anulación
Anular un ajuste o una nota copia sus líneas con montos negativos bajo un número nuevo: todos los totales se cancelan solos. Se revierte el stock y las cuotas. Una anulación no se puede anular, ni un ajuste con nota DIAN ya emitida.

### En pantalla
- Se inicia desde el Historial de Órdenes (dueño o administrador).
- Tres pestañas (repuestos, mano de obra, descuento), vista previa en vivo, aviso del impacto (salida de dinero o reducción de deuda) y motivo obligatorio.
- Genera un PDF "Nota Crédito" interno. **No es el documento electrónico de la DIAN.**

## 2. Bolsas de gasto con cuenta PUC

| Bolsa inicial | Cuenta |
|---|---|
| Arriendo | `512005` |
| Servicios Públicos | `513505` |
| Aseo y Cafetería | `519525` |
| Insumos del Taller | `519595` |
| Herramientas Menores | `519595` |
| Otros Gastos Generales | `519595` |

- Cada sede crea, renombra o desactiva sus bolsas (nunca se borran).
- Solo el contador cambia la cuenta, y solo a clases 5, 6 o 7.
- Al registrar un gasto se elige la bolsa y si sale de Caja o Bancos.

## 3. Notas contables del contador
- Ajustes o reclasificaciones sobre cualquier transacción, con comprobante `NTC-`.
- Solo el contador las crea y anula; el dueño las consulta.
- Exigen al menos 2 líneas, cuadre exacto y mes abierto.
- Atajo "Reclasificar": parte de una línea de un comprobante existente.
- **Afectan el Libro Mayor, pero nunca la utilidad ni la caja que ve el dueño** (salvo el saldo por cuenta de Caja o Bancos).

## 4. Libro Mayor exportable (Excel)

| Hoja | Contenido |
|---|---|
| Principal | Columnas originales más Tipo de Asiento, Documento Afectado, Observaciones y Tipo de Comprobante |
| Ajustes y Notas | Un renglón por comprobante, con estado y autor |
| Mayor por Cuenta | Agrupado por cuenta, con saldo anterior, acumulado y total |

Las anulaciones aparecen en la columna contraria con valor positivo (Siigo y Alegra no aceptan negativos). El contador puede agregar observaciones sin editar el libro.

## 5. Vista del contador y equipo (2026-09-28)
- Finanzas y Flujo de Caja en **solo lectura**, por sede.
- Buscador por número de comprobante tal como se ve en pantalla.
- Numeración visible: `FV-0038`, `NC-0001`, y `RC-` / `CE-` según sea entrada o salida.
- Las comisiones no se ajustan a mano: salen de las facturas y se paga exactamente lo pendiente.
- **Merma o daño** desde "Corregir Stock": pérdida (`531095`) contra inventario (`1435`), sin tocar caja.

## 6. Saldo en contra descontado del sueldo (2026-10-27)
- Solo con **autorización escrita y firmada** del trabajador, con monto máximo (Código Sustantivo del Trabajo, art. 149).
- Se descuenta el menor valor entre saldo en contra, sueldo y cupo autorizado restante.
- El sueldo se registra completo como gasto; de caja sale el neto.
- La casilla viene desmarcada. Sin autorización, el saldo solo se descuenta de comisiones.

## 7. Seguridad y permisos

Aislamiento por sucursal reforzado en la base de datos: ningún ajuste ni nota puede cruzar datos entre sedes.

| Acción | Dueño | Admin | Contador | Mecánico |
|---|---|---|---|---|
| Registrar o anular devolución | Sí | Sí | Consulta | No |
| Registrar gasto | Sí | Sí | No | No |
| Gestionar bolsas | Sí | Sí | Sí | No |
| Asignar cuenta PUC a una bolsa | No | No | Sí | No |
| Notas contables y observaciones | Consulta | No | Sí | No |

## 8. Devoluciones de aseo y alimentos (2026-11-07)
Módulo independiente del de talleres, **desactivado por defecto** y activable por negocio.

| Regla | Detalle |
|---|---|
| Alcance | Solo devolución de mercancía, parcial o total. Corregir un precio = devolución total + venta nueva |
| Factura electrónica externa | Exige la referencia de la nota crédito (solicitada → nota emitida → conciliada) |
| Venta a crédito | Primero rebaja la cartera; el excedente, en dinero o saldo a favor (cuenta provisional `280505`) |
| Saldo a favor | Se genera y consulta. Su aplicación general a ventas nuevas queda para una versión futura (hoy se usa en correcciones de pedidos) |
| Defectuoso | Pérdida total, devolución al proveedor o reparable. Nunca vuelve al inventario disponible |
| Pedidos bajo fabricación | Lo no fabricado se cancela sin costo; lo fabricado se costea al costo real del lote |
| Permisos | Escriben dueño y administrador; el contador consulta |
| Trazabilidad | Las devoluciones no se editan ni se borran |
| Puntaje | Las devoluciones se descuentan del historial; una venta devuelta al 100% no cuenta |

En esa entrega, además:
- Las ventas entre empresas dejaron de contar en el puntaje de personas.
- Un despacho a crédito no puede salir de una solicitud de contado ni sin autorización vigente.

### Correcciones y cancelaciones de pedidos (2026-11-14)
- **Corrección:** devolución total, venta corregida y aplicación del saldo a favor, sin duplicar ingreso, cartera, costo ni inventario.
- **Cancelación:** lo no entregado se reversa y el valor pagado vuelve en dinero o saldo a favor.
- Cada una genera una nota crédito interna en PDF, marcada "no es documento electrónico DIAN".
- No hay nota débito ni nota crédito solo por valor.

## 9. Pendientes
- **Nota crédito electrónica DIAN:** pausada hasta que un taller use facturación electrónica y se pueda probar de punta a punta.
- **Validación contable y jurídica** (aseo y alimentos): retenciones proporcionales, redondeos, texto de la nota crédito y cuentas provisionales `531095`, `280505`, `423595` y `523550`.
- Plazo máximo para devoluciones (sin política definida).

## 10. Calidad
- 918 pruebas automáticas al cerrar la primera entrega (2026-09-27) y 964 tras la segunda (2026-09-28).
- Invariante probado: devolver todo deja utilidad, IVA, caja y cartera en $0.
- Verificado en un taller de prueba con efecto neto cero: 52 comprobantes cuadrados y sin celdas negativas.

Motor: `backend/utils/saleAdjustment.js` (talleres), `backend/utils/ventaDevolucion.js` (aseo y alimentos).

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-09-29 | El documento se titula "Nota Crédito" y coincide con su número |
| 2026-11-08 | Avance de las devoluciones de venta |
| 2026-11-15 | Ajuste de la protección de registros al eliminar un negocio |
| 2026-11-16 | Destino de los productos defectuosos y activación de devoluciones |
| 2026-11-17 | Saldo a favor del cliente |
| 2026-12-01 | Notas internas ligadas a su corrección o cancelación |
