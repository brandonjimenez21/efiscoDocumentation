# Portal de Distribuidoras EFISCO B2B

## Resumen Ejecutivo
- Portal para que distribuidoras evalúen el riesgo de un taller, le despachen mercancía y controlen su cartera.
- La compra confirmada por el taller entra sola a su inventario y contabilidad, con partida doble.
- Las consultas de crédito entre negocios están **desactivadas desde el 2026-11-06**, mientras se aprueba un nuevo flujo de autorización.
- Disponible desde el 2026-10-08; incluye mayoristas y minoristas, roles de equipo, despachos parciales y conciliación.

Motor de puntaje: [Score B2B](./b2b-score.md).

## 1. Quién es quién

| Actor | Cuenta | Condición |
|---|---|---|
| **Distribuidora** (mayorista o minorista) | Cuenta propia, con correo y contraseña independientes | La aprueba un administrador de EFISCO y firma el contrato B2B |
| **Taller** | Su cuenta habitual | Aparece en el directorio solo si firmó el contrato 1.1.0 o superior |

- Las cuentas de prueba y las reales no se ven entre sí.
- El directorio excluye sucursales, talleres inactivos y talleres sin NIT.

## 2. Alta y acceso

### Solicitud de acceso (2026-10-09)
- Formulario público en `/distribuidor`. No crea la cuenta: queda pendiente hasta que un administrador la aprueba o la rechaza con motivo.
- Protecciones: límite de solicitudes por IP, trampa antibots y autorización de datos obligatoria.
- Si el NIT o correo ya existe, responde igual que un envío exitoso (no revela quién está en la red).
- Página informativa pública en `/distribuidores` (2026-10-22), que explica el funcionamiento y las reglas de transparencia sin publicar tarifas ni límites.

### Contraseñas (2026-10-09)

| Caso | Enlace por correo |
|---|---|
| Cuenta nueva | Crear contraseña: 72 horas, un solo uso |
| Olvido | Restablecer: 30 minutos, un solo uso. Respuesta siempre genérica |

El enlace deja de servir al cambiar la contraseña y no funciona como sesión. Límite: 8 restablecimientos por IP cada 15 minutos.

### Tipos de distribuidora

| | Mayorista | Minorista |
|---|---|---|
| Pantalla inicial | Despachos y cartera | Directorio de la red |
| Numeración automática de ventas (`VD-000001`) | No | Sí (si no escribe su propio número) |
| Inventario propio | Sí (desde 2026-11-16) | Sí (desde 2026-10-18) |
| Ve en el directorio | Talleres, mayoristas y minoristas | Talleres y otros minoristas |

Ambos comparten la barra de pestañas: Directorio, Despachos o Ventas, Perfil tributario y Mi cuenta (2026-10-17).

## 3. Consulta de crédito de un taller

> **Estado:** desactivada desde el 2026-11-06 (también la evaluación entre distribuidoras). Mientras tanto no se consultan datos ni se generan cobros. Cada negocio sigue viendo su propio puntaje. Los controles siguientes describen el flujo diseñado.

| Paso | Control |
|---|---|
| 1. Acceso | Sesión activa y contrato vigente firmado |
| 2. Límite | Límite de consultas por minuto; si se supera, bloqueo temporal y alerta de patrón sospechoso. Cuentan también los intentos fallidos |
| 3. Identidad | Hay que digitar el NIT o el teléfono del taller. El directorio no muestra puntajes |
| 4. Registro | Se guarda en un registro inmutable **antes** de mostrar el resultado (código `LOG-AAAAMMDD-#####`, hora de Colombia) |
| 5. Aviso | El taller recibe un mensaje (WhatsApp, Telegram o correo) con enlace para reportar la consulta |
| 6. Vigencia | El resultado se puede ver 20 minutos; después se bloquea |

**Qué ve la distribuidora:** solo indicadores agregados (riesgo, pilares y cartera con otras distribuidoras bajo alias). **Nunca** clientes finales, placas, márgenes ni tarifas.

**Qué ve el taller** (`/score-b2b`): lo mismo, más quién lo consultó y un botón **Reportar**.

No hay un tope de consultas por día o mes; el control es el freno antirráfaga.

## 4. Compras de la red

| Paso | Qué ocurre |
|---|---|
| 1. Despacho | La distribuidora envía la factura. Totales recalculados, sin duplicados por número. Nada se contabiliza todavía |
| 2. Confirmación | El dueño o administrador del taller confirma en Proveedores > Compras de la red |
| 3. Registro | Se crea o reutiliza el proveedor y los productos, y se contabiliza la compra |
| 4. Pago | Contado (banco, Nequi, Daviplata o caja menor, con GMF 4x1000 opcional) o crédito (genera cuenta por pagar) |

- Una confirmación no puede ejecutarse dos veces. Si falla a mitad, queda en revisión en lugar de reintentarse.
- **Objeción de cartera:** el taller puede objetar; durante máximo 3 días hábiles no cuenta como mora (sí como deuda).

### Contabilidad de la compra

