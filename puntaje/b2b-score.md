# Score B2B: riesgo comercial entre negocios

## Resumen Ejecutivo
- Mide si un **negocio** (taller, distribuidora o tienda) es buen candidato a crédito comercial. Escala 50 a 250.
- Es distinto del [EFISCO Score de clientes finales](./efisco-score-matriz-requisitos.md).
- Hay cuatro motores: taller, distribuidor mayorista, distribuidor minorista y tienda de planta de aseo.
- Solo expone indicadores agregados. Las consultas entre negocios están desactivadas desde el 2026-11-06.

## Comparativo de motores

| | Taller | Mayorista | Minorista | Tienda (planta de aseo) |
|---|---|---|---|---|
| Estructura | 5 barras de puntos | 3 pilares (40/35/25) | 3 pilares (40/35/25) ± ajustes | 3 pilares (45/30/25) |
| Foco | Caja, trabajo en curso y deuda | Calidad de la cartera colocada | Ventas, pagos y solvencia | Pago, rotación y fidelidad |
| Bloqueo por mora | Desde 1 día (cupo $0) | No definido | Más de 15 días o cartera colapsada | Cupo 0 con mora crítica |
| Fecha | 2026-10-08, rediseñado 2026-10-12 | 2026-10-21 | 2026-10-21 | 2026-10-29 |

## Niveles (taller y distribuidoras)

| Nivel | Puntaje | Color | Factor de cupo |
|---|---|---|---|
| EXCELENTE | 200 a 250 | `#1E3A8A` | 1.2 |
| BUENO | 150 a 199.9 | `#3B82F6` | 0.9 |
| MALO | 100 a 149.9 | `#8B5CF6` | 0.4 |
| MUY_MALO | 50 a 99.9 | `#EC4899` | 0.0 |

El detalle del portal que consulta estos puntajes está en [Portal de distribuidoras](./b2b-distributor-portal.md).

---

## 1. Score del taller

### 1.1 Las cinco barras (vigente desde el 2026-10-12)
El puntaje es la suma exacta de cinco barras, con piso de 50 y tope de 250.

| Barra | Máximo | Qué mide | Ventana |
|---|---|---|---|
| Liquidez y velocidad de caja | 50 | Ingreso diario frente a una meta de $150.000, su volatilidad (30 días) y la cobertura de vencimientos | 14 a 30 días |
| Colateral físico (bahía viva) | 50 | Valor de órdenes abiertas (× 0.75) frente a $1.000.000 y permanencia promedio (2 días o menos = óptimo) | Instantánea |
| Conducta de deuda en la red | 70 | Proporción de la deuda que está en mora | 14 a 30 días |
| Disciplina operativa en el ERP | 50 | Días activos (objetivo 60) y órdenes con foto y cotización | 90 días |
| Trayectoria y recurrencia | 30 | Crecimiento anual, recurrencia de placas (objetivo 40%) y carros por bahía (objetivo 120) | 365 días |

**Taller joven (menos de 365 días):** la trayectoria queda pendiente con 0 puntos, así que su máximo es **220**.

### 1.2 Conducta de deuda (70 puntos)
`W = deuda en mora / (deuda en mora + deuda al día)`, calculado por montos: un acreedor grande en mora no se oculta tras varios pequeños al día.

| W (parte en mora) | Descuento | Estado |
|---|---|---|
| Sin mora | 0 | Puntaje completo |
| Menos de 20% | −10 (hasta 3 días de mora) o −20 | Bueno con alerta menor / Requiere atención |
| 20% a 60% | −30 o −45 | Requiere atención / Crítico |
| 60% o más | −60 a −70, proporcional (desde el 2026-10-20) | Crítico, incumplimiento detectado |

Si solo se conocen los días de mora y no el monto, se asume toda la deuda en mora.

La deuda incluye todas las cuotas por pagar a proveedores, dentro y fuera de la red (desde el 2026-10-09). Los proveedores externos aparecen con nombre genérico.

### 1.3 Cobertura de vencimientos
- `R3 = min(1, ingreso diario promedio × 15 × 0,5 / obligaciones que vencen en 15 días)` (1 si no hay obligaciones).
- `Liquidez = (0,70 × ingreso + 0,30 × estabilidad) × (1 − 0,5 × (1 − R3))`.

### 1.4 Protecciones

| Regla | Comportamiento |
|---|---|
| Taller nuevo (días 1 a 13) | El puntaje parte de 100 y converge gradualmente al real |
| Límite diario | Máximo ±15 puntos en 24 horas. Se libera para las bajas si el ingreso semanal cae más del 50% |
| Calibrando | Sin días de registro, o sin vehículos en bahía y sin ingresos en 90 días |
| Mora | **Cualquier mora vigente (1 día o más)** deja el cupo en $0 (`BLOQUEADO_POR_MORA`). Una obligación en disputa no cuenta |
| Semáforo | Bloqueado por mora · Aprobado con cupo · Restringido |

