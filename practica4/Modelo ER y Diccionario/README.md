# Modelo ER y diccionario de datos · `db_test_7b`

Entregables de arquitectura de datos de la **Práctica 04**, construidos desde el respaldo real
`db_tests_7b(13) (1).sql` (restaurado en la base temporal `db_p04_ref` para leer metadatos).

## Archivos

| Archivo | Qué contiene |
|---|---|
| `Modelo_ER_Practica04.html` | Modelo entidad-relación interactivo (Archify, 25 entidades, 227 columnas, 35 relaciones dibujadas, 8 dominios). |
| `Diccionario_Datos_Practica04.html` | Diccionario navegable y autocontenido: resumen, reglas, fichas por tabla, vistas, triggers, CHECK y verificación. |
| `Diccionario_Datos_Practica04.md` | El mismo diccionario en Markdown, para revisión, diff o entrega en texto. |
| `Modelo_ER_Practica04.candidate.json` | Candidato fuente del ERD (reproducible con Archify). |
| `modelo_er_practica04.*.json` | Recibos de entrega, finalize y browser-check generados por Archify. |

Abre los HTML con doble clic; no necesitan servidor ni recursos externos.

## Cifras verificadas

| Métrica | Valor |
|---|---:|
| Tablas base | 25 |
| Columnas físicas | 227 |
| Claves foráneas (restricciones) | 38 |
| Columnas que participan en FK | 40 |
| Restricciones CHECK | 19 |
| Triggers AFTER | 72 (3 × 24 tablas) |
| Vistas | 38 |
| Filas totales | 114,570 |

## Cómo se construyó

1. Se copió el respaldo y se renombró la base a `db_p04_ref` para no tocar `db_test_7b`.
2. Se restauró en MySQL 8.0 (`localhost:40765`) y se leyó `information_schema`:
   `TABLES`, `COLUMNS`, `STATISTICS`, `KEY_COLUMN_USAGE`, `REFERENTIAL_CONSTRAINTS`,
   `CHECK_CONSTRAINTS`, `TRIGGERS` y `VIEWS`.
3. Se contaron las filas reales de las 25 tablas.
4. El ERD se generó con Archify y pasó los cuatro gates: `validate`, `deliver`, `check` y
   `browser-check` (contención, legibilidad proyectada y temas claro/oscuro).
5. El diccionario se generó desde el mismo catálogo de metadatos y descripciones, de modo que
   Markdown y HTML no pueden divergir.

## Decisiones del modelo ER

- **Ocho dominios funcionales:** identidad, catálogo, carrito, pedidos, pagos, logística,
  posventa y auditoría. Se dibujan en seis columnas para que el texto no baje del piso de
  legibilidad en un portátil; los dominios pequeños comparten columna.
- **35 relaciones dibujadas** de las 38 FK: se excluyen las dos auto-referencias
  (`tbc_categories.sup_id_category` y `tbd_address_components.address_sup_ID`) y la FK colgante
  `tb_payment_methods.payment_method_type_ID → tbc_payment_methods_types` (tabla ausente).
- **Sin ocultar campos:** las 25 tablas muestran todas sus columnas. Los `enum` se abrevian como
  `enum(N)` solo en el diagrama; el diccionario lista sus N valores completos.
- **Claves compuestas:** las tablas puente marcan `["pk","fk"]` en la misma columna.
- **Relaciones identificadoras:** las 8 FK que forman parte de la PK (tablas puente) se dibujan
  sólidas; las 27 restantes, discontinuas.

## Observaciones de calidad de datos

- `tb_payment_methods` y `tbd_users_wishlist_products` están vacías.
- Siete vistas `vw_trazabilidad_*` son marcadores que devuelven una fila de literales `1`.
- `tb_logs` concentra 84,146 de 114,570 filas (73.4 %) y no tiene FK ni triggers (evita recursión).
- No hay borrados en cascada: todas las FK usan `NO ACTION` o `RESTRICT`.
- Los roles no son columnas: son roles de MySQL y la Práctica 04 los proyecta en `rol` por etapa.

## Contrato de la Práctica 04

- Resultados: `SELECT * FROM db_test_7b.practica04_caso_N LIMIT 0, 1000;` → 27 columnas fijas.
- Trazabilidad: `vw_practica04_caso_N` y `vw_practica04_trazabilidad_general` → 8 columnas fijas
  (`usuario_ejecutor`, `conexion_bd`, `rol`, `fecha_evento`, `tabla_modificada`, `operacion`,
  `detalle_evento`, `Registro`).
- Rol por etapa: registro → `user_not_registered`; carrito/direcciones/métodos de pago → `common`;
  pedido/pagos/envíos/posventa → `buyer`; productos/proveedores → `seller`.
