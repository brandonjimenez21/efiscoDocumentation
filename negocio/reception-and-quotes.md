# Recepción y Cotizaciones

## Resumen Ejecutivo
- El ingreso de un cliente toma segundos: motivo y QR (o cédula); el cliente completa sus datos desde su celular.
- Antes de reparar se entrega una cotización con impuestos estimados, que el cliente aprueba o rechaza.
- El cliente puede consultar gratis su Puntaje EFISCO 1 DT, en escala de 50 a 250.
- La consulta del puntaje entre negocios está desactivada desde el 2026-11-06, mientras se aprueba un nuevo flujo de autorización.

Ver también: [Bahías y órdenes](./work-orders-and-bays.md) · [Inventario](./inventory-and-providers.md) · [Matriz del Puntaje](../puntaje/efisco-score-matriz-requisitos.md)

## Flujo general

```
Recepción  →  Cotización  →  Aprobación del cliente  →  Bahía  →  Factura
    └──────  "Solo revisión": se cobra el diagnóstico y termina  ──────┘
```

## 1. Recepción

### Formas de registrar un ingreso

| Modalidad | Cómo funciona |
|---|---|
| QR del cliente (por defecto, 2026-10-31) | Se anota el motivo; el cliente se identifica en su celular |
| Con cédula | Cédula y motivo obligatorios; nombre y WhatsApp opcionales (2026-08-09) |
| Cliente anónimo (2026-08-26) | Sin datos personales; se factura como Consumidor Final y no genera puntaje |

- **Validaciones:** cédula de 3 a 10 dígitos, nombre solo con letras, celular de 10 dígitos.
- **Autocompletado:** con la cédula, trae los datos del cliente y su último vehículo.
- **Enlace de registro:** se envía por WhatsApp o Telegram, o se muestra como QR. La pantalla detecta sola cuando el cliente lo completa.
- Un mismo chat de Telegram no puede vincularse a dos cédulas.

### Cuando es solo una revisión

| Decisión del cliente | Resultado |
|---|---|
| Se retira | "Generar Factura" cobra exactamente el valor acordado, sin margen adicional (2026-09-03) |
| Continúa con la reparación | "Cotizar": la revisión entra como un ítem y se factura junto con el trabajo, en una sola factura (2026-10-12) |

## 2. Registro Seguro por QR
Formulario público (`/cliente/registro/:workshopId/:intakeId`) que el cliente llena en su celular.

- El enlace vale **7 días** (2026-10-17; antes 30) y permite corregir datos sin duplicar la orden.
- Pide identificación, correo (obligatorio desde 2026-08-18), dirección, tipo de documento, tipo de persona y vehículo.
- Si la cédula ya existe en la red, exige que coincida la fecha de nacimiento, con límite de intentos.
- Antes de enviar, el cliente lee y acepta el tratamiento de datos (Ley 1581 de 2012). Se guarda versión, dirección IP y momento exacto, sin posibilidad de edición.
- **Recordar este celular** (2026-10-31): evita volver a escribir los datos. Se activa cuando el negocio atiende el ingreso y se puede borrar con "No soy yo".

### Cliente anónimo y QR por sector (2026-10-28)

| Sector | QR | Cliente anónimo |
|---|---|---|
| Taller | Ingreso del vehículo | Sí, en recepción y venta directa |
| Veterinaria | Dueño y mascota | Venta sin registro, de contado |
| Aseo | Enlace de recompra y QR del local | Sí, de contado |
| Alimentos y fruver | Pendiente a esa fecha | Pendiente a esa fecha |

## 3. Cotizaciones (`/cotizaciones`)
Presupuesto no vinculante: no descuenta inventario ni mueve caja. Existe desde 2026-09-09.

### Estados

| Estado | Editar | Acciones |
|---|---|---|
| Pendiente | Sí | Aprobar (con al menos un ítem) o rechazar |
| Aprobada | Sí | Enviar a Bahía o rechazar |
| Rechazada | No | Estado final |

El tablero muestra las últimas **24 horas** (2026-09-30). Nada se borra: la búsqueda y el historial incluyen todo, filtrable por sede para el contador. Un panel lateral resalta las aprobadas que aún no pasan a Bahía (2026-10-11).

