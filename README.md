# cromtek-pagos

App web de Pagos de Cromtek, publicada con GitHub Pages: pestañas Pendientes, Tablero, Propuestas, Cartola, Comex y Recurrentes.

- Toda la información vive en la base (Supabase, esquema `pagos`) y solo se lee o cambia llamando funciones `pagos.pag_*`,
  que primero revisan que el usuario esté autorizado en `pagos.usuarios`.
- Este repositorio es público: aquí no van claves de servidor, tokens, correos de clientes ni datos.
  La clave que aparece en `index.html` es la clave publicable de Supabase, pública por diseño.
- En Laudus no se escribe desde la app: se escribe con los scripts de Pagos, solo lo aprobado, después del «PASA».

## De dónde sale cada pestaña

| Pestaña | Datos | Cómo se refresca |
|---|---|---|
| Propuestas | `pagos.propuestas` | el asistente propone (`pag_proponer`); se aprueba, rechaza o desaprueba aquí; `pagos_comprobante.py --propuesta N --escribir` la pasa a Laudus |
| Prioridad | `pagos.tarjetas` que faltan pagar + `pagos.proveedor_condiciones` (plazo y grupo de cada proveedor) | arrastrar cambia la prioridad (`pag_priorizar`, queda en `tarjeta_eventos`) |
| Historial | `pagos.tarjetas` en columna `archivado` | `pag_cerrar_registradas()` (corre al abrir Tablero o Prioridad) pasa aquí todo lo escrito en Laudus, con su n.º |
| Tablero | `pagos.tarjetas` | se mueve a mano o solo (`pag_avanzar`) cuando su propuesta queda escrita |
| Cartola | vistas de banco del núcleo | automático |
| Comex | foto de las cuentas 87 y 28 de Laudus + los comprobantes que escribimos o borramos después de la foto (`pagos.escrituras`), así queda al día sin volver a correr el script; + amarre PO ↔ DIN de la hoja Embarques (`pagos.embarques_po`) | `python pagos_comex_foto.py` en la carpeta PAGOS (solo lee Laudus) |
| Recurrentes | `pagos.recurrentes` | crea las tarjetas de los próximos 35 días |

## Funciones

- Propuestas: `pag_proponer`, `pag_aprobar(id, huella)`, `pag_rechazar(id, motivo)`, `pag_retirar(id, motivo)` (solo en borrador),
  `pag_desaprobar(id, motivo)` (solo aprobador, y solo si el script todavía no la tomó), `pag_por_escribir`, `pag_tomar`, `pag_escrito`.
- Comex: `pag_comex()` (lo que muestra la pestaña) y `pag_comex_cargar(p)` (lo llama `pagos_comex_foto.py`; reemplaza la foto anterior).
- Recurrentes que llegan: `pag_recurrentes_llegaron()` (corre al abrir Tablero o Prioridad). Los que esperan documento (factura_servicio, boleta_honorarios) llegan cuando aparece una factura del mismo proveedor que vence hasta 20 días después del recurrente: la factura queda en P3 y el recurrente se archiva apuntando a ella. Los demás llegan al empezar su mes y pasan a P3. En los dos casos se crea el mes siguiente.
- Prioridad: `pag_priorizar(id, prioridad)` (P1, P2, P3, apartado, autorizacion o nada = recurrente) y `pag_condiciones()`.
- Tablero: `pag_tablero`, `pag_mover_tarjeta`, `pag_tarjeta_guardar`, `pag_avanzar`.

## Para quien mantiene la base

- Desde el MCP (rol postgres) no hay usuario: las funciones que llaman a `_autorizado()` fallan («Tu usuario no está autorizado»).
  Se pueden usar `pag_proponer`, `pag_retirar`, `pag_desaprobar`, `pag_tarjeta_guardar` y `pag_avanzar`; para mover tarjetas, `pag_avanzar()`.
- En funciones PL/pgSQL usar `$fn$` como delimitador y `chr(36)` para el signo «$»: con `$$` y un `'$'` adentro, la migración falla con «syntax error at or near from».
- Las glosas se arman con puntos de miles: `to_char(…,'FM9G999G999')` en la base da comas.

## Cartola: qué tiene comprobante

Un movimiento del banco queda amarrado (`pagos.conciliacion`) de dos formas:
- `script`: lo amarra `pagos_comprobante.py` al escribir una propuesta.
- `cruce_laudus`: `python pagos_cruce_cartola.py [desde]` cruza cada movimiento de Chile, BCI y Scotiabank con las líneas de la cuenta de ese banco en Laudus (8, 405, 469), por monto y lado, la fecha más cercana hasta 15 días; si no hay una línea sola, varias líneas de un mismo comprobante que sumen el movimiento. Toma todo lo que esté en Laudus, entre por donde entre: cobros del agente de cobranza, pagos, traspasos, devoluciones, rebotes, lo ingresado a mano. Solo lee Laudus. Lo que queda sin pareja es lo que de verdad falta en Laudus.

Se corre junto con la foto de Comex, y siempre antes de revisar «Egresos/abonos sin comprobante».

## Escribir en Laudus: el lote

Las propuestas aprobadas se escriben desde la carpeta PAGOS con `python pagos_lote.py 12 13 14` (números separados por espacio o por coma; las dos formas sirven desde el 20-12). Un solo PASA para todo el lote; el script se detiene en la primera que no pueda escribir y muestra el comando para seguir con las que faltan: ese comando se copia tal cual.

