# EFISCO: documentación técnica y de negocio

## Resumen Ejecutivo
- **EFISCO** es un ERP en la nube para talleres mecánicos y de bicicletas en Colombia, que también atiende otros sectores.
- Une operación, inventario, impuestos colombianos y contabilidad de partida doble.
- Incluye el **EFISCO Score**, un puntaje de comportamiento comercial de 50 a 250.
- Respaldado por más de 1.700 pruebas automáticas en más de 220 suites.

## Qué hace

| Área | Capacidades |
|---|---|
| Operación | Recepción, cotizaciones, órdenes de trabajo en bahía |
| Inventario | Costo promedio, kardex, proveedores, lectura de facturas |
| Impuestos y contabilidad | IVA, retenciones, GMF, flujo de caja con partida doble, factura electrónica DIAN |
| Puntaje | Comportamiento comercial de clientes y talleres, con portal para distribuidoras (las consultas entre negocios están desactivadas desde el 2026-11-06) |

## Documentos

| Si quiere saber... | Lea |
|---|---|
| Cómo está construido | [Arquitectura](./arquitectura/architecture-overview.md) |
| Cómo opera un negocio | [Recepción y cotizaciones](./negocio/reception-and-quotes.md) · [Órdenes y bahías](./negocio/work-orders-and-bays.md) · [Inventario y proveedores](./negocio/inventory-and-providers.md) · [Configuración y precios](./negocio/workshop-config-and-pricing.md) · [Reclamos de pago](./negocio/payment-disputes.md) |
| Cómo funciona el puntaje | [EFISCO Score](./puntaje/efisco-score-matriz-requisitos.md) · [Score B2B](./puntaje/b2b-score.md) · [Portal de distribuidoras](./puntaje/b2b-distributor-portal.md) |
| Cómo se manejan el dinero y los impuestos | [Motor financiero](./finanzas/financial-engine-settlement.md) · [Libro contable](./finanzas/ledger-and-accounting.md) · [Notas y devoluciones](./finanzas/adjustments-and-accounting-notes.md) · [Reservas de impuestos](./finanzas/tax-reserves-and-liquidation.md) · [Tableros](./finanzas/workshop-finance-dashboards.md) |
| Cuánto cuesta | [Modelo comercial y precios](./comercial/growth-and-subscription-billing.md) |
| Cómo se asegura la calidad | [Pruebas y monitoreo](./ingenieria/testing-and-monitoring.md) |
| Cómo se protegen los datos | [Seguridad](./SEGURIDAD.md) |

## Para empezar

- **[Motor financiero](./finanzas/financial-engine-settlement.md):** liquida servicios y compras con IVA, Retefuente, ReteIVA, ReteICA y GMF 4x1000, con partida doble verificada.
- **[EFISCO Score](./puntaje/efisco-score-matriz-requisitos.md):** ventana móvil de 90 días con pilares de pago, estabilidad y fidelidad.
- **[Score B2B](./puntaje/b2b-score.md):** riesgo comercial del taller para almacenes de repuestos.
- **[Notas contables](./finanzas/adjustments-and-accounting-notes.md):** devoluciones, ajustes a ventas y bolsas de gasto.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, Zustand |
| Backend | Node.js (ESM), Express 5 |
| Datos | Supabase (PostgreSQL) con seguridad a nivel de fila |
| Documentos | WeasyPrint y Puppeteer (PDF), AWS Textract (OCR de facturas) |
| Integraciones | WhatsApp (Meta Cloud API), Telegram, Resend (correo), Dataico (facturación electrónica DIAN), Google Calendar |
| Calidad | Jest, GitHub Actions |

## Sobre esta documentación
Es la versión pública de la documentación interna. Se omiten a propósito la configuración de infraestructura, las rutas de administración y el detalle operativo de seguridad. El código vive en repositorios privados.

## Autor
Brandon Jiménez ([@brandonjimenez21](https://github.com/brandonjimenez21)).
