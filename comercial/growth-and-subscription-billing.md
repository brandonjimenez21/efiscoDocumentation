# Modelo Comercial, Precios y Crecimiento

## Resumen Ejecutivo
- **Pago por uso:** sin plan mensual ni costo de entrada; un taller paga $535 COP por orden liquidada ($416 desde la orden 120 del mes).
- Periodo gratis de bienvenida para cuentas nuevas: 30 días para negocios y 15 días para distribuidoras (desde 2026-12-18).
- Crecimiento por referidos: hasta 100% de descuento con 3 negocios referidos.
- Las sucursales se facturan en conjunto, así el grupo alcanza antes la tarifa menor.

Ver también: [Configuración y tarificación del taller](../negocio/workshop-config-and-pricing.md) · [Recepción y Puntaje](../negocio/reception-and-quotes.md) · [Portal de distribuidoras](../puntaje/b2b-distributor-portal.md)

## 1. Precios

### Talleres

| Concepto | Tarifa (IVA incluido) | Condición |
|---|---|---|
| Orden liquidada | $535 COP | Hasta 119 órdenes en el mes |
| Orden liquidada, alto volumen | $416 COP | Desde la orden 120; cambia solo, sin ser retroactivo |
| Repuesto en Venta Directa | $150 COP por unidad | Solo si no va dentro de una orden |
| Consulta de puntaje | $100 COP | Solo si el puntaje está disponible. **Consultas desactivadas desde el 2026-11-06** |

Una orden cuesta lo mismo tenga uno o varios servicios.

### Otros sectores (2026-10-30)

| Sector | Por venta | Tarifa por volumen | Cobro activo |
|---|---|---|---|
| Veterinaria | $535 COP | $416 desde la venta 120 del mes | Aún no |
| Aseo | $535 COP | $416 desde la venta 120 del mes | Sí (2026-11-09) |
| Alimentos | $150 COP | $90 desde la venta 560 del mes | Sí (2026-11-09) |
| Tiendas | $150 COP | $90 desde la venta 560 del mes | Sí (2026-11-09) |

Una venta es un pedido guardado, sin importar cuántos productos tenga. En aseo, esta tarifa reemplaza la de venta directa por unidad.

### Distribuidoras (2026-10-10)
Periodo gratis de 15 días para distribuidoras nuevas y después $100 COP por consulta evaluada (sin cobros mientras las consultas sigan desactivadas).

- Las distribuidoras registradas antes del 2026-12-18 conservan las condiciones que tenían.
- El beneficio gratuito que el equipo de EFISCO otorgue manualmente sigue siendo de 30 días.

## 2. Mes gratis de bienvenida (2026-08-31)

- 30 días desde la activación de la cuenta. En distribuidoras nuevas, 15 días (desde 2026-12-18); el beneficio otorgado manualmente es de 30.
- Durante ese periodo **no se acumula ningún cargo** (desde 2026-10-02), incluidas las sucursales.
- No es acumulable. Al vencer, se avisa por correo.

## 3. Referidos

| Negocios referidos | Beneficio |
|---|---|
| 1 | 33% de descuento |
| 2 | 66% de descuento |
| 3 o más | 100% de descuento |
| Platino (más de 5) | 15% de comisión pagada por EFISCO |

- Cada negocio puede registrar una sola vez quién lo refirió, sin referencias circulares.
- No hay límite de negocios que se pueden referir.
- El panel muestra el nivel actual y cuántos referidos faltan para el siguiente.
- Con 100% de descuento, la pasarela exige un cobro mínimo de $1.

## 4. Sucursales (2026-09-23)

| Centralizado en la sede principal | Independiente por sucursal |
|---|---|
| Facturación de EFISCO y conteo de volumen del grupo | Inventario, órdenes y caja |
| Catálogo de servicios y plantilla del comprobante | Foto propia (opcional) |
| Resolución de facturación electrónica | Equipo de trabajo |
| Suspensión (si se suspende la principal, se suspenden todas) | |

El dueño usa una sola cuenta y cambia de sede con un selector. Puede autorizar administradores para sedes específicas, y el contador puede ver cada una o el consolidado.

## 5. Cómo se vincula un negocio

| Paso | Qué pasa |
|---|---|
| 1. Conocer | Página de Grupo EFISCO (`/`), página para talleres (`/talleres`) y distribuidoras (`/distribuidores`) |
| 2. Evaluar | Demo en video (`/demo`) y precios publicados (`/tarifas`) |
| 3. Solicitar acceso | Formulario de solicitud |
| 4. Verificación | El equipo EFISCO verifica el negocio |
| 5. Contrato | Firma digital con constancia de fecha y versión |
| 6. Configuración | Datos del negocio y catálogo mínimo antes de operar |

**Demo pública:** cinco videos del producto real, con una cuenta de prueba: Recepción, Bahía, Facturación, Flujo de Caja y Punto de Equilibrio. Producidos con [HyperFrames](https://github.com/heygen-com/hyperframes).

## 6. Cobro y facturación

- El negocio ve lo acumulado, con su desglose, y paga con Mercado Pago desde la sede principal.
- El descuento por referidos se aplica antes de cobrar, así el pago coincide con la factura.
- EFISCO emite **factura electrónica DIAN** y registra automáticamente el gasto, con sus retenciones, en la contabilidad del negocio.
- Marcar una factura como pagada reactiva una cuenta suspendida.
- No hay cancelación de plan: quien no opera, no genera cargos.

## 7. Soporte y administración
EFISCO cuenta con un panel interno, con autenticación independiente, para activar cuentas, dar seguimiento a pagos y comisiones de referidos, y medir el uso del portal Mi Puntaje. Las cuentas de prueba se excluyen de las métricas.

## 8. Correcciones relevantes

| Fecha | Corrección |
|---|---|
| 2026-09-02 | El gasto de software se contabilizaba como inventario |
| 2026-10-02 | Los cargos se acumulaban durante el mes gratis |
| 2026-11-09 | El panel no contaba las ventas de aseo, alimentos y tiendas |

## Referencias técnicas

| Área | Código |
|---|---|
| Suscripción | `subscriptionBilling.service.js`, `utils/workshopHierarchy.js` |
| Tarifas por sector | `utils/sectorFees.js`, `services/saleFee.service.js` |
| Páginas públicas | `GrupoEfisco.jsx`, `Landing.jsx`, `Tarifas.jsx`, `Demo.jsx` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-25 | Texto más claro en la solicitud de acceso |
| 2026-07-29 | Estados de cada negocio: en proceso, activo y suspendido |
| 2026-07-30 | El volumen del mes cuenta órdenes, no servicios |
| 2026-08-03 | Publicación de reportes financieros en PDF |
| 2026-08-05 | Tarifa por repuesto en Venta Directa |
| 2026-08-26 | Nuevo diseño de la página de reportes financieros |
| 2026-08-27 | Descarga de reportes con ícono de PDF |
| 2026-08-28 | Cambios en la administración interna de cuentas |
| 2026-09-01 | El panel interno muestra las órdenes totales de cada negocio |
| 2026-09-26 | El contador ve cotizaciones por sede |
| 2026-10-01 | Página pública Red de Confianza |
| 2026-10-09 | La puesta en marcha deja de exigir empleados |
| 2026-10-25 | Nueva página principal del Grupo EFISCO |