### Armar la cotización

| Elemento | Regla |
|---|---|
| Ítems | Servicios y repuestos, con buscador y alta rápida sin salir del formulario |
| Precio de servicio | Sugerido = costo × (1 + margen), según vehículo y complejidad |
| Precio de repuesto | Misma tabla de márgenes que Inventario |
| Horas estimadas | Obligatorias; avisa si el trabajo no alcanza a terminar antes del cierre |
| Impuestos | Muestra subtotal, IVA estimado por línea y total |
| Retenciones | Solo si el cliente es Empresa en Régimen Ordinario o Gran Contribuyente; es un estimado |
| Ocultar IVA | Opción solo visual: el IVA se causa igual ([detalle](../finanzas/financial-engine-settlement.md)). Reemplazó la exención por cotización (2026-09-29) |
| Borrador | Se guarda solo si se cierra sin terminar |

**Sugerencia del historial (2026-10-12):** propone servicios, repuestos y tiempo a partir de cotizaciones aprobadas del mismo taller, por modelo, marca y falla reportada. Solo se aplica si la persona la acepta.

### Datos sincronizados con Bahía (2026-10-13)
Cliente y vehículo se mantienen iguales entre cotización, cola de espera y orden en ejecución. Los precios e ítems cotizados no se modifican.

- Gana el último cambio guardado.
- Un campo vacío nunca borra un dato.
- Una orden ya terminada no se modifica.

### Formato de placa

| Vehículo | Formato |
|---|---|
| Carro, camioneta, pick-up | `ABC123` |
| Moto | `ABC12D` |
| Bicicleta | Serial del marco, 4 a 60 caracteres |

## 4. Puntaje EFISCO 1 DT
El Puntaje mide comportamiento comercial de pago. **EFISCO no es una central de riesgo crediticio**: es un servicio de datos comerciales alternativos. Cálculo completo en la [Matriz del Puntaje](../puntaje/efisco-score-matriz-requisitos.md).

### Estado actual de las consultas

| Quién consulta | Estado |
|---|---|
| El titular, sobre su propio puntaje | Activo |
| Un negocio, sobre un cliente | **Desactivado** desde 2026-11-06: no consulta datos ni genera cobro |

Reglas del flujo de consulta entre negocios cuando está activo: motivo obligatorio, autorización previa del cliente, resultado visible 15 minutos, registro de auditoría y cobro de $100 COP solo si hay puntaje disponible.

### Escala y niveles

| Puntaje | Nivel | Color |
|---|---|---|
| 210 a 250 | Perfil Elite | Azul oscuro `#00428C` |
| 170 a 209 | Riesgo bajo | Azul `#0E6BB5` |
| 130 a 169 | Riesgo moderado | Morado `#6B2178` |
| 50 a 129 | Riesgo alto | Magenta `#C0267F` |

### Cómo se compone

| Pilar | Peso | Puntos máximos |
|---|---|---|
| Comportamiento de pago | 45% | 112,5 |
| Estabilidad | 30% | 75 |
| Fidelidad | 25% | 62,5 |

La suma se ajusta por mora y por la madurez del historial, y queda entre 50 y 250 (recalibración 2026-10-07).

| Regla | Valor |
|---|---|
| Ventana de comportamiento | Últimos 90 días; una deuda sin pagar cuenta siempre |
| Habilitación | 90 días en la red y al menos 3 movimientos |
| Sectores | Autos y motos, bicicletas, veterinaria, aseo y alimentos |
| Varios sectores | Se ponderan por volumen de facturación |
| Mora promedio mayor a 5 días | Recomendación roja, sin importar el puntaje |
| Congelamiento | Con 172 o más y 24 meses de antigüedad, por 6 meses |
| Datos de prueba | Nunca cuentan |

### Cupo de crédito sugerido
`Cupo = ticket promedio × multiplicador × tendencia`, limitado por el techo que defina el negocio.

| Puntaje | Multiplicador |
|---|---|
| Menor de 150 | 0 (solo contado) |
| 150 a 189 | 0,8 |
| 190 a 229 | 1,8 |
| 230 o más | 3,0 |

Tendencia ascendente: × 1,15. Estable: × 1,00. En deterioro o con búsqueda intensiva de crédito: × 0,70.

