# Arquitectura del Sistema

## Resumen Ejecutivo
- **Aplicación web** en React 19 con API en Node.js (Express 5) y base de datos PostgreSQL en Supabase.
- Cubre el ciclo completo: recepción → bahía → inventario → liquidación → contabilidad → factura al cliente.
- **Libro contable inmutable** e integraciones con facturación electrónica DIAN, pagos y mensajería.
- Comprobantes PDF en 0,4 a 0,7 s y arranque inicial de ~158 KB comprimidos.

Ver también: [README](../README.md) · [Seguridad](../SEGURIDAD.md) · [Pruebas y monitoreo](../ingenieria/testing-and-monitoring.md) · [Libro contable](../finanzas/ledger-and-accounting.md)

## 1. Mapa de componentes

```mermaid
graph LR
    subgraph Usuarios
        Neg(("Negocios afiliados<br/>talleres, veterinarias,<br/>aseo y distribuidoras"))
        Cli(("Clientes finales"))
    end

    subgraph Front ["Frontend - React 19, instalable como app"]
        App["Aplicación de gestión"]
        Pub["Páginas públicas<br/>registro por QR y Mi Puntaje"]
    end

    subgraph Core ["Backend - Express 5"]
        Auth["Autenticación y permisos por rol"]
        Ops["Operación<br/>recepción, servicios, ventas y pedidos"]
        Inv["Inventario y compras<br/>kardex, proveedores, lectura de facturas"]
        Fin["Finanzas<br/>liquidación, impuestos y contabilidad"]
        Score["Puntaje<br/>EFISCO Score y Score B2B"]
        Com["Comercial<br/>suscripciones y referidos"]
        Docs["Avisos y documentos<br/>mensajes y PDF"]
    end

    subgraph Data ["Persistencia - Supabase"]
        DB[("PostgreSQL<br/>datos aislados por negocio")]
        Ledger[["Libro contable inmutable"]]
    end

    subgraph Externos ["Servicios externos"]
        MSG["Mensajería<br/>WhatsApp, Telegram, correo"]
        Pay["Pasarelas de pago"]
        DIAN["Facturación electrónica DIAN"]
        Cal["Google Calendar"]
    end

    Neg --> App
    Cli --> Pub
    App & Pub --> Auth
    Auth --> Ops & Inv & Fin & Score & Com
    Ops --> Inv
    Ops --> Fin
    Inv --> Fin
    Fin -- "comportamiento de pago" --> Score
    Ops & Fin --> Docs
    Ops & Inv & Score & Com --> DB
    Fin --> Ledger
    Ledger --- DB
    Docs --> MSG
    Ops --> Cal
    Fin & Com --> Pay
    Fin --> DIAN
```

Todos los sectores comparten el mismo núcleo: cada negocio adapta la operación a su actividad (servicios en bahía, ventas de mostrador o pedidos de producción), pero el inventario, las finanzas, el libro contable y el puntaje funcionan igual para todos.

## 2. Ciclo de una orden de trabajo

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant R as Recepción
    participant B as Bahía
    participant I as Inventario
    participant F as Finanzas

    C->>R: Ingresa el vehículo
    R->>C: QR de Registro Seguro EFISCO
    R->>B: Se convierte en orden de trabajo
    Note over B: Se asigna la gama (Básico / Premium)
    loop Durante el servicio
        B->>I: Pide repuesto
        I-->>B: Entrega y descuenta stock
    end
    B->>C: Aviso de valor estimado
    B->>F: Finaliza y liquida
    F->>F: Calcula impuestos y márgenes
    F->>F: Cierra la orden y registra el libro contable
    F->>C: Vehículo listo y factura digital
