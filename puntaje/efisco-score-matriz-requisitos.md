# EFISCO Score: cómo se calcula y estado de los requisitos

## Resumen Ejecutivo
- Puntaje de **50 a 250** sobre una ventana móvil de 90 días, con tres pilares: pago (45%), estabilidad (30%) y fidelidad (25%).
- Un promedio histórico suaviza el resultado; varias salvaguardas reaccionan rápido ante deterioro, sobreendeudamiento o fraude.
- Traduce el puntaje en un cupo sugerido; recalibrado el 2026-10-07. Las consultas entre negocios están desactivadas desde el 2026-11-06.

## 1. Escala y niveles

| Puntaje | Nivel (`risk`) | Color |
|---|---|---|
| 50 a 129 | `alto` | Magenta `#C0267F` |
| 130 a 169 | `medio` | Morado `#6B2178` |
| 170 a 209 | `bajo` | Azul `#0E6BB5` |
| 210 a 250 | `elite` | Azul oscuro `#00428C` |

El cupo de crédito usa sus propios cortes:

| Puntaje | Menos de 150 | 150 a 189 | 190 a 229 | 230 o más |
|---|---|---|---|---|
| Multiplicador de cupo | 0.0 | 0.8 | 1.8 | 3.0 |

- Todo puntaje que sale del motor (API, PDF, Telegram, QR y pantallas) está en 50 a 250.
- Un cliente sin historial recibe el piso: 50 (ver [recepción y cotizaciones](../negocio/reception-and-quotes.md)).
- La API informa `min_scale: 50`, `max_scale: 250`, `time_window_months: 3` y la ventana usada (`days: 90`).
- `score_base` = puntaje / 2.5 (porcentaje sobre 250; 0 sin historial).

## 2. Los tres pilares (vigente desde el 2026-10-07)

| Pilar | Peso | Máximo | Componentes (peso dentro del pilar) |
|---|---|---|---|
| **Comportamiento de pago** | 45% | 112.5 pts | Puntualidad 50% (56.25) · Retorno de caja 30% (33.75: cuotas por orden, pasarela y, al evaluar un crédito, utilización de cupo) · Sin cartera castigada 20% (22.5: ninguna cuota pendiente con más de 90 días de vencida) |
| **Estabilidad y perfil** | 30% | 75 pts | Endeudamiento en la red (IEA) 50% (37.5) · Aceleración de deuda 30% (22.5) · Perfil e identidad 20% (15) |
| **Fidelidad** | 25% | 62.5 pts | Frecuencia 50% (31.25) · Ticket 30% (18.75) · Antigüedad y recurrencia 20% (12.5) |

**Fórmula:** `(pago + estabilidad + fidelidad) × (1 − penalización de mora) × γ`, acotada a 50 a 250. La suma de los aportes que ve el usuario es exactamente su puntaje.

### Endeudamiento en la red (IEA)
IEA = deuda activa en la red / cupos aprobados en la red. Si un taller no definió cupo, se estima como 4 veces el mayor crédito que le haya abierto al cliente.

| IEA | Efecto |
|---|---|
| Hasta 30% | Puntos completos |
| 30% a 60% | Reducción gradual (curva sigmoide) hasta 0 |
| Más de 60% | 0 puntos, alerta `ALERTA_ENDEUDAMIENTO_RED`, descuento de hasta 10 puntos y cupo sugerido reducido (de ×0.5 a ×0.25), ambos progresivos hasta IEA = 100% (curva logarítmica, sin escalones; desde el 2026-10-20) |

### Aceleración de deuda
- Mide la deuda nueva en 72 horas como porcentaje de los cupos aprobados.
- Sobre el 25%: el componente baja linealmente hasta 0 (en 100%) y se activa `FLAG_DEBT_ACCELERATION`.
- Penalización (desde el 2026-10-20): `P = 15 × ln(1 + max(0, deuda nueva / cupo − 0.25))`, con tope de 30 puntos. Con 50% de aceleración resta cerca de 3.3 puntos.

### Perfil e identidad
Un tercio cada uno: autorización de datos aceptada, cédula validada y contacto completo (celular y correo).

## 3. Suavizado histórico (Memory Kernel)
`S = α × puntaje actual + (1 − α) × puntaje histórico − P`

El histórico es un promedio de los cierres mensuales (hasta 24 meses) con vida media de 6 meses.

| Antigüedad en la red | α (peso del puntaje actual) |
|---|---|
| Menos de 3 meses | 0.90 |
| 3 a 11 meses | 0.60 |
| 12 a 23 meses | 0.35 |
| 24 meses o más | 0.20 |