**Cupo sugerido** = factor del nivel × (7 × ingreso diario promedio + valor neto en bahía), redondeado a $10.000.

### 1.5 Supuestos de cálculo
- Sin ingresos, la estabilidad vale 0. Sin órdenes, la disciplina vale 0. Sin permanencia medida, ese componente vale 0.
- El número de bahías se estima con el pico de órdenes simultáneas del último año.
- Ingresos = facturación de órdenes liquidadas, por día en hora de Colombia.

### 1.6 Calibración con talleres reales (2026-10-09)
Con las metas originales todos los talleres quedaban entre 100 y 125 puntos sin importar su actividad.

| Meta | Antes | Ahora |
|---|---|---|
| Ingreso diario | $500.000 | $150.000 |
| Valor neto en bahía | $3.000.000 | $1.000.000 |

### 1.7 Lo que ve el taller
- Tendencia de 30 días y actividad en la red (cuotas pagadas a tiempo, tarde, pendientes y vencidas).
- "Qué movió tu puntaje", hábitos comerciales (75 o más: Excelente; 50 a 74: Bueno; 25 a 49: Por mejorar; menos de 25: Requiere atención) y los 3 hábitos con mayor ganancia posible.
- Cada barra indica su estado (85% o más: Excelente/Bueno; 50 a 84%: Requiere atención; menos de 50%: Por mejorar/Crítico) y una acción concreta de máximo 15 palabras.
- Explicación pública: `/red-de-confianza?puntaje=b2b`.

La distribuidora no recibe la tendencia ni los hábitos.

## 2. Evaluación de la cartera del taller (2026-10-12)
Complementa la consulta con los últimos 30 días de ventas a crédito.

| Situación | Resultado |
|---|---|
| Sin actividad o sin ventas | Sin información de cartera |
| Solo ventas de contado | 100% operación de contado |
| Más del 30% de clientes a crédito con menos de 3 meses de historial | **Riesgo máximo de cartera** |
| Crédito menor al 30% de las ventas | Excelente |
| 30% o más, según el puntaje promedio de sus clientes | 230+: Excelente · 170 a 229: Saludable · 130 a 169: Moderada · menos de 130: Alto riesgo de impago |

- **Aceleración de moras:** si en una semana la mora pasa de 1 día o menos a 5 o más, se alerta y el cupo sugerido se reduce a la mitad.
- Se evalúan hasta 60 clientes por consulta (los demás cuentan como sin historial). No incluye ventas directas ni abonos parciales.
- **Privacidad (Habeas Data):** la distribuidora solo recibe porcentajes, conteos, etiqueta y promedio. Nunca nombres ni cédulas.

## 3. Pruebas de estrés y salvaguardas (2026-10-20)

| Salvaguarda | Qué hace |
|---|---|
| **Contagio sistémico** | Si un taller que concentra más del 15% de la deuda de su ciudad entra en mora de más de 15 días, el cupo de quienes dependen de sus mismos proveedores (34% o más de su deuda) baja 20% durante 72 horas. El puntaje no cambia y nunca se revela quién lo originó |
| **Caída de caja** | Si el ingreso de 7 días cae a menos de la mitad del de los 7 anteriores, el puntaje puede bajar sin el límite diario |
| **Reserva de cupo** | El despacho a crédito reserva el cupo antes de crearse, para evitar usarlo dos veces |

**Simulación Monte Carlo (20.000 perfiles, motor real):**
- Los 300 negocios en incumplimiento quedan bloqueados con cupo $0, aunque conservan puntajes de 85 a 201 (mediana 145): la protección efectiva es el bloqueo por mora. Ningún perfil cae entre 50 y 75.
- Con el criterio de dependencia del 34%, el 66.6% de los cupos reducidos pertenece a negocios sanos (antes 70.3%) y 11% de las caídas activa la regla. Con 75% bajaría a cerca de 60%, pero la cobertura caería a 7%.

## 4. Distribuidor mayorista (2026-10-21)
`Score = 50 + 200 × (0,40 P1 + 0,35 P2 + 0,25 P3)`. Los pilares aportan hasta 80, 70 y 50 puntos.

| Pilar | Indicador (peso) | Cálculo |
|---|---|---|
| **P1 Salud de la cartera** | Mora en la red (50%) | Saldo vencido / saldo por cobrar; 20% de mora = 0 |
| | Provisión dinámica (50%) | Provisión = 1,5 × mora × saldo (3% de mora → 4,5%); consumir 50% del recaudo mensual = 0 |
| **P2 Concentración** | Concentración (60%) | Índice Herfindahl del saldo por deudor: 0,10 o menos = máximo; 0,60 o más = 0 |
| | Resistencia a choques (40%) | Qué pasa si los 3 mayores deudores dejan de pagar 30 días |
| **P3 Liquidez** | Recaudo (60%) | Promedio diario frente a una meta de $300.000 |
| | Días de cartera (40%) | 30 días o menos = máximo; 120 o más = 0 |

