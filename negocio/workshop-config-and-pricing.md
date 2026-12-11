# Configuración del Taller y Tarificación

## Resumen Ejecutivo
- Desde un solo panel, el dueño administra datos del negocio, equipo, catálogo, pasarelas y diseño de factura.
- Los parámetros fiscales y contables son exclusivos del contador.
- Los precios se ajustan solos según vehículo, gama y complejidad, siempre con posibilidad de editarlos.
- Soporta varias sucursales y distintos tipos de negocio (taller, veterinaria, aseo y más).

Ver también: [Bahías y órdenes](./work-orders-and-bays.md) · [Motor Financiero](../finanzas/financial-engine-settlement.md) · [Libro Contable](../finanzas/ledger-and-accounting.md) · [Suscripción y crecimiento](../comercial/growth-and-subscription-billing.md)

## 1. Alta de un negocio

1. El negocio **solicita acceso**; EFISCO lo verifica manualmente antes de que opere.
2. Elige su tipo: taller, veterinaria, aseo u otra vertical disponible. Un taller indica además qué atiende (bicicletas, motos y carros, o ambos) y su especialidad (mecánica, latonería y pintura, o mixta).
3. Completa la configuración inicial: datos del negocio y, en talleres y veterinarias, al menos un servicio en el catálogo. Ya no se exige registrar empleados (2026-10-09).

Todo taller nuevo inicia como **No Responsable de IVA**, el régimen más conservador, hasta que el contador configure el real.

## 2. Panel de Configuración (`/config`)
Acceso del dueño. Un administrador autorizado solo ve el Catálogo de Servicios.

| Sección | Contenido |
|---|---|
| Datos del Taller | Nombre, dirección, ciudad, teléfono, horario, costos fijos, saldo inicial (efectivo y banco por separado), contrato de afiliación firmado, suscripción pendiente de pago |
| Diseño de Factura | Foto del taller y plantilla del comprobante |
| Mi Equipo | Empleados, compensación, permisos y pagos |
| Catálogo de Servicios | Servicios con margen básico y premium |
| Pasarelas | Tarifas de Bold y Addi, y recarga de folios de facturación electrónica |
| Bolsas de Gasto | Categorías de gasto (la cuenta contable la define el contador) |

## 3. Equipo y permisos

Compensación: sueldo fijo, comisión o mixto. El dueño también puede registrarse como mecánico.

| Permiso | Alcance | Por defecto |
|---|---|---|
| Crear catálogo | Un administrador puede crear mecánicos y servicios | No |
| Modo Mecánico | Lo activa el propio administrador para asignarse trabajos | No |
| Vista restringida | Oculta datos sensibles a un mecánico concreto | Sí |
| Recepción y Cotizaciones | Aplica a **todos** los mecánicos del taller | No |
| Cambiar de sede | Un administrador opera en una o varias sucursales | No |
| Calendario | Sincroniza las órdenes del empleado con su Google Calendar | No |

- Un correo no puede repetirse entre cuentas de la plataforma.
- **Pagos:** se registra sueldo y comisión pendiente por el valor exacto del libro contable. Un saldo en contra se descuenta de pagos posteriores ([detalle](../finanzas/adjustments-and-accounting-notes.md)). Queda historial por empleado (2026-10-17).

## 4. Catálogo y tarificación

### Margen sugerido de mano de obra

| Nivel | Gama | Complejidad | Rango | Sugerido |
|---|---|---|---|---|
| Premium | Alta | Alta | 60%–45% | 50% |
| Premium | Baja | Alta | 60%–45% | 50% |
| Básico | Alta | Baja | 60%–45% | 50% |
| Básico | Baja | Baja o media | 55%–40% | 45% |

La gama "Media" (bicicletas) se cobra como Baja. El valor siempre es editable.

### Nivel de servicio según el vehículo

| Condición | Nivel |
|---|---|
| Marca de gama alta | Premium |
| Marca normal con más de 10 años o complejidad alta | Premium |
| Bicicleta eléctrica o complejidad alta | Premium |
| Los demás casos | Básico |

Marcas de gama alta (revisadas el 2026-09-10 con base en ANDEMOS):