## 4. Salvaguardas (2026-10-20)

| Salvaguarda | Se activa cuando | Efecto |
|---|---|---|
| **Emergencia de caja** (`ALERTA_DETERIORO_CAJA`) | En 14 días, lo pagado a tiempo (con 7 días de gracia) es menos del 50% de lo exigible, o la aceleración de deuda puntúa menos de 30 | α = 1: manda el puntaje actual, solo hacia abajo |
| **Patrones anómalos** (`ALERTA_ANOMALIA_ENTROPIA`) | En 30 días, 6 o más órdenes y al menos 50% de microtransacciones (hasta $25.000), con montos repetitivos, ritmo mecánico o la misma placa 4 veces o más | El pilar de fidelidad pierde hasta 50% |
| **Mora crítica** (`ALERTA_MORA_CRITICA`) | Mora promedio mayor a 5 días en cualquier sector | Recomendación ROJA y cupo 0; el número no cambia |

**Impacto medido de la emergencia de caja:**

| Métrica | Sin el gatillo | Con el gatillo |
|---|---|---|
| Buenos clientes que dejan de pagar y siguen "Bueno" o mejor tras 30 días de mora | 94% | 22% (0 "Elite") |

Costo: 20% de los clientes sanos veteranos lo activa al menos una vez al año (restando unos 5.9 puntos durante unos 7 días). Con 3 días de gracia habría sido 40%.

## 5. Ventana de 90 días

- Mora, cuotas, pasarela, frecuencia (anualizada) y ticket se calculan sobre los últimos 90 días.
- Las cuotas pendientes cuentan siempre, aunque sean antiguas.
- Sin actividad en 90 días pero con historial, se usa el historial completo.
- La antigüedad, la tendencia y el congelamiento usan el historial largo.
- La sanción por mora decae con el tiempo: `exp(−0.15 × meses)`. Una mora en curso no se atenúa.
- La penalización crece con los días de mora, `0.9 × (1 − e^−(días / 52)²)`, y reduce todos los puntos positivos:

| Días de mora | 30 | 60 | 90 | 150 o más |
|---|---|---|---|---|
| Penalización aproximada | 25% | 66% | 85% | 90% |

- Una factura antigua liquidada dentro de los últimos 90 días sí cuenta (2026-10-09).
- **Días de atraso en calendario de Colombia** (corregido el 2026-10-27): pagar a cualquier hora del día de vencimiento no es mora. Antes, un pago después de las 7 a. m. contaba como 1 día de atraso.

**Habilitación del reporte:** 90 días desde el primer registro del cliente en la red (antes 30; cambio del 2026-10-04). Aplica igual para el cliente (QR, portal, Telegram) y para el taller, que mientras tanto ve "se está construyendo", sin PDF ni cobro.

## 6. Tendencia

Usa las últimas 6 a 12 órdenes de cada sector (con menos de 6 no aplica).

| Señal | Condición | Ajuste |
|---|---|---|
| Pago mejora | Pendiente de mora menor a −0.2 | Pilar de pago +15% |
| Pago empeora | Pendiente de mora mayor a 0.2 | Pilar de pago −15% |
| Saldo pendiente baja / sube (6 a 12 meses) | Pendiente negativa / positiva | +0.05 / −0.10 al ajuste de pago |
| Fidelidad crece | Suben ticket y frecuencia | Pilar de fidelidad +10% |
| Deterioro sectorial (`ALERTA_DETERIORO_SECTORIAL`) | Un sector empeora, otro mejora y el que empeora pesa más del 60% | La recomendación baja de VERDE a AMARILLO |

La salida incluye una etiqueta de tendencia: `UPWARD`, `STABLE` o `DETERIORATING`.

## 7. Puntaje global (autos y bicicletas)

- La cédula o NIT identifica al cliente en toda la red.
- Con un solo sector, el puntaje global es el de ese sector.
- Con ambos, se ponderan por facturación (o por número de órdenes si no hay montos) y se redondea una sola vez.

| Criterio por sector | Autos | Bicicletas |
|---|---|---|
| Amortización: 100 / 50 / 20 puntos | Hasta 2 cuotas / hasta 4 / más | 1 cuota / 2 / 3 o más |
| Frecuencia anual en bicicletas: 100 / 50 / 20 | | 6 a 12 visitas / 3 a 5 / 1 a 2 |
| Ticket en bicicletas: 100 / 50 / 20 | | Más de $180.000 / $70.000 a $180.000 / menos de $70.000 |

Las fórmulas, pilares, bonificaciones y el congelamiento son iguales en ambos.

