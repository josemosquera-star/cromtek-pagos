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

## Monday de pagos (dado de baja el 19-12-2026)

Ya no se usa. Lo que servía quedó aquí: las filas activas son tarjetas (columna `monday_item`), los comentarios de las filas están en `pagos.monday_notas` (`pag_monday_notas`) y se ven en cada tarjeta, y la exportación completa de 1.712 filas al 13-12 está en la carpeta PAGOS de Drive (`monday_pagos_legado_2026-12-13.json`, no en este repositorio).