- **Carros:** BMW, Mercedes-Benz, Audi, Porsche, Volvo, Land Rover, Jaguar, Lexus, Mini, Cupra, Tesla, DS, Cadillac, Infiniti.
- **Motos:** Ducati, BMW Motorrad, Harley-Davidson, Triumph, MV Agusta, Aprilia, Indian, Royal Enfield.

## 5. Formas de vender

| Modalidad | Cómo funciona |
|---|---|
| Descuento por regateo | En pesos al liquidar; reduce la base de impuestos y queda registrado en la contabilidad |
| Crédito en cuotas | El ingreso se reconoce al facturar y la caja entra cuota a cuota, con comprobante en cada pago |
| Venta Directa | Venta de mostrador sin orden; tarifa EFISCO de $150 COP por unidad |
| Venta Directa identificada (2026-10-05) | Con cédula: registra al cliente por QR si es nuevo y suma a su Puntaje EFISCO |

### Tarifas de pasarelas

| Pasarela | Modalidad | Tarifa |
|---|---|---|
| Bold presencial | Tarjeta nacional | 2.99% + $300 |
| Bold presencial | Tarjeta internacional | 3.99% + $300 |
| Bold presencial | QR o billetera | 1.50% |
| Bold en línea | Tarjeta nacional | 3.49% + $900 |
| Bold en línea | Tarjeta internacional | 4.49% + $900 |
| Bold en línea | QR o billetera | 1.50% |
| Addi | — | 10.5% (configurable) |

Un taller en Régimen Ordinario soporta además la [retención de la pasarela](../finanzas/financial-engine-settlement.md): ReteRenta 1.5%, ReteIVA 15% y ReteICA.

## 6. Módulo del Contador
Solo el contador puede modificar estos datos; el dueño los consulta.

### Regímenes fiscales

| Régimen | Cobra IVA | Régimen Simple | Retiene a proveedores |
|---|---|---|---|
| No Responsable de IVA | No | No | No |
| Régimen Simple | Sí | Sí | No |
| Régimen Ordinario | Sí | No | Sí |
| Gran Contribuyente | Sí | No | Sí |

### Retenciones
- Tres matrices: al vender, al comprar y de pasarela, con tasas editables.
- Desde el 2026-09-16 el contador puede ajustar cada retención ante excepciones municipales o de empresa. La pantalla distingue lo personalizado del valor legal y permite restablecerlo.
- Reglas completas en el [Motor Financiero](../finanzas/financial-engine-settlement.md).

### Plan Único de Cuentas
Códigos configurables, con tres plantillas según el régimen.

| Bloque | Códigos por defecto |
|---|---|
| Ingresos y ventas | `4135`, `417595`, `1435`, `6135`, `510506`, `5290`, `2408` |
| Devoluciones (2026-09-27) | `4175`, `531095` |
| IVA | `240805`, `240810`, `240820`, `135520` |
| Retenciones por pagar | `2365`, `236540`, `236525`, `2367`, `2368` |
| Retenciones a favor | `135515`, `135518`, `135595` |
| Control financiero | `130505`, `220505`, `4210`, `5305`, `111005`, `3705` |

### Otros
- Identidad legal (NIT, razón social, prefijo) e IVA por categoría de repuesto (10 categorías).
- Facturación electrónica con Dataico: cada taller usa su propia subcuenta, con prueba de conexión.
- Exportación del [Libro Mayor](../finanzas/ledger-and-accounting.md) en Excel, con numeración de comprobantes.

## 7. Diseño de factura (2026-09-21)

| Elemento | Opciones |
|---|---|
| Foto del taller | PNG, JPG o WebP de hasta 2 MB; cada sucursal puede tener la suya |
| Bloques | 11 bloques reordenables: visibilidad, ancho, letra (8 a 20 px), colores y alineación |
| Estilo global | Tres tipografías, esquinas y paletas de color |
| Fotos del vehículo | Hoja aparte o dentro del documento; 1 a 3 por fila, alto de 80 a 320 px |
| Vista previa | En edición o como PDF real (2026-11-18) |

El encabezado (siempre primero) y las fotos no se pueden ocultar. La factura electrónica DIAN usa su propio diseño.

## 8. Sucursales (2026-09-23)
Un solo nivel: sede principal y sucursales.

