# Bahías, Órdenes de Trabajo y Personal

## Resumen Ejecutivo
- Tablero visual que sigue cada vehículo desde la espera hasta la factura, actualizado solo cada 20 segundos.
- Cada servicio tiene su mecánico, y la comisión sale exactamente de lo que cada uno hizo.
- Al liquidar calcula impuestos, emite la factura electrónica y envía el comprobante al cliente.
- Incluye historial, perfil de empleado, permisos por rol y sincronización con Google Calendar.

Ver también: [Recepción y Cotizaciones](./reception-and-quotes.md) · [Inventario](./inventory-and-providers.md) · [Configuración del taller](./workshop-config-and-pricing.md) · [Motor Financiero](../finanzas/financial-engine-settlement.md)

## 1. Tablero de Bahía

| Columna | Contenido |
|---|---|
| Por Hacer | Ingresos esperando orden, con la placa destacada |
| Pausado | Órdenes detenidas |
| Ejecución | Órdenes en trabajo, con cronómetro |
| Finalizado | Listas para facturar |

- Estados de una orden: `pending → ejecucion → ready_to_invoice → completed`.
- Al crearla pasa directo a Ejecución (2026-09-18).
- Una orden finalizada no se puede editar ni eliminar; su acción principal es "Generar Factura".
- Se puede finalizar sin repuestos (servicios de solo mano de obra), con confirmación.
- Dueño y administrador ven una barra de avance por vehículo.

## 2. Crear una orden

### Datos precargados

| Fuente (por prioridad) | Qué trae |
|---|---|
| Cotización aprobada | Cliente, vehículo, servicios, complejidad y horas |
| Registro del cliente por QR | Datos del cliente y del vehículo que falten |
| Visita anterior | Dirección y ciudad; el vehículo se sugiere y requiere confirmación |

Los repuestos cotizados se sugieren aparte, con precio y stock actuales.

### Reglas del formulario

| Elemento | Regla |
|---|---|
| Placa | Obligatoria, con formato según el vehículo |
| Foto de "antes" | Obligatoria en órdenes nuevas; las de "después" son libres |
| Mecánico | Al menos uno por servicio |
| Fecha de entrega | Futura y dentro del horario del taller |
| Fecha sugerida | Se calcula con las horas cotizadas; si no caben hoy, ofrece "aprovechar hoy" o "todo para mañana" |
| Herramientas usadas | Opcional; no permite reservar una sin unidades libres |
| Borrador | Se guarda solo, incluida la foto |

Sin salir del formulario, el dueño (o un administrador autorizado) puede crear mecánicos y servicios; los repuestos nuevos también se crean ahí.

