# Motor Financiero: liquidación y fórmulas

## Resumen Ejecutivo
- Calcula ventas y compras de un taller con las reglas tributarias de Colombia: IVA, Retefuente, ReteIVA, ReteICA y GMF 4x1000.
- Las retenciones dependen del régimen de cada parte y el contador puede ajustar la matriz.
- Cada operación se registra en el libro contable con partida doble validada antes de guardar.

Ver también: [Libro Contable](./ledger-and-accounting.md) · [Devoluciones y notas](./adjustments-and-accounting-notes.md) · [Tableros](./workshop-finance-dashboards.md) · [Arquitectura](../arquitectura/architecture-overview.md)

## 1. Flujo de una venta

```mermaid
flowchart TD
    Start([Inicio]) --> Data[Mano de obra + repuestos + configuración + descuento]
    Data --> Margin[Margen según el catálogo del taller]
    Margin --> Bruto[Subtotal bruto]
    Bruto --> Desc[Descuento comercial]
    Desc --> Base[Base gravable]
    Base --> IVA[IVA según tasa del taller y de cada ítem]
    IVA --> Total[Total factura]
    Total --> Ret{"Cliente retenedor y supera umbral UVT"}
    Ret -- Sí --> CalcRet[ReteFuente, ReteICA y ReteIVA según régimen]
    Ret -- No --> NoRet[Sin retenciones del cliente]
    Total --> Gateway{Paga con pasarela}
    Gateway -- Bold o Addi --> Comm["Comisión + IVA, y retención de pasarela si es Régimen Ordinario"]
    Gateway -- Efectivo --> NoComm[Sin comisión]
    CalcRet & NoRet & Comm & NoComm --> Ledger[(Libro contable)]
    Ledger --> Net[Ingreso neto de caja]
```

Las retenciones del cliente y los cargos de la pasarela son independientes: cada uno se resta por separado del total.

## 2. Liquidación de ventas

```
Subtotal Bruto = Mano de Obra (con margen) + Repuestos (con margen)
Descuento      = valor en pesos, entre 0 y el Subtotal Bruto
Subtotal Neto  = Subtotal Bruto − Descuento        (base gravable)
IVA            = Subtotal Neto × tasa del taller   (si es responsable de IVA)
Total Factura  = Subtotal Neto + IVA

Ingreso neto = Total − ReteFuente − ReteICA − ReteIVA − Comisión − IVA de la comisión
               − ReteRenta, ReteIVA y ReteICA de la pasarela
```

- La tasa de IVA es la configurada por el taller; el 19% es solo el valor por defecto. Un 0% configurado se respeta.
- El total facturado queda guardado en la orden y se muestra en el historial de servicios.

### Margen de mano de obra
Al crear un servicio, el sistema sugiere un margen según su nivel; el taller puede cambiarlo.

| Nivel | Gama | Complejidad | Rango | Sugerido |
|---|---|---|---|---|
| Premium | Alta | Alta | 45% a 60% | 50% |
| Premium | Baja | Alta | 45% a 60% | 50% |
| Básico | Alta | Baja | 45% a 60% | 50% |
| Básico | Baja | Baja o Media | 40% a 55% | 45% |

Cualquier otra combinación usa 45% (rango 40% a 55%).

### Descuento comercial (2026-08-16)
- En pesos, no condicionado: según la DIAN reduce la base de IVA y retenciones de todo el documento.
- Se prorratea entre mano de obra y cada repuesto antes de calcular su IVA.
- Contablemente el ingreso se registra completo y el descuento va a la cuenta `417595` (Descuentos en ventas). También se refleja en la factura electrónica.

### Ocultar el IVA al cliente (2026-09-29)
- El cliente paga el precio pactado y el IVA sale de adentro. Ejemplo: en $100.000 al 19%, el ingreso es $84.034 y el IVA $15.966.
- Es **solo visual**: contabilidad, retenciones y factura electrónica DIAN no cambian.
- El comprobante y los mensajes muestran un total único.
- Reemplazó la antigua "exención de IVA por orden" (2026-09-17), que eliminaba el IVA de la contabilidad.
- Pendiente: la nota crédito de estas ventas sí discrimina el IVA.

### Comisiones de pasarela

| Medio | Bold presencial | Bold en línea |
|---|---|---|
| Tarjeta nacional | 2.99% + $300 | 3.49% + $900 |
| Tarjeta internacional | 3.99% + $300 | 4.49% + $900 |
| QR o billetera | 1.50% | 1.50% |

Addi usa la tasa configurada por el taller. Sobre toda comisión se cobra IVA del 19%.

## 3. Retenciones en ventas
Aplican cuando el cliente es agente retenedor y la venta supera el umbral en UVT.

```
ReteFuente = Base × tasa de retefuente (declarante)
ReteICA    = Base × (tarifa de ICA / 1000)
ReteIVA    = IVA × tasa de ReteIVA
```

| Régimen del taller | ReteFuente | ReteICA | ReteIVA |
|---|---|---|---|
| No responsable de IVA | Sí | Sí | No aplica (no genera IVA) |
| Régimen Simple | **No** (Art. 911 ET) | **No** (Art. 911 y Decreto 1091 de 2020) | Sí |
| Régimen Ordinario | Sí | Sí | Sí |
| Gran Contribuyente | **No** (autorretenedor) | **No** | **No** |

El régimen del cliente no cambia el resultado: solo importa si es agente retenedor.

### Retención de la pasarela
Bold y Addi retienen sobre el giro al taller (Art. 401-4 ET), además de las retenciones del cliente.