```

**Notificaciones en cascada:** si falla WhatsApp se usa Telegram, y si ambos fallan, correo.

- WhatsApp está desactivado en producción desde 2026-08-18; en la práctica opera Telegram → correo.
- Desde 2026-10-10, los comprobantes de venta y de pago de cuota se envían **siempre** por correo.
- Desde 2026-08-09, el QR es el camino principal de registro en Recepción.

## 3. Stack tecnológico

| Capa | Tecnología | Para qué |
|---|---|---|
| Interfaz | React 19 + Vite | Aplicación de una sola página |
| Estilos | Tailwind CSS 4 | Sistema de diseño |
| Estado | Zustand | Estado de la aplicación |
| Backend | Node.js (ESM) + Express 5 | API REST |
| Base de datos | Supabase (PostgreSQL) | Persistencia, con aislamiento por negocio |
| PDF | WeasyPrint, con Chromium (Puppeteer) de respaldo | Comprobantes y reportes |
| OCR | AWS Textract | Lectura de facturas de proveedores |
| Mensajería | Meta WhatsApp Cloud API, Telegram, Resend | Avisos y documentos |
| Facturación electrónica | Dataico | Emisión DIAN, sin bloquear la operación |
| Pagos | Bold y Addi (ventas del negocio), Mercado Pago (suscripción a EFISCO) | Cobros. Ver [cómo se registran](../negocio/work-orders-and-bays.md#6-liquidación-y-facturación) |
| Excel | `exceljs` | Libro Mayor `.xlsx` para el contador |
| Calendario | Google Calendar API | Órdenes en el calendario de cada persona |
| App instalable | PWA | Se instala desde el celular |

## 4. Decisiones técnicas clave

### Datos y contabilidad

| Decisión | Por qué |
|---|---|
| El libro contable solo admite agregar movimientos | Trazabilidad completa y auditable |
| El consecutivo de cada comprobante se asigna al ocurrir el evento (2026-07-28), dentro de la misma transacción (2026-07-29) | Un número que un sistema contable externo usa como referencia no puede cambiar entre exportaciones |
| Se aplica la partida doble estándar (2026-07-28) | Los datos deben cuadrar también al importarlos a Siigo o Alegra |
| Los saldos son acumulados; los ingresos y egresos, del período | Evita que dos pantallas muestren saldos distintos |
| La orden se cierra antes de escribir el libro | Un reintento nunca duplica dinero |
| Lo que se puede calcular en el momento no se guarda (2026-08-01) | No puede desincronizarse |

### Consistencia del producto

| Decisión | Por qué |
|---|---|
| Las vistas previas usan las mismas fórmulas que el motor del servidor | El cajero ve exactamente lo que se va a liquidar |
| Un solo generador de PDF en el servidor (2026-08-27) | El cliente recibe el mismo documento al descargarlo o por mensaje |
| Las fechas se calculan en hora de Colombia, con una prueba automática que lo vigila (2026-10-25 y 26) | Evita que lo ocurrido de noche quede fechado al día siguiente |
| Los errores se muestran en español claro, sin detalles de la base de datos | El usuario entiende qué pasó |
| Las acciones destructivas se bloquean mientras se procesan (2026-10-02) | Un doble clic no ejecuta dos veces |

### Valores que cambian por ley
Los topes de retención en UVT son configurables y el panel del contador avisa que deben verificarse: tras el Decreto 572/2025 cambiaron varias veces en menos de 60 días (mayo a julio de 2026). Valores por defecto: 10 UVT (compras) y 2 UVT (servicios).

## 5. Inventario y Kardex inmutable

Cada movimiento físico tiene su reflejo contable.

```mermaid
graph LR
    subgraph Entrada
        Purchase[Compra a proveedor] --> OCR_P[OCR de la factura]
        OCR_P --> Verify{Verificación humana}
        Verify --> Up[Actualiza stock]
        Import[Importación Excel/CSV] --> Up
    end
    subgraph Registro
        Up --> Master[(Inventario)]
        Up --> Kardex[[Kardex inmutable]]
        Master --> Alerts{Stock bajo el mínimo}
    end
    subgraph Salida
        WO[Orden de trabajo] --> Item[Agrega repuesto]
        Item --> Pricing["Margen por Gama × Complejidad"]
        Pricing --> Down[Descuenta stock]
        Down --> Kardex
    end
    Alerts --> Notify[Alerta de stock bajo]