### Cliente anónimo
Si el cliente no da sus datos, se factura como **Consumidor Final** con el número `222222222222`, según el Oficio 900223 de 2022 de la DIAN. Fuentes: [Gerencie.com](https://www.gerencie.com/nit-222222222222-en-la-facturacion-electronica.html) · [Normograma DIAN](https://normograma.dian.gov.co/dian/compilacion/docs/oficio_dian_900223_2022.htm) · [CIJUF](https://cijuf.org.co/normatividad/oficio/2022/oficio-43900223.html).

## 3. Mecánicos y comisiones

| Regla | Detalle |
|---|---|
| Asignación | Por línea de servicio (2026-09-18) |
| Varios mecánicos (2026-09-29) | La mano de obra del servicio se divide en partes iguales |
| Base de comisión | Suma de la mano de obra de sus servicios; **no** incluye margen de repuestos |
| Fuente del cálculo (2026-09-28) | El libro contable, incluyendo reversas por rebajas y devoluciones |
| Empleado a sueldo fijo | Ve su desglose con comisión $0 |
| Tarifa por hora sugerida | La fijada por el dueño; si no hay, sueldo mensual ÷ 30 ÷ 8 |
| Mecánico solo por comisión | Promedio de los mecánicos con sueldo de la orden; si no hay, salario mínimo más prestaciones ($2.860.000 al mes) |

**"Unirme":** cualquier empleado, excepto el contador, puede apuntarse a un trabajo en espera. Ninguna orden asigna un mecánico automáticamente.

## 4. Permisos por rol

| Acción | Dueño | Admin | Mecánico | Mecánico restringido |
|---|---|---|---|---|
| Editar precios y mano de obra | Sí | Sí | No | No |
| Reasignar mecánicos | Sí | Sí | No | No |
| Crear mecánicos y servicios | Sí | Con permiso | No | No |

- El **mecánico restringido** (marcado por el dueño, uno por uno) además no ve datos del cliente ni montos ajenos, y no puede finalizar ni facturar órdenes.
- Un administrador puede activar el **Modo Mecánico** para asignarse trabajos sin perder permisos.
- Un mecánico puede agregar un servicio nuevo a la orden, que nace en $0 hasta que se le ponga precio.
- El contador no puede asignarse a órdenes.

## 5. Repuestos en la orden

- Cada consumo queda en el [historial de inventario](./inventory-and-providers.md), con su IVA.
- Se puede anotar proveedor, lado y posición. El proveedor es informativo: el inventario no maneja lotes en este caso.
- Lo agregado en Bahía (repuestos y servicios) aparece en la cotización en unos 18 segundos, con el nuevo total.
- Lo que ya estaba cotizado no se cobra dos veces.

## 6. Liquidación y facturación

| Función | Detalle |
|---|---|
| Vista previa | Mismo cálculo que el servidor: IVA, retenciones y comisiones |
| Pago | Contado o crédito en 2, 3 o 4 cuotas; la última absorbe el redondeo |
| Descuento por regateo | En pesos, antes de impuestos |
| Pasarelas Bold y Addi | **Registro informativo:** el cobro se hace fuera de EFISCO; se simula la comisión y su IVA |
| Retenciones | Si el cliente es agente retenedor y se supera el [umbral en UVT](../finanzas/financial-engine-settlement.md) |
| Órdenes cotizadas y revisiones | No suman margen adicional al precio acordado |
| IVA oculto | Opción solo visual; el IVA se causa igual |
| Factura electrónica | Vía Dataico ante la DIAN, con un ítem por servicio y por repuesto; guarda CUFE y PDF |

## 7. Comunicación con el cliente

| Momento | Mensaje |
|---|---|
| Trabajo terminado | Valor tentativo (antes de margen, IVA y descuento) |
| Aviso manual | Botón que abre WhatsApp con el detalle de servicios, repuestos y total |
| Liquidación | Comprobante de venta en PDF |
| Pago de cuota | Comprobante de pago |

El envío intenta WhatsApp, luego Telegram y luego correo, e informa al cajero por cuál llegó. Requiere el consentimiento de datos del cliente. El comprobante incluye logo y plantilla del taller, detalle, kilometraje y fotos de antes y después.

## 8. Historial (`/ordenes`)

- Dos pestañas: **Órdenes** y **Cotizaciones**, con el mismo buscador y rango de fechas.
- Calendario mensual con el número de órdenes por día (se puede ocultar).
- Ficha de servicio: identificador, cliente, mecánico por servicio, repuestos, herramientas, fotos y factura liquidada.
- Filtro por contado o crédito y total facturado (en órdenes liquidadas desde el 2026-09-13).
- Disponible para el contador.

## 9. Mi Perfil (`/mi-perfil`)

| Bloque | Contenido |
|---|---|
| Actividad del mes | Órdenes, ingresos de mano de obra, horas y comisión |
| Compensación | Tipo de pago y sueldo (solo lectura) |
| Google Calendar | Conectar o desconectar |
| PIN de bloqueo | 4 dígitos, personal y opcional; desbloquea solo la propia sesión |
| Seguridad | Contraseña y segundo factor (2FA) |
| Modo Mecánico | Solo administradores |

Al despedir a un empleado se liberan sus credenciales y se desconecta su calendario; sus datos históricos se conservan.

## 10. Google Calendar

- Cada persona conecta su propia cuenta. El dueño decide qué mecánicos sincronizan.
- Crear, editar, finalizar o eliminar una orden actualiza el evento.
- El evento muestra vehículo, placa, estado, servicios, teléfono y horario.
- Un fallo de Google nunca bloquea la operación; una conexión inválida se borra para poder reconectar.
- Limitaciones: esta integración se verifica manualmente (sin pruebas automáticas), y apagar la sincronización no borra eventos ya creados.

## 11. Talleres de bicicletas (2026-10-03)

- Serial del marco (4 a 60 caracteres) en lugar de placa.
- Foto del estado de recibo, útil para registrar rayones en marcos de carbono.
- Nivel Premium sugerido para E-Bike, gama alta o complejidad alta.
- Meta de tiempo según el servicio; 60 minutos si no hay dato.

## 12. Correcciones relevantes

| Fecha | Corrección |
|---|---|
| 2026-07-23 | Una orden sin repuestos no se podía finalizar |
| 2026-07-31 | Formato de placa de moto: `ABC12D` |
| 2026-09-11 | Una orden nacida de cotización cobraba el margen dos veces |
| 2026-09-15 | El registro por QR podía ocultar la cotización aprobada |
| 2026-09-18 | La comisión de mano de obra quedaba casi en $0 en órdenes cotizadas |
| 2026-09-21 | El comprobante enviado no incluía las fotos |

## Referencias técnicas

| Área | Código |
|---|---|
| Tablero | `Bahia.jsx`, `workOrders.controller.js` |
| Liquidación | `ModalLiquidacion.jsx`, `billing.controller.js`, `utils/financialEngine.js` |
| Comisiones | `utils/serviceMechanics.js`, `mechanics.controller.js` |
| Comprobante | `saleReceiptTemplate.js`, `saleReceiptRenderer.service.js` |
| Pruebas | `backend/tests/workOrders/`, `backend/tests/billing/`, `backend/tests/mechanics/` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-19 | Validación de los estados de una orden |
| 2026-07-25 | Crear mecánicos o servicios sin salir de la orden |
| 2026-07-26 | Esa creación rápida iguala a la de Configuración |
| 2026-07-27 | Tablero de 4 columnas |
| 2026-07-29 | Datos completos del cliente para la contabilidad |
| 2026-08-01 | Registro de herramientas usadas |
| 2026-08-09 | Las órdenes nuevas quedan en espera |
| 2026-08-16 | Descuento negociado |
| 2026-08-18 | La liquidación informa si el comprobante se envió |
| 2026-08-22 | Facturación a Consumidor Final |
| 2026-08-23 | Creación rápida delegable a un administrador |
| 2026-08-26 | Fotos del vehículo antes y después |
| 2026-08-27 | Ingreso sin datos del cliente desde Bahía |
| 2026-08-28 | Kilometraje y fotos en el comprobante |
| 2026-09-03 | Corrección al editar la mano de obra |
| 2026-09-05 | Se aclara que Bold y Addi son un registro informativo |
| 2026-09-07 | Placa destacada en trabajos por hacer |
| 2026-09-08 | Bahía se actualiza sola cada 20 segundos |
| 2026-09-09 | La orden se precarga desde una cotización aprobada |
| 2026-09-10 | Retiro de los kits por servicio |
| 2026-09-12 | IVA desglosado de lo agregado en Bahía |
| 2026-09-17 | El mismo desglose para los servicios agregados |
| 2026-09-23 | Corrección de las métricas en celular |
| 2026-10-09 | El segundo factor se configura desde Ajustes o Mi Perfil |