| Concepto | Cuenta PUC | Lado |
|---|---|---|
| Inventario / repuestos (base) | 1435 | Débito |
| IVA descontable | 240820 | Débito |
| Retención en la fuente | 236540 | Crédito |
| ReteICA | 236802 | Crédito |
| ReteIVA | 236702 | Crédito |
| Cuenta por pagar / Bancos / Caja | 220505 / 111005 / 110505 | Crédito |
| GMF 4x1000 | 5305 | Débito |

**Ejemplo:** 8 unidades a $50.000 = $400.000 + IVA $76.000. Débito inventario $400.000 e IVA $76.000; crédito cuenta por pagar $476.000.

**Diferencias con la compra manual:**

| Tema | Compra de la red | Compra manual |
|---|---|---|
| Cuenta por defecto | 1435 (inventario) | 5145 (gasto) |
| Costo del producto | Promedio ponderado | Última compra |
| Crédito | Permite 1 cuota a N días | Exige 2 o más |

A un Gran Contribuyente no se le practican retenciones, y las compras por debajo de 10 UVT tampoco las generan. Con una distribuidora de régimen ordinario y una compra de $1.700.000, la retención en la fuente es $42.500 más ReteICA.

## 5. Perfil tributario y retenciones (2026-10-09)

La distribuidora configura régimen, responsabilidad de IVA, autorretención, declarante e ICA. Cada despacho muestra subtotal, IVA, retenciones y **neto por cobrar**, con el motivo cuando una retención no aplica.

Tarifas precargadas según el régimen (editables, 2026-10-18):

| Régimen | Retefuente | ReteIVA | ReteICA (por mil) |
|---|---|---|---|
| Persona natural | 3.5% | 15% | 9.66 |
| Ordinario | 2.5% | 15% | 9.66 |
| Simple | 0% | 15% | 0 |
| Gran contribuyente (y autorretenedor) | 0% | 0% | 0 |

## 6. Escaneo de facturas con OCR (2026-10-18 y 2026-10-20)

La distribuidora sube una foto (hasta 5 MB, 20 escaneos por hora) y el sistema llena el despacho con AWS Textract. **Siempre se revisa antes de enviar.**

| Dato | Cómo se obtiene |
|---|---|
| Número e ítems | Lectura de la factura |
| Taller destinatario | Por el NIT impreso |
| Medida y número | Del nombre ("Aceite 1 L" → 1 litro). Sin medida, quedan vacíos |
| Referencia | Código de producto impreso, en campo propio |
| Categoría | Por palabras clave (10 categorías); si ninguna encaja, crea una |
| Unidad | Kit, Par o Unidad |
| IVA incluido | Se detecta y no se suma dos veces (tarifas 19%, 5% o 0%) |
| Descuentos | Van a un campo "Descuento total" antes de IVA |
| Retenciones impresas | Se muestran junto a las calculadas; manda el cálculo de EFISCO |

**Limitaciones:** los PDF se adjuntan pero no se leen; descuentos y retenciones se reconocen por su rótulo; en algunos formatos el aviso de diferencia de total puede ser engañoso.

## 7. Facturas previas y sedes

- **Proveedor que se une a la red (2026-10-18):** si un taller ya tenía facturas de ese NIT, puede enlazarlas (a crédito o de contado) o indicar que no es la misma empresa. No se vuelven a contabilizar y nunca se importan sin confirmación.
- **Despacho a una sede (2026-10-19):** la distribuidora elige la sucursal que recibe. Inventario y deuda quedan en esa sede; la mora cuenta para el puntaje de todo el grupo.

## 8. Inventario y comprobantes de la distribuidora

- Los productos de cada despacho entran solos al catálogo; la distribuidora ajusta cantidades.
- El stock se descuenta al despachar (nunca baja de 0; avisa si se excede) y se devuelve si el taller rechaza.
- Comprobante de venta en PDF. **No es factura electrónica DIAN.**

## 9. Reserva de cupo de crédito (2026-10-20)

Evita que dos distribuidoras usen el mismo cupo antes de que el taller confirme.

- El despacho a crédito reserva el cupo por 7 días; se consume al confirmar y se libera al rechazar.
- Probado con 24 solicitudes simultáneas: sin bloqueo, entre 16 y 27 de cada 50 sujetos superaban el límite; con bloqueo, ninguno.
- Por defecto solo registra el exceso; el rechazo automático es configurable y está desactivado.
- Aún no aplica al crédito a consumidores finales.

## 10. Clientes finales en el mostrador

- **QR del mostrador (2026-10-31):** el cliente se identifica o se registra desde su celular y entra a una bandeja de turnos (vigentes 12 horas, máximo 60 pendientes). Puede pedir que se recuerde su celular.
- **Ventas a clientes (2026-10-21):** contado o a crédito de 1 a 24 cuotas, con escaneo de factura.
- Estas ventas **alimentan el [EFISCO Score](./efisco-score-matriz-requisitos.md)** del cliente.
- La consulta del puntaje de un cliente por cédula desde el portal, lanzada el 2026-10-21, **fue retirada posteriormente**.