- Solo cuenta cartera verificada por la red: despachos confirmados y ventas de mostrador. Las facturas cargadas a mano por terceros no cuentan.
- Sin actividad en 90 días: estado "calibrando".
- No define cupo sugerido ni bloqueo.

## 5. Distribuidor minorista (2026-10-21)
`Score = 50 + 200 × (0,40 P1 + 0,35 P2 + 0,25 P3) + bono de disciplina − castigo por exposición`

| Pilar | Indicador (peso) | Cálculo |
|---|---|---|
| **P1 Liquidez y pagos** | Velocidad de venta (40%) | Promedio diario frente a una meta de $150.000 |
| | Pago a proveedores (40%) | Mitad mora actual (15 días o más = 0), mitad pagos a tiempo en 60 días (3 días de gracia) |
| | Cobertura de deudas (20%) | Inventario / saldo por pagar; 1,5 veces o más = máximo |
| **P2 Solvencia** | Calidad de su cartera (52%) | 70% puntaje de sus deudores (ponderado por saldo), 30% cartera no vencida. Sin crédito otorgado = máximo |
| | Endeudamiento (48%) | Deuda / capital operativo; 0,5 o menos = máximo; 2 o más = 0 |
| **P3 Disciplina** | Constancia de registro (50%) | 70% días activos en 90 (objetivo 60), 30% despachos con soporte |
| | Perfil tributario (50%) | Régimen, IVA, declarante e ICA (25% cada uno) |

| Regla | Detalle |
|---|---|
| Capital operativo | Inventario + recaudo de 30 días |
| Cupo sugerido | Factor del nivel × ventas de 30 días, redondeado a $10.000 |
| Bloqueo | Mora de más de 15 días con un proveedor, o más del 50% de su cartera vencida |
| Respaldo de red | Con atraso de hasta 15 días, cartera 100% al día y promedio de 170 o más, la penalización baja a la mitad |
| Castigo por exposición | Crédito otorgado superior a 1,5 veces su capital resta hasta 20 puntos (máximo desde 3 veces) |
| Bono de disciplina | Hasta 10 puntos con constancia superior a 80% |

Los minoristas pueden consultarse y despacharse entre sí; cada consulta queda en un registro inmutable. Las fechas se cuentan en hora de Colombia (corregido el 2026-10-26).

## 6. Tienda de planta de aseo (2026-10-29, conectado el 2026-10-30)
`Score = 50 + 200 × (0,45 P1 + 0,30 P2 + 0,25 P3)`

| Pilar | Indicador (peso) | Cálculo |
|---|---|---|
| **P1 Pago** | Puntualidad (50%) | Promedio de `max(0, 1 − retraso / 30)` |
| | Liquidez (30%) | Facturas pagadas a tiempo / exigibles |
| | Cartera sana (20%) | 0 si alguna factura supera 60 días de vencida |
| **P2 Estabilidad** | Rotación (40%) | Vendido / entregado a crédito en 30 días (máx. 1) |
| | Regularidad del pedido (30%) | Desviación del último pedido frente al promedio anterior |
| | Verificación (30%) | Verificaciones exitosas / requeridas |
| **P3 Fidelidad** | Ticket (70%) | Ticket promedio / referencia de la red ($80.000 por defecto) |
| | Ciclo de reabastecimiento (30%) | Cercanía al ciclo óptimo (15 días por defecto) |

**Cupo** = pedido promedio histórico × (Score / 100) × factor de plazo, redondeado a $10.000. Es 0 con mora crítica o nivel MUY_MALO; el aviso de cupo al despachar no bloquea.

| Plazo | 8 días | 15 días | 30 días con Score > 180 | 30 días con Score ≤ 180 | Otro |
|---|---|---|---|---|---|
| Factor | 0,5 | 1,0 | 1,5 | 0,8 | 0,5 |

**Sin datos:** cada indicador toma el valor neutro 0,5 (la puntualidad sin facturas exigibles vale 1). Sin facturas ni pedidos, el puntaje es 50 en estado "calibrando".

## Referencias técnicas
| Motor | Código | Endpoint |
|---|---|---|
| Taller | `utils/scoringB2B.js` | `GET /api/b2b/mi-score` |
| Cartera del taller | `utils/portfolioB2B.js` | Incluida en la consulta |
| Contagio sistémico | `utils/systemicContagion.js` | Incluido en la consulta |
| Mayorista | `utils/scoringMayoristaB2B.js` | Portal de distribuidoras |
| Minorista | `utils/scoringMinoristaB2B.js` | Portal de distribuidoras |
| Tienda | `utils/scoringTenderoB2B.js` | `/api/planta/puntaje`, `/api/planta/tiendas/:id/puntaje` |

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-10-25 | Explicación pública del puntaje en Red de Confianza |
| 2026-11-01 | Ajuste del cálculo de días desde el último reabastecimiento |
| 2026-11-14 | Portal verificado en producción |