**Búsqueda intensiva de crédito:** si 2 o más talleres abrieron cuotas al cliente en 30 días, el pilar de estabilidad pierde 15 puntos (`FLAG_CREDIT_SEEKING_BEHAVIOR`).

## 8. Congelamiento de buen historial
Un puntaje de 172 o más, con 24 meses de antigüedad, se protege durante 6 meses. No se concede a quien tenga mora promedio mayor a 5 días.

## 9. Cupo de crédito sugerido

`Cupo = ticket histórico × multiplicador × modificador de tendencia`

| Regla | Valor |
|---|---|
| Modificador de tendencia | Ascendente 1.15 · Estable 1.00 · Deteriorada o búsqueda de crédito 0.70 |
| Factor de endeudamiento (IEA) | 1.0 hasta 30%, 0.5 en 60%, hasta 0.25 por encima |
| Antigüedad menor a 3 meses | Máximo 1 ticket |
| Cliente sin ticket propio | Se usa el promedio de las últimas 300 órdenes del taller |
| Techo del taller (`workshop_max_credit_limit_cop`) | Opcional; el cupo final es el menor entre ambos, redondeado al mil (452.300 → 452.000) |
| Puntaje congelado | El cupo respeta el puntaje congelado |

El taller define el techo y el plazo en Ajustes > Datos del Taller > "Política de crédito". La evaluación solo se entrega a usuarios del taller, nunca en endpoints públicos.

La utilización del cupo (50% o menos: 100; 51% a 80%: 60; más de 80%: 20, con aviso de sobreendeudamiento) entra al pilar de pago solo al evaluar un crédito, no en reportes ni PDF.

## 10. Lo que ve el usuario

- **Tablero** (2026-10-07): semicírculo 50 a 250, variación frente a hace 30 días, "Qué movió tu puntaje" y cuatro hábitos (mantenimiento, recurrencia de pago, liquidez y margen de endeudamiento), cada uno como Excelente, Estable, Requiere atención o Alerta crítica.
- **Mi Puntaje:** acceso desde el panel principal, botón "Cómo se calcula" y lista de movimientos con opción de [reportar un pago no reflejado](../negocio/payment-disputes.md). Una cuota en disputa no afecta el puntaje.
- **Registro por QR:** explica la escala, la ventana de 3 meses y la fecha de habilitación.
- **Aviso legal:** dato comercial privado, tratado conforme a la Ley 1581 de 2012. EFISCO no es una central de riesgo.

## 11. Otras fuentes de datos
Las compras de contado y a crédito en [distribuidoras de la red](./b2b-distributor-portal.md#10-clientes-finales-en-el-mostrador) cuentan como las de cualquier comercio (2026-10-21). Los datos marcados como prueba no afectan ningún puntaje.

## 12. Estado de los requisitos

| Bloque | Estado | Matices |
|---|---|---|
| Escala 50 a 250, niveles y cupos | Cumplido | Colores ajustados el 2026-10-04 |
| Ventana de 90 días y decaimiento | Cumplido | El filtro se aplica en el motor, no en la consulta |
| Navegación, botones y mensajes | Cumplido | |
| Talleres de bicicletas | Cumplido | Tipos documentados en JSDoc (el proyecto es JavaScript) |
| Puntaje global unificado | Cumplido | La mora crítica usa el promedio del sector, no el máximo de una cuota |
| Tendencia | Cumplido | Exige 6 órdenes; hoy casi ningún cliente la tiene activa |
| Analítica avanzada | Cumplido | La búsqueda de crédito se infiere de las cuotas creadas |
| Cupo sugerido | Cumplido | |

**Pendiente de refinar:** el congelamiento usa antigüedad de 24 meses y puntaje actual (y el criterio "mayor o igual"), no 24 meses continuos por encima del umbral.

## Historial de calibración

| Fecha | Cambio |
|---|---|
| 2026-10-04 | Escala 50 a 250 con la fórmula `50 + base × 2` y pilares 60/10/30 |
| 2026-10-07 | Pilares 45/30/25 sobre base 250 y suavizado histórico |
| 2026-10-20 | Emergencia de caja, curvas sin escalones y detección de anomalías |
| 2026-10-21 | Ventas de distribuidoras entran al puntaje |
| 2026-10-27 | Días de atraso en calendario de Colombia |

Motor: `backend/utils/scoringEngine.js`; constantes: `backend/utils/riskConstants.js`; pruebas: `backend/tests/scoring/`.

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-10-05 | Un solo criterio de habilitación en todos los canales |
| 2026-10-26 | Los puntajes B2B cuentan por día de Colombia |