Antes de pasar un lote, el asistente:
- cruza cada propuesta con la cuenta de contrapartida **leída ese día** en Laudus (`python pagos_cuenta.py <cuenta> <desde>`, por ejemplo la 96 para Tesorería), nunca con exportaciones de días anteriores. Una propuesta que lleva más de un día en borrador se vuelve a cruzar, porque otra persona pudo ingresarla mientras tanto (así pasó con las Tesorerías de noviembre que Felipe ingresó el 15-12);
- saca del lote las que ya estén en Laudus (las retira con el número que tienen allá) y las que esperan a otra persona;
- entrega el comando ya armado con los números de las propuestas que quedan, en una sola línea.

Si el script avisa un posible duplicado, no se repite con `--ignorar` sin antes mirar el comprobante que nombra.

## Protocolo para escribir en Laudus (reescrito el 21-12-2026 con Alyson)

Cada regla salió de un error real; entre paréntesis, el caso.

### Antes de escribir un script nuevo o un tipo de documento nuevo
1. **Primero se lee uno igual hecho por Alyson o Felipe** (GET por la API, con un script de solo lectura) y se copia su estructura campo por campo: moneda, paridad, decimales, totales, período, RUT. Nada de deducir el formato del swagger (facturas propias de Google: 5 rechazos por no mirar antes la FP 134 de Alyson).
2. **Borrador siempre**: el script muestra qué va a escribir y no escribe sin `--escribir` y PASA. Un intento, sin reintentos; si Laudus rechaza, guarda en `rechazos\` exactamente lo enviado.
3. **Relee** lo escrito y lo compara con lo propuesto.
4. Si el mismo error se repite dos veces, se para: se corrige a mano en la pantalla de Laudus y se lee cómo quedó (`--leer`) antes de volver a intentar por la API (DIN SI Analytics).
5. Antes de crear algo, revisar que nadie lo haya creado ya (Alyson ingresó las FP 136 y 137 de Google mientras nosotros probábamos).

### La API de Laudus
Todo lo técnico de la API (campos, `orderBy`, errores 422 y sus causas) está en un solo lugar: `LAUDUS API.md`, en la carpeta privada PAGOS de Drive, junto con `LEEME.md` (el punto de partida de cada sesión del asistente) y la tabla `pagos.recetas` (cada receta con su precedente).

### Fechas, períodos y tipo de cambio
- Laudus no tiene paridad los fines de semana: un documento con fecha de sábado o domingo va con fecha del viernes.
- **DIN: el tipo de cambio es el aduanero** = observado del último día hábil del mes anterior (DIN de noviembre en EUR → 29-10, 1.093,25).
- La DIN va en la moneda de la factura del proveedor (SI Analytics se facturó en EUR y quedó en US$).
- Mostrar siempre a qué mes contable va cada propuesta.

### Líneas de un comprobante
- **RUT**: el campo es `relacionado: {id, tipo, nombre}` (con `relacion` el script lo ignoraba y quedaron sin RUT la 12, 481, 482 y 86 de Consorcio y la 432 de Shimadzu). Llevan RUT y documento todas las líneas de cuentas con auxiliar: 12 clientes, 86 proveedores nacionales, 87 extranjeros, 28 anticipos, 26 fondos por rendir, 24 anticipos de sueldo, 352 honorarios, 481/482 y demás de factoring, 432 y demás líneas de crédito USD (con el proveedor que se pagó). La base rechaza `relacion`.
- **Cuentas de resultado (228, 216, 411, 401, 413…): sin documento y sin relacionado.** Con el documento de la DIN y el proveedor, Laudus suma esa línea al «Cancelado» de la factura como si fueran dólares (Beijing Grinder DIN 4030133070: saldo US$ 1.208.682; se limpiaron 23 comprobantes). La base lo rechaza en la 228.
- **87: una sola línea por DIN**, al valor de la DIN en pesos y con el monto completo en divisa. Nada de línea «Dif. cambio» en la 87: deja centavos pendientes (APERA 239280048, US$ 0,08). La diferencia va entera a la 228.
- El monto en divisa de la línea 87 es **exactamente el de la DIN**, aunque Ebury haya cobrado un centavo distinto: el centavo va en pesos a la 228 (Selecta 239280693: pagado EUR 382,89, DIN EUR 382,90).
- **28: una línea por PO**, al valor del anticipo en pesos, con el monto completo en divisa, el n.º de PO como documento y el proveedor.
- Nada de montos negativos. Si un cobro tiene diferencia (confirming, redondeo), son **dos cobros positivos** a la misma factura: el del banco y uno «Otros» con la cuenta de la diferencia (Alyson n.º 61.024; ISP, Gleisa, Gonzalo).
- Precedente primero: cada receta nombra el comprobante de Felipe o Alyson que copia.

### Después de escribir
- `python pagos_cruce_cartola.py` para que la cartola tome lo nuevo.
- Avanzar y cerrar las tarjetas que correspondan.

## Monday de pagos (dado de baja el 19-12-2026)

Ya no se usa. Lo que servía quedó aquí: las filas activas son tarjetas (columna `monday_item`), los comentarios de las filas están en `pagos.monday_notas` (`pag_monday_notas`) y se ven en cada tarjeta, y la exportación completa de 1.712 filas al 13-12 está en la carpeta PAGOS de Drive (`monday_pagos_legado_2026-12-13.json`, no en este repositorio).

## Comex: prescritos (21-12-2026)
Las líneas de las cuentas 28 y 87 **sin proveedor** (cierres y aperturas anuales, «Desglose apertura de cuenta 2020») no pertenecen a ningún documento y se anulan entre sí: el total de la cuenta en Laudus está bien. La pestaña Comex las deja fuera si no tienen documento o son anteriores a 2024, y las lista en `prescritos`. Las líneas sin documento anteriores a 2024 tampoco se mezclan con las nuevas del mismo proveedor (un anticipo nuevo sin PO ya no aparece «desde 2020»).