```

- El OCR **nunca** escribe directo: siempre pasa por revisión de una persona.
- El margen de repuestos sale de una tabla fija por Gama × Complejidad, no de inteligencia artificial.

Detalle en [Inventario y proveedores](../negocio/inventory-and-providers.md).

## 6. Rendimiento

### Generación de PDF

| Fecha | Cambio | Resultado |
|---|---|---|
| 2026-09-27 | Chromium se cierra tras 2 minutos sin uso y genera un PDF a la vez | Resolvió reinicios por memoria en un servidor de 512 MB (con Chromium abierto se usaban ~330 a 400 MB; Node solo, ~120 MB) |
| 2026-11-18 | WeasyPrint pasa a ser el motor principal (~90 MB, siempre activo) | De 2 a 5 s por PDF a **0,4 a 0,7 s** |

Si WeasyPrint falla, el documento se genera con Chromium.

### Auditoría del 2026-09-19

| Área | Mejora | Medición |
|---|---|---|
| Autenticación | De 2 consultas en serie a consultas en paralelo o una sola, con los mismos controles | |
| Base de datos | Índices nuevos en las tablas principales | |
| Dashboard | Los totales se calculan en la base de datos | Corrige un truncamiento a 1.000 registros |
| Carga inicial | Carga diferida de páginas públicas y librerías separadas | ~158 KB comprimidos (antes ~175 KB); el código propio quedó en 32 KB |
| Ruta crítica | El Dashboard se descarga mientras se valida la sesión | Empieza a los ~320 ms (antes ~1.070 ms) |
| Datos del Dashboard | | Mediana ~1.440 ms (1.211 a 1.863 ms) frente a ~1.900 ms |
| Percepción | Esqueletos de carga y transiciones de 120 ms | |

Cifras orientativas: 4 muestras en escritorio, sin medición en móvil ni en redes lentas.

### Precarga de pantallas (2026-08-14)
La pantalla siguiente se descarga antes del clic (al pasar el cursor, al tocar o en tiempos muertos). Se desactiva en redes 3G o inferiores y con ahorro de datos activo.

## 7. Diseño y experiencia de uso

**Sistema de diseño propio** (2026-10-16, rediseño visual 2026-10-22), con componentes compartidos para botones, encabezados, tarjetas, tablas, estados vacíos y ventanas emergentes.

| Estándar | Regla |
|---|---|
| Pantalla mínima | 320 px sin desplazamiento horizontal |
| Botones en celular | Área táctil de 44 px |
| Accesibilidad | Respeta «reducir movimiento»; las ventanas se cierran con Esc y manejan el foco |
| Rendimiento visual | Sin desenfoques costosos en las páginas públicas (bajaban la animación de ~95 a ~60 cuadros por segundo) |
| Atajos | Paleta de comandos con Cmd/Ctrl+K, filtrada por rol |

**Identidad por sector** (2026-10-27): misma línea corporativa; cada sector se distingue por su color de acento (talleres azul, veterinaria verde azulado, aseo violeta) y una insignia.

**Presentación pública**
- La página del Grupo EFISCO se rediseñó el 2026-11-01; sus imágenes pasaron de 62 MB a ~1,6 MB.
- Mapa del sitio para buscadores: <https://efisco.co/sitemap.xml> (17 direcciones al 2026-10-24).
- Videos de demostración producidos con [HyperFrames](https://github.com/heygen-com/hyperframes).

## 8. Mapa de pantallas

### Públicas

| Ruta | Contenido |
|---|---|
| `/` | Grupo EFISCO |
| `/talleres`, `/veterinaria`, `/aseo`, `/distribuidores` | Página de cada sector |
| `/demo`, `/tarifas` | Demostración y precios de talleres (los demás sectores tienen las suyas) |
| `/login` y `/<sector>/login` | Ingreso y solicitud de acceso |
| `/distribuidor` | Portal de distribuidoras (requiere sesión) |
| `/red-de-confianza`, `/mi-puntaje` | Información del puntaje y consulta propia |
| `/actualizar-autorizacion` | Renovación de la autorización de datos |
| `/privacidad`, `/terminos`, `/politica-cookies` | Textos legales |

### Con sesión

| Ruta | Módulo | Quién accede |
|---|---|---|
| `/dashboard` | Inicio | Todos |
| `/recepcion`, `/cotizaciones` | Ingreso y cotizaciones | Dueño, administrador; mecánico si se habilita |
| `/bahia`, `/inventario`, `/proveedores` | Operación | Todos |
| `/ordenes` | Historial, devoluciones y ajustes | Todos |
| `/finanzas`, `/flujo-caja` | Finanzas y caja | Dueño; contador en solo lectura |
| `/equilibrio`, `/cobros` | Punto de equilibrio y cartera de clientes | Dueño |
| `/pagos-por-verificar` | Reclamos de pagos | Dueño, administrador; contador solo consulta |
| `/contador` | Panel fiscal | Contador |
| `/mi-perfil` | Perfil, métricas y calendario | Administrador, mecánico, contador |
| `/config` | Configuración | Dueño; administrador con permiso, solo catálogo |
| `/seguridad`, `/referidos`, `/soporte` | Segundo factor, referidos y ayuda | Todos |
| `/ventas`, `/mascotas`, `/perfil-tributario` | Veterinaria | Cuentas de veterinaria |
| `/produccion`, `/pedidos` | Producción y pedidos | Cuentas de aseo |

EFISCO opera además un panel administrativo interno, con autenticación independiente.

## Documentos relacionados

| Tema | Documento |
|---|---|
| Recepción, cotizaciones y puntaje | [reception-and-quotes.md](../negocio/reception-and-quotes.md) |
| Órdenes y bahías | [work-orders-and-bays.md](../negocio/work-orders-and-bays.md) |
| Configuración y tarificación | [workshop-config-and-pricing.md](../negocio/workshop-config-and-pricing.md) |
| Reclamos de pago | [payment-disputes.md](../negocio/payment-disputes.md) |
| Motor financiero | [financial-engine-settlement.md](../finanzas/financial-engine-settlement.md) |
| Tableros financieros | [workshop-finance-dashboards.md](../finanzas/workshop-finance-dashboards.md) |
| Precios y crecimiento | [growth-and-subscription-billing.md](../comercial/growth-and-subscription-billing.md) |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-25 | El titular de la portada deja de mover el contenido al rotar |
| 2026-07-27 | Google Calendar: cada persona conecta su propio calendario |
| 2026-08-03 | Mapa del sitio y ajustes de la vista móvil |
| 2026-08-24 | Un administrador con permiso puede gestionar el catálogo |
| 2026-08-28 | Auditoría de botones táctiles en celular |
| 2026-09-01 | El botón de correo de Soporte abre Gmail directamente |
| 2026-09-03 | Correcciones de vista a 320 px y de impresión en blanco |
| 2026-09-09 | Nace el módulo de Cotizaciones |
| 2026-09-13 | El historial muestra el monto liquidado |
| 2026-09-28 | El contador consulta finanzas y caja en solo lectura |
| 2026-10-05 | Ancho uniforme en las páginas públicas |
| 2026-10-07 | Reclamos de pago y segundo factor de autenticación |
| 2026-10-15 | Auditoría que dio origen al sistema de diseño |
| 2026-10-17 | Ancho de página unificado en la aplicación |
| 2026-10-26 | Segunda revisión de fechas en hora de Colombia |
| 2026-10-28 | Ingreso propio para cada sector |
| 2026-11-08 | Revisión de la interfaz a 320 px |
