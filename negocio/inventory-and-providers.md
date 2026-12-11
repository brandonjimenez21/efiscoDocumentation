# Inventario y Proveedores

## Resumen Ejecutivo
- Inventario con historial inalterable de cada movimiento (Kardex), costo promedio y stock mínimo calculado por consumo.
- Compras a proveedores con liquidación de impuestos, pago a plazos y lectura de facturas por OCR.
- Importación masiva desde Excel y tablero de herramientas con disponibilidad en tiempo real.

Ver también: [Bahías y órdenes](./work-orders-and-bays.md) · [Motor Financiero](../finanzas/financial-engine-settlement.md) · [Libro Contable](../finanzas/ledger-and-accounting.md) · [Arquitectura](../arquitectura/architecture-overview.md#5-inventario-y-kardex-inmutable)

## 1. Ficha del repuesto

| Campo | Regla |
|---|---|
| Nombre y categoría | Categoría de lista o texto libre ("Otra", desde 2026-08-28) |
| Unidad de medida | Texto libre y opcional (desde 2026-10-05; antes se restringía por categoría) |
| Número | El valor de la medida (el 55 de "55 mm"). Opcional |
| Unidad de inventario | N/A, Unidad, Par o Kit |
| Referencia | Código del fabricante o de la factura (2026-10-18). Opcional |
| Ubicación habitual | Lado y posición por defecto |
| Costo y margen | Precio sugerido = Costo / (1 − Margen) |
| IVA | 0%, 5% o 19%, automático según la categoría. Un 0% se respeta (corregido el 2026-10-27: antes pasaba a 19%) |

## 2. Control de existencias

- **Kardex inmutable:** todo movimiento queda registrado. En pantalla se llama "Historial de Repuesto".
- "Editar" no cambia el stock; solo "Añadir Stock" o "Corregir Stock", que dejan rastro.
- No se aceptan cantidades inválidas ni se puede consumir más de lo disponible.
- Un repuesto con historial de uso no se puede eliminar (se recomienda dejarlo en 0).
- **Líquidos y químicos** de taller: se cobran al agregarlos, pero el stock baja solo cuando el mecánico marca "¿Se agotó el contenedor?".
- **Devoluciones:** el repuesto revendible vuelve al stock; el defectuoso queda registrado sin sumar ([detalle](../finanzas/adjustments-and-accounting-notes.md)).

### Stock mínimo y rotación
| Métrica | Fórmula |
|---|---|
| Rotación (informativa) | Stock actual / uso promedio por servicio |
| Stock mínimo vital | Redondeo hacia arriba de (uso promedio × 2); mínimo 1 sin historial |

La pestaña **Matriz** muestra rotación, uso promedio, stock mínimo y valor por producto. Desde el 2026-10-30, el stock final incluye lo producido en lotes (antes podía salir negativo).

### Corregir Stock (2026-09-28)
Es solo un ajuste físico: nunca mueve dinero.

| Motivo | Cuándo | Efecto contable |
|---|---|---|
| Error de conteo | Se contó o digitó mal | Reversa contra capital (`1435` / `3705`); no es costo |
| Merma o daño | Roto, vencido o dañado (nota obligatoria) | Pérdida (`531095` / `1435`); resta utilidad |

## 3. Visibilidad por rol

| Dato | Dueño | Admin | Mecánico | Mecánico restringido |
|---|---|---|---|---|
| Margen | Sí | No | No | No |
| Costo | Sí | Sí | No | No |
| Precio sugerido | Sí | Sí | Sí | No |
| Valor total del inventario y Matriz | Sí | Sí | Sí | No |
| Editar costo y precio al cobrar | Sí | Sí | No | No |

El contador tampoco edita costos ni precios. El control se aplica también en el servidor. Al mecánico restringido se le avisa si un repuesto no tiene precio, sin revelar montos.

## 4. Importación masiva desde Excel o CSV (2026-08-08)
Solo para el dueño. Hasta 8 MB y 2.000 filas.

| Paso | Qué hace |
|---|---|
| 1. Subir | Detecta el separador y la codificación (tildes y ñ correctas) |
| 2. Mapear columnas | Sugiere el mapeo (nombre, cantidad, costo, categoría, medida); solo el nombre es obligatorio |
| 3. Vista previa | Tabla editable. En duplicados se elige sumar, crear aparte o ignorar |
| 4. Confirmar | Revalida en el servidor e informa creados, sumados, ignorados y fallidos |

Genera un solo comprobante contable por archivo.

## 5. Herramientas (2026-08-01)
Catálogo separado de los repuestos: no se consumen ni se venden.

- Tablero visual con foto o ícono automático según el nombre.
- Cada tipo tiene cantidad total y unidades dañadas; "disponibles" y "en uso" se calculan en vivo según las órdenes en ejecución.
- Muestra qué orden y qué mecánico tiene cada herramienta.
- No se puede reservar sin unidades libres ni eliminar una con historial.

## 6. Proveedores y compras

### Perfil tributario
Persona Natural, Régimen Simple, Régimen Ordinario o Gran Contribuyente. Determina las retenciones según la [matriz de compras](../finanzas/financial-engine-settlement.md#matriz-de-retenciones-en-compras). La ReteICA puede definirse por proveedor, en por mil (9.66 = 0.966%). Tope de compras: 10 UVT.

### Registrar una compra

| Función | Detalle |
|---|---|
| Método de pago | Obligatorio: banco (GMF 4x1000), tarjeta (costo de transacción) o efectivo |
| A plazos | Genera cuotas por pagar, con fecha editable en cada una |
| Pago de cuota | GMF opcional si es por transferencia (2026-10-14) |
| OCR | AWS Textract extrae proveedor, ítems y valores; **siempre se confirma antes de guardar** |
| Tiempo de entrega | Compara el último pedido con el promedio de los últimos 5 |
| Documentos | Reporte de egresos y comprobante por compra |
| Foto de la factura (2026-09-26) | Se guarda en almacenamiento privado (máx. 5 MB); el contador la descarga junto al comprobante |

El proveedor EFISCO (cobro del software) es de solo lectura para el taller.

### Lote y vencimiento por OCR (2026-10-28)
- Lee lote y fecha de vencimiento de cada línea, editables, para talleres y veterinarias.
- Vincula automáticamente con el inventario solo si la coincidencia es clara, y pide revisión.

### Cantidades decimales (2026-10-30)
Cada línea usa una sola cantidad en stock, Kardex y costo.

| Producto | Cantidad |
|---|---|
| Materia prima de aseo y alimentos | Hasta 3 decimales (se rechaza si el redondeo cambia más de 1%) |
| Envases y tapas, repuestos, veterinaria y producto terminado | Unidades enteras |

Las compras de insumos de aseo se registran desde Proveedores por presentación y contenido, con costo por gramo o mililitro y aviso de costo atípico (2026-11-01).

### Nombres distintos por proveedor (2026-11-02)
El sistema aprende cómo llama cada proveedor a un producto, para sumar al mismo insumo sin duplicarlo. Aplica también a compras de la red de distribuidoras.

### Diferencias con el inventario (2026-11-02)
Si la factura trae otra referencia, unidad, categoría o código, se muestran y **solo se aplican las aprobadas**. El nombre y el precio de venta nunca se modifican. El cambio de unidad con existencias solo ocurre dentro de la misma familia (L a ml, kg a g).

### Tarro y tapa en una sola línea
| Ámbito | Cómo funciona |
|---|---|
| Compras (2026-11-16) | Se marca qué palabras del nombre son tarro y tapa y cómo se reparte el valor. Cada compra puede ajustar cantidades; el total siempre coincide con la factura |
| Distribuidoras (2026-11-18) | Misma separación al recibir mercancía, sin costos |

## 7. Talleres de bicicletas (2026-10-03)
Cambian solo los textos de ayuda (ejemplos de ciclismo); reglas y fórmulas son las mismas.

## 8. Limitaciones conocidas
- No existe la función "anular compra". En noviembre de 2026 una compra con la unidad mal interpretada (gramos y kilos) debió revertirse manualmente; la causa no está confirmada.
- La referencia de un despacho de distribuidora solo se guarda al crear un repuesto nuevo.

## Referencias técnicas
| Área | Código |
|---|---|
| Inventario | `inventory.controller.js`, `utils/inventoryMetrics.js` |
| Importación | `inventoryImport.service.js`, `InventoryImportModal.jsx` |
| Herramientas | `tools.controller.js`, `ToolsBoard.jsx` |
| Compras | `purchaseRegistration.service.js`, `providers.controller.js` |
| Pruebas | `backend/tests/inventory/`, `backend/tests/providers/` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-19 | Las cantidades se validan contra el stock real |
| 2026-07-20 | Corrección de columnas en la tabla de inventario |
| 2026-07-23 | Ubicación habitual de cada repuesto |
| 2026-07-25 | Nombres más claros para el historial de repuestos (Kardex) |
| 2026-07-28 | Asiento contable del inventario inicial |
| 2026-07-31 | Los márgenes solo los ve el dueño |
| 2026-08-04 | Solo dueño y administrador editan costos y precios |
| 2026-08-09 | Sugerencia de repuestos por tipo de servicio (retirada el 2026-09-10) |
| 2026-09-03 | Corrección de reportes impresos en blanco |
| 2026-09-07 | El mecánico con vista restringida no ve costos |
| 2026-09-08 | Aviso "Sin precio asignado" |
| 2026-09-09 | La orden sugiere los repuestos cotizados |
| 2026-09-10 | Retiro de los kits por servicio |
| 2026-09-11 | Se identifica qué repuestos vienen de una cotización |
| 2026-09-27 | Devoluciones de repuestos vendidos |
| 2026-11-05 | Totales de la Matriz de Stock calculados en la base de datos |
| 2026-11-06 | Desglose de insumos de una factura |
| 2026-11-12 | Reversión de una compra registrada con la unidad de medida equivocada |