| Se hereda de la principal | Es propio de cada sucursal |
|---|---|
| Identidad legal, régimen, tasas y cuentas contables | Inventario (inicia vacío) |
| Numeración de facturación electrónica | Foto (opcional) |
| Catálogo de servicios (compartido) | Tipo de vehículos que atiende |
| Plantilla del comprobante | Equipo |

- El contador puede ver cada sede o el consolidado.
- **Cerrar una sucursal** exige no tener stock, órdenes abiertas, cuotas ni pagos pendientes, cotizaciones, recepciones o empleados activos. El inventario se puede trasladar a la principal sin mover caja. Si tiene historial, se archiva en lugar de borrarse.

## 9. Talleres de bicicletas y e-bikes (2026-10-03)

| Aspecto | Comportamiento |
|---|---|
| Tipo de taller | Autos y motos, bicicletas o mixto; un taller exclusivo solo acepta su familia |
| Categorías | Ruta, Montaña (MTB), Urbana, E-Bike, Gravel |
| Identificador | Serial del marco o código generado (`MARCA-REFERENCIA-TIPO`) en lugar de placa |
| Catálogo | Servicios propios de ciclismo |
| Contabilidad | Sin cambios |

Limitaciones: dos bicicletas de igual marca, referencia y tipo comparten el código generado; los talleres creados antes de esa fecha deben agregar los servicios de ciclismo manualmente.

## 10. Datos del cliente y privacidad

### Red EFISCO: reconocer un cliente (2026-10-05)
Si un cliente ya se registró en otro comercio de la red y **autorizó compartir sus datos**, la venta directa lo reconoce por su cédula.

- Solo se copian datos de contacto; nunca historial, puntaje ni vehículos.
- Requiere haber aceptado la versión 1.1.0 o posterior del texto de autorización.
- Cada reconocimiento queda en auditoría.

### Fecha de nacimiento (2026-10-05)
- Se usa solo para validar la identidad antes de mostrar un puntaje.
- Nunca se muestra a talleres ni comercios.
- Se bloquea tras varios intentos fallidos y cada intento queda registrado.
- Quienes tengan una autorización anterior pueden renovarla en `/actualizar-autorizacion`.

## Referencias técnicas

| Área | Código |
|---|---|
| Configuración | `Config.jsx`, `ContadorPanel.jsx`, `workshop.controller.js` |
| Tarificación | `vehicleClassifier.js`, `utils/pricing.js`, `utils/pricingTiers.js` |
| Retenciones | `utils/retentionMatrix.js`, `utils/financialEngine.js` |
| Factura | `InvoiceTemplateEditor.jsx`, `utils/invoiceTemplate.js` |
| Bicicletas | `utils/vehicleProfile.js`, `utils/vehicleCategories.js` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-25 | Texto más claro en el registro |
| 2026-07-26 | Configuración mínima antes de operar |
| 2026-07-27 | Corrección en el formulario de facturación electrónica |
| 2026-07-28 | Datos completos del negocio para el Libro Mayor |
| 2026-07-29 | Esos datos se reubican y quedan opcionales |
| 2026-08-05 | Tarifa de Venta Directa |
| 2026-08-16 | Cuenta contable para descuentos |
| 2026-08-18 | Datos del cliente en los asientos contables |
| 2026-08-23 | Permiso para que un administrador cree catálogo |
| 2026-08-24 | Ese administrador accede solo a la pestaña de catálogo |
| 2026-09-07 | Vista restringida por mecánico |
| 2026-09-08 | Tarifa por hora editable por empleado (retirada de la pantalla el 2026-09-18) |
| 2026-09-13 | Acceso de mecánicos a Recepción y Cotizaciones, configurable |
| 2026-09-18 | Comisión por servicio |
| 2026-09-26 | Permisos de administrador por sucursal |
| 2026-09-28 | La comisión pendiente se paga por el valor exacto del libro contable |
| 2026-10-21 | Especialidad del taller |
| 2026-10-25 | Tipos de negocio: taller, veterinaria o aseo |
| 2026-10-27 | Módulos de veterinaria y aseo |
| 2026-10-30 | Aseo, alimentos y tiendas no requieren catálogo de servicios |