| Concepto | Tasa por defecto | Aplica a |
|---|---|---|
| ReteRenta | 1.5% de la base | Solo Régimen Ordinario |
| ReteIVA | 15% del IVA | Solo Régimen Ordinario |
| ReteICA | 4 por mil (0.4%) de la base | Solo Régimen Ordinario |

No responsables de IVA, Régimen Simple y Gran Contribuyente no la sufren.

## 4. Ventas a crédito
- El ingreso se reconoce completo al liquidar; la caja entra a medida que se cobran las cuotas, sin contar la venta dos veces.
- La cartera y las cuotas se registran por el **valor neto** (lo que el cliente retiene lo paga directamente a la DIAN).
- Las cuotas siguen el intervalo pactado entre la venta y la primera cuota (30 días si no hay intervalo válido), con fechas editables.

Ver [Panel de Cobros](./workshop-finance-dashboards.md#3-panel-de-cobros).

## 5. Liquidación de compras

```
Base            = Total / 1.19        (si el proveedor es responsable de IVA; si no, Base = Total)
IVA de compra   = Total − Base        (si la factura trae el IVA explícito, manda ese)
GMF             = Total × 0.004       (pago por banco con 4x1000 activo; se registra aparte)
Pago al proveedor = Total − ReteFuente − ReteICA − ReteIVA
```

### Matriz de retenciones en compras

| Taller comprador / Proveedor | Ordinario o persona natural | Régimen Simple | Gran Contribuyente |
|---|---|---|---|
| No responsable o Simple | Ninguna | Ninguna | Ninguna |
| Ordinario | ReteFuente + ReteICA | Solo ReteIVA (Art. 437-2 ET) | Ninguna |
| Gran Contribuyente | ReteFuente + ReteICA + ReteIVA | Solo ReteIVA | Ninguna |

ReteFuente y ReteICA exigen además superar el tope de compras en UVT.

| Tasa | Valor por defecto |
|---|---|
| ReteFuente, proveedor declarante | 2.5% |
| ReteFuente, no declarante | 3.5% |
| ReteICA | 9.66 por mil (o la tarifa propia del proveedor) |
| ReteIVA | 15% del IVA |

> Simplificación: la norma fija topes propios para la ReteIVA a proveedores del Régimen Simple (27 UVT en bienes, 4 UVT en servicios). EFISCO usa el mismo tope de compras.

### Compras a plazos
Igual que las ventas a crédito: el costo se reconoce al comprar y la salida de caja al pagar cada cuota. Los paneles muestran estas partidas como "Causado, pendiente de pago".

## 6. Configuración por el contador

### Matriz de retenciones editable (2026-09-16)
- El contador puede cambiar celda por celda si aplica cada retención, para excepciones municipales o de empresa.
- Solo se guardan las celdas modificadas; "Restablecer" vuelve al valor legal.
- Cotización, vista previa y factura usan la misma función, así que siempre coinciden.
- El umbral en UVT se aplica por encima de la matriz.

### UVT y topes (2026-09-26)

| Parámetro | Valor oficial |
|---|---|
| UVT 2026 | $52.374 (Resolución DIAN 000238 del 15 de diciembre de 2025) |
| Tope de servicios | 2 UVT |
| Tope de compras | 10 UVT |

El contador puede personalizarlos; si no lo hace, el taller sigue automáticamente los valores oficiales.

## 7. Partida doble
- Antes de guardar cualquier comprobante se valida que débitos y créditos sean iguales (tolerancia de 2 centavos). Si no cuadra, no se guarda nada.
- Las retenciones practicadas a proveedores se registran como pasivo (crédito).
- La comisión de mecánicos se causa contra `233525` (Comisiones por pagar) y se cancela contra la misma cuenta al pagarla.

## 8. Costos fijos
El botón "Pagar Costo Fijo" registra el gasto real contra Caja o Bancos, en la cuenta de la [bolsa de gasto](./adjustments-and-accounting-notes.md#2-bolsas-de-gasto-con-cuenta-puc) elegida (Arriendo `512005`, Servicios `513505`, Otros `519595` y las que cree el taller). La tarjeta "Costos de Operación" suma el presupuesto y lo pagado, mostrados por separado.

## 9. Devoluciones y ajustes de venta (2026-09-27)
El ajuste se calcula a partir del comprobante original, no de la configuración actual:
- Precio neto del descuento e IVA a la tasa de la venta original.
- Retenciones del cliente reversadas en proporción.
- Comisiones y retenciones de pasarela no se reversan.
- El costo vuelve a inventario o va a pérdida, y las cuotas se rebajan de la última hacia atrás.

Detalle en [Devoluciones y notas contables](./adjustments-and-accounting-notes.md#1-devoluciones-y-ajustes-a-comprobantes-de-venta).

## Referencias técnicas

| Función | Código |
|---|---|
| Ventas y compras | `backend/utils/financialEngine.js` (`liquidateClientInvoice`, `liquidateSupplierPurchase`) |
| Matriz de retenciones | `backend/utils/retentionMatrix.js` y su espejo en el frontend |
| Márgenes | `backend/utils/pricing.js`, `frontend/src/utils/pricingTiers.js` |
| Ajustes de venta | `backend/utils/saleAdjustment.js` |
| Pruebas | `backend/tests/financialEngine.test.js`, `backend/tests/billing/` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-30 | Ningún comprobante descuadrado puede guardarse |
| 2026-07-31 | Ajuste de órdenes liquidadas antes de una corrección |
| 2026-08-01 | En ventas a crédito a agentes retenedores, la cartera reconoce el neto |
| 2026-09-02 | Tres parámetros dejan de ser editables por el negocio |
| 2026-09-13 | El total de cada factura queda guardado |
| 2026-09-15 | Corrección de valores por defecto en cotizaciones |