## 11. Red entre distribuidoras

| Función | Descripción |
|---|---|
| Directorio y consulta (2026-10-21) | Mismo flujo que con un taller, confirmando NIT o correo. Requiere el contrato `v2.2_B2B` |
| Despachos | Con retenciones según quien recibe |
| Cuentas por pagar | Confirmar o rechazar (con motivo), pagar cuotas y cargar facturas externas a mano (hasta 2 años atrás, 1 a 24 cuotas) |
| Pedidos (2026-11-08) | Requiere permiso específico. Crear un pedido no aprueba ni concede crédito |
| Compatibilidad | Mismo sector con una categoría en común, o una regla expresa entre sectores |

La consulta del indicador para pedidos a crédito entre distribuidoras está suspendida. Las devoluciones entre distribuidoras no están disponibles todavía.

## 12. Equipo, roles y permisos (actualizado el 2026-12-18)

| Rol | Puede |
|---|---|
| Propietario (la cuenta principal) | Todo, incluidos usuarios, permisos y configuración de la cuenta |
| Administrador | Operar el negocio completo. Usuarios y configuración solo si el Propietario se los delega |
| Ventas | Consultar, incluida la información financiera. Opcionalmente decidir y despachar pedidos |
| Bodega | Despachar y registrar recepciones, **sin ver precios, costos ni cartera** |
| Contador | Consultar y auditar la bitácora |
| Transportista | Ver las entregas que le asignen y registrar quién recibe, sin precios |

### Delegación a un administrador

| Permiso delegable | Qué habilita |
|---|---|
| Usuarios | Crear, cambiar y desvincular personas que no sean administradoras |
| Cuenta | Datos de la cuenta: contrato, método de pago y perfil tributario |

- Solo el Propietario crea, cambia o desvincula administradores, y solo él les delega estos permisos.
- Los permisos se comprueban en el servidor, no solo ocultando opciones en pantalla.
- Ventas no aprueba pedidos a crédito.
- Ventas y bodega solo despachan contra una solicitud aprobada.
- Cada despacho registra quién lo hizo y cuándo, y los cambios de permisos quedan en bitácora.

## 13. Despacho, facturación y recepción (2026-11-08)

- **Despachos parciales:** una solicitud se puede entregar por partes. Cerrarla con faltantes requiere autorización del administrador y motivo.
- **CUFE:** se lee de la factura y se puede corregir con auditoría. La lectura OCR no equivale a validación tributaria.
- **Contado:** no se despacha sin pago verificado por el vendedor (EFISCO no recibe el dinero).
- **Diferencias:** las líneas que no coinciden con el pedido se concilian aparte; las novedades de recepción se registran sin mover inventario ni contabilidad hasta que el contador valide.
- **Despacho físico:** comprobante imprimible de lo que sale de bodega, sin valores, con estados registrado, vinculado y recibido.

## 14. Cuenta, contrato y facturación

| Concepto | Regla |
|---|---|
| Periodo gratis, cuentas nuevas | 15 días desde el alta (desde 2026-12-18; las anteriores conservan sus condiciones) |
| Beneficio gratuito otorgado manualmente por EFISCO | 30 días |
| Consulta con puntaje, después del periodo gratis | $100 COP |
| Consultas sin puntaje disponible o fallidas | No se cobran |
| Método de pago | Transferencia, PSE, tarjeta o efectivo (sin cobro automático todavía) |
| Contrato | Versionado, con PDF firmado, hash SHA-256 y trazabilidad (fecha, IP, código) |

Desde la versión `v2.1_B2B` (2026-10-12) el contrato penaliza las consultas no autorizadas o reiteradas; la `v2.2_B2B` (2026-10-21) agrega la evaluación entre distribuidoras.

## 15. Etiquetas del directorio (2026-10-21)

| Quién | Etiqueta |
|---|---|
| Taller | Mecánica, latonería y pintura, o mixta (el mixto aparece en ambos filtros) |
| Distribuidora | Repuestos, pinturas o ambos |

## Referencias técnicas

| Área | Ubicación |
|---|---|
| Servicios | `services/b2bDistributor.service.js`, `b2bPurchases.service.js`, `b2bNetworkDebt.service.js`, `creditEscrow.service.js` |
| Rutas | `routes/b2b.routes.js` |
| Interfaz | `/distribuidor`, `/score-b2b`, `components/b2b/*` |
| Pruebas | `backend/tests/b2b/` (466 en verde al 2026-11-08) |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-10-10 | Mes gratis y cobro del Puntaje B2B |
| 2026-10-11 | El perfil tributario queda a cargo del contador |
| 2026-10-26 | El código de consulta usa la fecha de Colombia |
| 2026-11-07 | Plan de seguridad del crédito y madurez del puntaje |
| 2026-11-13 | Inicio de la publicación de las mejoras de crédito |
| 2026-11-14 | Portal verificado en producción |
| 2026-11-17 | Publicación completada y verificada |
| 2026-12-18 | Periodo gratis de 15 días para cuentas nuevas, permisos del Propietario y rol Transportista |