## 5. Acceso del cliente a su puntaje

| Canal | Cómo funciona |
|---|---|
| Web `/mi-puntaje` | Cédula y código de 6 dígitos al correo registrado; detalle por pilar y por negocio, con PDF |
| Telegram `/mipuntaje` | Resumen y PDF en chats ya vinculados (máximo un PDF cada 10 minutos) |
| Registro por QR | Ve su puntaje al completar sus datos |
| Web `/red-de-confianza` | Explica el puntaje a clientes y negocios (personas y empresas) |

Estas consultas no tienen costo. La página pública explica pilares y pesos, pero no los umbrales exactos, para evitar la manipulación del resultado.

## 6. Talleres de bicicletas (2026-10-03)

- Categorías: Ruta, Montaña (MTB), Urbana, E-Bike y Gravel. El serial del marco reemplaza la placa.
- Servicios sugeridos con tiempo estándar:

| Servicio | Minutos |
|---|---|
| Mantenimiento General | 90 |
| Purga de Frenos Hidráulicos | 45 |
| Mantenimiento de Suspensión | 120 |
| Alineación de Manillar y Cambios | 40 |

- El registro por QR toma unos 15 segundos: tipo, marca y referencia.
- Los talleres mixtos ven ambas familias; los de autos y motos no cambian.

## 7. Correcciones relevantes

| Fecha | Corrección |
|---|---|
| 2026-08-09 | Un chat de Telegram podía quedar vinculado a varias cédulas |
| 2026-09-11 | El precio sugerido de un repuesto difería entre Cotizaciones e Inventario |
| 2026-09-11 | El botón "Enviar a Bahía" reaparecía en cotizaciones ya enviadas |
| 2026-10-03 | El registro por QR no llegaba a enviarse |
| 2026-10-05 | Distintos canales daban fechas distintas de habilitación del puntaje |
| 2026-10-13 | Una placa desactualizada podía impedir iniciar la orden |

## Referencias técnicas

| Área | Código |
|---|---|
| Recepción | `Recepcion.jsx`, `quick_intakes.controller.js` |
| Registro por QR | `ClienteRegistro.jsx`, `clients.controller.js` |
| Cotizaciones | `Cotizaciones.jsx`, `quotes.controller.js`, `utils/quoteSuggestions.js` |
| Puntaje | `utils/scoringEngine.js`, `utils/riskConstants.js` |
| Mi Puntaje | `MiPuntaje.jsx`, `scorePortal.controller.js` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-19 | El puntaje deja de ser gratuito y exige autorización del cliente |
| 2026-07-29 | Datos completos del cliente para la contabilidad |
| 2026-08-10 | La cola de ingresos se adapta al tamaño de pantalla |
| 2026-08-13 | "Ver Puntaje" junto a las demás acciones del ingreso |
| 2026-08-22 | Facturación a Consumidor Final |
| 2026-08-27 | Cobro de revisiones con el mismo formato de Bahía |
| 2026-08-28 | Validación de placa en revisiones |
| 2026-08-31 | Sugerencia del último vehículo del cliente |
| 2026-09-10 | Mejoras de Cotizaciones en celular |
| 2026-09-12 | Límite de la columna Rechazadas, con búsqueda en todo el historial |
| 2026-09-15 | La columna Rechazadas pasa de 30 días a 24 horas |
| 2026-09-16 | Retenciones estimadas en la cotización |
| 2026-09-17 | Formato de placa según el tipo de vehículo |
| 2026-09-18 | Consulta de puntaje con motivo, visible 15 minutos |
| 2026-09-26 | El contador ve cotizaciones por sede |
| 2026-10-01 | Nombre "Puntaje EFISCO 1 DT" |
| 2026-10-02 | Datos de prueba fuera del puntaje |
| 2026-10-04 | Escala 50 a 250 y ventana de 3 meses |
| 2026-10-09 | El puntaje abierto permanece visible en Recepción |
| 2026-10-14 | Cotizaciones aprovecha el ancho de pantalla |
| 2026-10-25 | Información pública del puntaje de negocios |
| 2026-10-27 | Se suman los sectores veterinaria y aseo |
