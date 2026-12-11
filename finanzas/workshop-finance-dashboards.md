# Tableros financieros del taller

## Resumen Ejecutivo
- Cuatro pantallas para el dueño: Dashboard, Punto de Equilibrio, Panel de Cobros y Flujo de Caja.
- Muestran saldo real, utilidad, cartera, productividad y escenarios "qué pasaría si".
- Todas calculan con el mismo motor, así que las cifras coinciden entre sí.
- El contador accede a Finanzas y Flujo de Caja en solo lectura.

Ver también: [Libro Contable](./ledger-and-accounting.md) · [Motor Financiero](./financial-engine-settlement.md) · [Devoluciones y notas](./adjustments-and-accounting-notes.md)

## Vista general

| Pantalla | Ruta | Responde |
|---|---|---|
| Dashboard | `/dashboard` | ¿Qué requiere atención hoy? |
| Punto de Equilibrio | `/equilibrio` | ¿Cuánto debo vender para no perder? |
| Cobros | `/cobros` | ¿Quién me debe y cuánto? |
| Flujo de Caja | `/flujo-caja` | ¿Qué entró, qué salió y cuánto queda? |

## 1. Dashboard
Pantalla inicial del dueño.

| Elemento | Contenido |
|---|---|
| Alertas | Folios, cuotas vencidas y stock bajo |
| Bahía | Órdenes en proceso, pausadas y listas |
| Hoy (2026-09-08) | Ingresos, egresos, vehículos ingresados y facturados del día |
| Saldo real bancario | Con desglose Efectivo y Bancos |
| Total cotizado (2026-09-09) | Estimado de cotizaciones pendientes y aprobadas, diferenciado del dinero real |
| Gráfico mensual | Ingresos, costos, utilidad y órdenes, comparables con cualquiera de los últimos 6 meses |

- Se actualiza al volver a la pestaña y cada 5 minutos, mostrando la hora de actualización.
- En el primer ingreso invita a configurar el taller.
- La comparación entre meses usa siempre base de devengo.

**Rendimiento (2026-09-19):** el tablero se arma en una sola consulta agregada en la base de datos, con las mismas fórmulas del motor. Esto eliminó un recorte silencioso de totales en talleres con más de 1.000 asientos. Verificado: los 10 talleres coincidieron con el cálculo detallado.

## 2. Punto de Equilibrio

```
Costos fijos           = arriendo + servicios públicos + nómina
Margen de contribución = (ingresos netos − costo de repuestos vendidos) / ingresos brutos
Punto de equilibrio    = costos fijos / margen de contribución
```

Las devoluciones restan ingreso y costo en el mes en que se registran (2026-09-27).

### Funciones
- **Gráfica interactiva** (mouse y táctil): zonas de pérdida y ganancia, punto de equilibrio y posición actual, con órdenes equivalentes.
- **Simulador "qué pasaría si":** al subir precios, el margen mejora porque el costo de repuestos por orden es fijo; compara órdenes y costos actuales contra proyectados.
- **Matriz de confianza:** por combinación vehículo × servicio, con meta de 10 registros o más.
- Sin datos del mes, la pantalla explica qué falta.

### Productividad y potencial del mes
```
Horas disponibles       = jornada diaria (sin almuerzo) × días trabajados del mes
Tarifa promedio por hora = ventas de órdenes con horas medibles / esas horas
Productividad           = min(horas trabajadas / horas disponibles, 1)
Ingreso potencial       = horas disponibles × tarifa promedio
```
Solo se considera confiable con al menos 3 órdenes medibles y 1 hora en total; si no, muestra "datos insuficientes".

## 3. Panel de Cobros
Cuentas por cobrar de ventas a crédito, agrupadas por orden.

| Función | Comportamiento |
|---|---|
| Vencimiento | Se evalúa en hora de Colombia |
| Confirmación | Pide confirmar monto, cuota y placa antes de registrar |
| Abono parcial (2026-09-08) | La cuota sigue pendiente y muestra abonado y faltante |
| Pago mayor a la cuota | El excedente cubre las siguientes cuotas, en orden; se rechaza si supera la deuda |
| Comprobante | PDF con monto y saldo, por WhatsApp, Telegram o correo (en ese orden); informa por cuál llegó |
| Contabilidad | Registra solo la entrada de caja; la venta ya se contó al facturar |
| Bicicletas (2026-10-03) | Muestra serial, marca y modelo en lugar de placa |

## 4. Flujo de Caja

| Función | Detalle |
|---|---|
| Filtros | Rango de fechas y entradas o salidas; enlace directo con `?from=&to=` |
| Vista | Agrupada por día en hora de Colombia, con saldo acumulado y número de comprobante |
| Capital inicial | Tarjeta aparte, no cuenta como ingreso |
| Costos | Repuestos vendidos, comisiones, sueldos, gastos, GMF, comisiones de pasarela, descuentos y software |
| Utilidad neta | Ingresos − costos − IVA del mismo rango |
| Efectivo y Bancos | Posición acumulada a la fecha final |
| Saldo real | Saldo de caja − IVA por pagar; se muestra cuando el rango termina hoy ([criterio](./ledger-and-accounting.md#saldo-real-criterio-único-2026-11-14)) |
| Compras y ventas a crédito | Aparecen como "Causado, pendiente de pago" |
| Exportación | CSV del rango visible, compatible con Excel y protegido contra inyección de fórmulas |
| Registrar gasto | Se elige la bolsa y si sale de Caja o Bancos |

Los cobros de cuotas no se cuentan otra vez como ingreso, y el costo de un repuesto o comisión se reconoce al facturar la orden, no al comprar o pagar. Las notas contables aparecen en la lista sin mover caja ni utilidad.

## 5. Libros mensuales
- Cada mes terminado se archiva como libro cerrado: totales, saldo inicial y final encadenados, y movimientos congelados.
- Se generan automáticamente en la primera consulta del mes siguiente, sin duplicados.
- Fronteras de mes en hora de Colombia.
- Se pueden abrir en el Flujo de Caja o descargar en CSV.

## 6. Correcciones relevantes

| Fecha | Corrección |
|---|---|
| 2026-07-23 | El punto de equilibrio ignoraba el costo de repuestos: en una prueba mostraba $4.000.000 frente a unos $7.060.000 reales |
| 2026-07-25 | Costo de repuestos duplicado (un caso mostraba $54.448.158); tildes y fechas del CSV |
| 2026-07-26 | Signo y color según el tipo de cuenta contable |
| 2026-07-27 | El detalle diario mezclaba asientos informativos con caja real |
| 2026-09-23 | Un administrador veía "Acceso Restringido" al iniciar sesión; ahora llega a Bahía |
| 2026-10-26 | El primer libro mensual podía omitirse por diferencia horaria |

## Calidad
Pruebas automáticas cubren punto de equilibrio, productividad, abonos parciales y Caja/Bancos.

## Otros hitos por fecha

| Fecha | Cambio |
|---|---|
| 2026-07-31 | La utilidad neta resta el IVA del periodo consultado |
| 2026-08-18 | El cobro de una cuota informa si el comprobante se envió |
| 2026-09-01 | Comparación mensual de órdenes |
| 2026-09-02 | El gasto de software entra en los egresos del tablero |
| 2026-09-28 | Flujo de Caja muestra el número de comprobante |
