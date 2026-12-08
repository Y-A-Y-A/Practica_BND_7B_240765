# Diccionario de datos — `db_test_7b`

**Práctica 04 · Modelo entidad-relación y catálogo de datos**

> Fuente: respaldo `db_tests_7b(13) (1).sql` restaurado en la base temporal `db_p04_ref` para leer metadatos reales.

> Fecha de generación: 1 de diciembre de 2026 · 25 tablas · 227 columnas · 38 claves foráneas · 72 triggers · 38 vistas.

---

## Contenido

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Cómo leer este diccionario](#2-cómo-leer-este-diccionario)
3. [Reglas y observaciones transversales](#3-reglas-y-observaciones-transversales)
4. [Identidad y personas](#4-identidad-y-personas)
5. [Catálogo y proveedores](#5-catálogo-y-proveedores)
6. [Carrito](#6-carrito)
7. [Pedidos](#7-pedidos)
8. [Pagos y métodos](#8-pagos-y-métodos)
9. [Direcciones y envíos](#9-direcciones-y-envíos)
10. [Posventa](#10-posventa)
11. [Auditoría](#11-auditoría)
12. [Vistas del esquema](#12-vistas-del-esquema)
13. [Triggers de auditoría](#13-triggers-de-auditoría)
14. [Restricciones CHECK](#14-restricciones-check)
15. [Práctica 04: casos y roles por etapa](#15-práctica-04-casos-y-roles-por-etapa)
16. [Verificación de cobertura](#16-verificación-de-cobertura)

## 1. Resumen ejecutivo

El esquema `db_test_7b` modela un marketplace completo: identidad de usuarios y personas, catálogo de productos y categorías, carrito, pedidos, pagos, logística, posventa y una bitácora de auditoría escrita por triggers.

| Métrica | Valor |
|---|---:|
| Tablas base | 25 |
| Columnas físicas | 227 |
| Claves foráneas (restricciones) | 38 |
| Columnas que participan en FK | 40 |
| Índices (incluye PRIMARY) | 68 |
| Índices únicos secundarios | 11 |
| Restricciones CHECK | 19 |
| Triggers AFTER | 72 (3 por tabla en 24 tablas) |
| Vistas | 38 |
| Filas totales | 114,570 |

| Dominio | Tablas | Columnas | Filas | CHECK | FK |
|---|---:|---:|---:|---:|---:|
| Identidad y personas | 2 | 20 | 15,008 | 0 | 1 |
| Catálogo y proveedores | 5 | 33 | 15,278 | 0 | 7 |
| Carrito | 2 | 10 | 27 | 1 | 3 |
| Pedidos | 2 | 17 | 27 | 4 | 4 |
| Pagos y métodos | 5 | 48 | 31 | 3 | 6 |
| Direcciones y envíos | 3 | 33 | 45 | 4 | 5 |
| Posventa | 5 | 59 | 8 | 7 | 12 |
| Auditoría | 1 | 7 | 84,146 | 0 | 0 |
| **Total** | **25** | **227** | **114,570** | **19** | **38** |

## 2. Cómo leer este diccionario

- **Tabla.** Cada ficha declara propósito, filas, motor, juego de caracteres, PK, claves únicas y CHECK.
- **Columna.** Se lista en el orden físico (`ORDINAL_POSITION`), con tipo SQL exacto, nulabilidad, roles de clave, default, referencia y descripción de negocio.
- **Roles de clave.** `PK` primaria; `FK` foránea; `UK` única; `IDX` solo indexada. Una columna puede acumular varios roles (por ejemplo `PK · FK` en una tabla puente).
- **Tipo.** Se conserva el tipo físico. `AUTO_INCREMENT`, `ON UPDATE CURRENT_TIMESTAMP` y las columnas generadas se anotan junto al tipo.
- **Default.** `—` significa sin default; `NULL` significa default nulo en una columna que admite nulos.
- **Referencia.** `tabla.columna` es el destino real de la FK; las reglas `ON DELETE`/`ON UPDATE` se detallan debajo de cada tabla.
- **ERD.** En el diagrama los `enum` se abrevian como `enum(N)` por espacio; aquí se listan todos sus valores.

## 3. Reglas y observaciones transversales

1. **Los roles no son columnas.** `tb_users` no tiene columna de rol: los roles son de MySQL (`superadmin`, `admin`, `support`, `seller`, `buyer`, `common`, `user_not_registered`) y se asignan por sesión/etapa. La Práctica 04 los proyecta en la columna `rol` de sus vistas.
2. **Auditoría por triggers.** Las 24 tablas de negocio tienen 3 triggers `AFTER INSERT`, `AFTER UPDATE` y `AFTER DELETE` que escriben en `tb_logs`. `tb_logs` no tiene triggers para evitar recursión.
3. **Integridad referencial restrictiva.** Las 38 FK usan `ON DELETE NO ACTION` o `RESTRICT` y `ON UPDATE NO ACTION`; ningún borrado en cascada está permitido.
4. **FK colgante (deuda técnica).** `tb_payment_methods.payment_method_type_ID` declara una FK a `tbc_payment_methods_types`, tabla que no existe en el respaldo. La tabla está vacía y su flujo fue reemplazado por `tb_payments` + `tbd_user_payment_methods`.
5. **Dos auto-referencias.** `tbc_categories.sup_id_category` (jerarquía de categorías) y `tbd_address_components.address_sup_ID` (jerarquía de componentes de dirección) apuntan a su propia tabla; se documentan como columna, no como arista del ERD.
6. **Vistas marcador.** Siete vistas `vw_trazabilidad_*` devuelven una fila sintética de literales `1` y no consultan datos reales: son deuda técnica heredada, no una fuente de auditoría.
7. **Tablas vacías.** `tb_payment_methods` (13 columnas) y `tbd_users_wishlist_products` (5 columnas) no tienen filas en el respaldo.
8. **Nombres con errata.** `tbd_produtcs_users_providers` contiene «produtcs» y `tbd_produtcs_users_providers.avalaible_date` contiene «avalaible». Se conservan tal como existen en la base.
9. **Snapshot de precios.** `tbd_order_items` congela `product_name` y `unit_price`; `subtotal` es una columna generada `STORED` (`quantity * unit_price`).
10. **Moneda y país.** Los importes usan `decimal(12,2)` y `currency` por defecto `MXN`; los países usan ISO 3166-1 alfa-2.
11. **Peso de la auditoría.** `tb_logs` concentra 84,146 de 114,570 filas (73.4 % del respaldo).
12. **Borrado lógico.** La mayoría de tablas usa `status bit(1)` (1 vigente, 0 histórico) en lugar de borrar filas.

## 4. Identidad y personas

Cuentas de acceso y datos personales. Los roles son de MySQL, no columnas de estas tablas.

**2 tablas · 20 columnas · 15,008 filas · 1 FK · 0 CHECK.**

### `tb_users`

**Propósito.** Cuenta de acceso de cada persona. Guarda credenciales y estado; el rol de negocio se administra con roles de MySQL, no con una columna.

**Filas:** 7,507 · **Columnas:** 8 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** email(`email`); nick(`nick`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int · AUTO_INCREMENT` | No | PK | `—` | — | Identificador interno de la cuenta. |
| 2 | `email` | `varchar(100)` | No | UK | `—` | — | Correo electrónico de acceso; único en toda la plataforma. |
| 3 | `nick` | `varchar(50)` | No | UK | `—` | — | Nombre de usuario público y único. |
| 4 | `password` | `varchar(255)` | No | — | `—` | — | Hash de la contraseña; nunca se guarda la contraseña en claro. |
| 5 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de alta de la cuenta. |
| 6 | `last_update` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de la última modificación del registro. |
| 7 | `last_login` | `datetime` | Sí | — | `NULL` | — | Último inicio de sesión registrado; nulo si nunca ingresó. |
| 8 | `status` | `bit(1)` | Sí | — | `b'1'` | — | Vigencia de la cuenta: 1 activa, 0 deshabilitada. |

**Índices**

- `email` — UNIQUE (`email`)
- `nick` — UNIQUE (`nick`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- email y nick son únicos; el resto de tablas referencia esta cuenta.
- No existe columna de rol: los roles viven en mysql.user / mysql.role_edges.
- La contraseña observada es un hash hexadecimal de 32 caracteres (MD5 sin sal).

### `tb_people`

**Propósito.** Datos personales de la persona física asociada a una cuenta, en relación 1:1 opcional.

**Filas:** 7,501 · **Columnas:** 12 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `person_ID` · **Únicas:** uk_people_user(`user_ID`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `person_ID` | `bigint unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador interno de la persona. |
| 2 | `user_ID` | `int` | Sí | UK · FK | `NULL` | `tb_users.ID` | Cuenta asociada; único, por lo que la relación es 1:1. |
| 3 | `courtesy_title` | `varchar(20)` | Sí | — | `NULL` | — | Tratamiento (Sra., Sr., Dr., etc.). |
| 4 | `given_names` | `varchar(150)` | No | — | `—` | — | Nombre o nombres de pila. |
| 5 | `family_names` | `varchar(150)` | Sí | — | `NULL` | — | Apellidos. |
| 6 | `birth_date` | `date` | Sí | — | `NULL` | — | Fecha de nacimiento. |
| 7 | `gender` | `enum('Hombre','Mujer','Prefiero no decirlo')` | No | — | `Prefiero no decirlo` | — | Género declarado: Hombre, Mujer o Prefiero no decirlo. |
| 8 | `country_code` | `char(2)` | Sí | — | `NULL` | — | País de residencia en formato ISO 3166-1 alfa-2 (por ejemplo MX). |
| 9 | `phone` | `varchar(25)` | Sí | — | `NULL` | — | Teléfono de contacto con lada. |
| 10 | `status` | `bit(1)` | Sí | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 inactivo. |
| 11 | `creation_date` | `datetime` | Sí | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 12 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_people_users` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `PRIMARY` — UNIQUE (`person_ID`)
- `uk_people_user` — UNIQUE (`user_ID`)

**Notas**

- user_ID es UNIQUE y admite NULL: una persona puede existir sin cuenta y una cuenta sin persona.
- gender es un enum en español; country_code usa ISO 3166-1 alfa-2.

## 5. Catálogo y proveedores

Productos, categorías jerárquicas y las relaciones N:M con proveedores, categorías y listas de deseos.

**5 tablas · 33 columnas · 15,278 filas · 7 FK · 0 CHECK.**

### `tb_products`

**Propósito.** Catálogo maestro de productos con SKU, precio vigente y existencias actuales.

**Filas:** 7,007 · **Columnas:** 9 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** SKU(`SKU`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador interno del producto. |
| 2 | `SKU` | `varchar(50)` | No | UK | `—` | — | Código de inventario único del producto. |
| 3 | `name` | `varchar(250)` | No | — | `—` | — | Nombre comercial del producto. |
| 4 | `description` | `text` | Sí | — | `NULL` | — | Descripción larga del producto. |
| 5 | `current_price` | `decimal(10,2)` | No | — | `0.00` | — | Precio unitario vigente en MXN. |
| 6 | `current_stock` | `int unsigned` | No | — | `0` | — | Existencias disponibles actuales. |
| 7 | `status` | `bit(1)` | Sí | — | `b'1'` | — | Vigencia del producto: 1 disponible, 0 retirado. |
| 8 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de alta del producto. |
| 9 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última modificación. |

**Índices**

- `PRIMARY` — UNIQUE (`ID`)
- `SKU` — UNIQUE (`SKU`)

**Notas**

- SKU es único. El producto no guarda proveedor: la propiedad se modela en tbd_produtcs_users_providers.
- current_price y current_stock son valores vigentes; las líneas de pedido conservan su propio snapshot.

### `tbc_categories`

**Propósito.** Catálogo de categorías de producto con jerarquía de un nivel autorreferenciada.

**Filas:** 100 · **Columnas:** 7 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** name(`name`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la categoría. |
| 2 | `name` | `varchar(120)` | No | UK | `—` | — | Nombre visible de la categoría; único. |
| 3 | `description` | `text` | Sí | — | `NULL` | — | Descripción libre de la categoría. |
| 4 | `sup_id_category` | `int unsigned` | Sí | FK | `NULL` | `tbc_categories.ID` | Categoría padre; nulo en las categorías raíz. |
| 5 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia de la categoría: 1 activa, 0 inactiva. |
| 6 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 7 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_sup_id_category` | `sup_id_category` | `tbc_categories`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `fk_sup_id_category` — INDEX (`sup_id_category`)
- `name` — UNIQUE (`name`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- sup_id_category apunta a la categoría padre; NULL indica categoría raíz.
- name es único. La jerarquía se modela con auto-FK, sin tabla puente.

### `tbd_products_categories`

**Propósito.** Tabla puente N:M entre productos y categorías.

**Filas:** 8,154 · **Columnas:** 5 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `category_ID`, `product_ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `category_ID` | `int unsigned` | No | PK · FK | `—` | `tbc_categories.ID` | Categoría asociada; parte de la PK y FK a tbc_categories. |
| 2 | `product_ID` | `int unsigned` | No | PK · FK | `—` | `tb_products.ID` | Producto asociado; parte de la PK y FK a tb_products. |
| 3 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia de la asociación: 1 vigente, 0 histórica. |
| 4 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación de la asociación. |
| 5 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | No | — | `—` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_category` | `category_ID` | `tbc_categories`(`ID`) | NO ACTION | NO ACTION |
| `fk_product` | `product_ID` | `tb_products`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `fk_product` — INDEX (`product_ID`)
- `PRIMARY` — UNIQUE (`category_ID`, `product_ID`)

**Notas**

- PK compuesta (category_ID, product_ID): un producto puede estar en varias categorías y una categoría agrupa varios productos.
- No tiene columnas propias de negocio salvo status y fechas.

### `tbd_produtcs_users_providers`

**Propósito.** Tabla puente N:M que declara qué usuario provee qué producto y con qué tipo de propiedad.

**Filas:** 17 · **Columnas:** 7 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `user_ID`, `product_ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `user_ID` | `int` | No | PK · FK | `—` | `tb_users.ID` | Usuario proveedor; parte de la PK y FK a tb_users. |
| 2 | `product_ID` | `int unsigned` | No | PK · FK | `—` | `tb_products.ID` | Producto ofrecido; parte de la PK y FK a tb_products. |
| 3 | `type_ownership` | `enum('Owner','Reseller','Distributor')` | Sí | — | `NULL` | — | Tipo de relación comercial: Owner, Reseller o Distributor. |
| 4 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia de la relación: 1 activa, 0 terminada. |
| 5 | `avalaible_date` | `datetime` | No | — | `—` | — | Fecha desde la que el producto está disponible (errata en el nombre: "avalaible"). |
| 6 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación de la relación. |
| 7 | `last_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última actualización de la relación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_products2` | `product_ID` | `tb_products`(`ID`) | NO ACTION | NO ACTION |
| `fk_user1` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `fk_products2` — INDEX (`product_ID`)
- `PRIMARY` — UNIQUE (`user_ID`, `product_ID`)

**Notas**

- PK compuesta (user_ID, product_ID); el nombre de la tabla contiene la errata "produtcs".
- Es el destino de la FK compuesta de tbd_carts_items, que garantiza que el producto del carrito pertenece a ese proveedor.

### `tbd_users_wishlist_products`

**Propósito.** Lista de deseos: productos guardados por cada usuario.

**Filas:** 0 · **Columnas:** 5 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `user_ID`, `product_ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `user_ID` | `int` | No | PK · FK | `—` | `tb_users.ID` | Usuario dueño de la lista; parte de la PK y FK a tb_users. |
| 2 | `product_ID` | `int unsigned` | No | PK · FK | `—` | `tb_products.ID` | Producto guardado; parte de la PK y FK a tb_products. |
| 3 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del favorito: 1 activo, 0 eliminado lógicamente. |
| 4 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora en que se guardó el producto. |
| 5 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_products1` | `product_ID` | `tb_products`(`ID`) | NO ACTION | NO ACTION |
| `fk_user2` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `fk_products1` — INDEX (`product_ID`)
- `PRIMARY` — UNIQUE (`user_ID`, `product_ID`)

**Notas**

- PK compuesta (user_ID, product_ID); hoy la tabla está vacía.
- Un producto solo puede aparecer una vez por usuario.

## 6. Carrito

Carrito único por usuario y sus líneas, ligadas al producto y a su proveedor.

**2 tablas · 10 columnas · 27 filas · 3 FK · 1 CHECK.**

### `tb_carts`

**Propósito.** Carrito de compras de un usuario. La restricción UNIQUE sobre user_ID impide más de un carrito por cuenta.

**Filas:** 5 · **Columnas:** 5 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** uk_cart_user(`user_ID`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del carrito. |
| 2 | `user_ID` | `int` | No | UK · FK | `—` | `tb_users.ID` | Dueño del carrito; único y FK a tb_users. |
| 3 | `status` | `bit(1)` | Sí | — | `b'1'` | — | Estado lógico del carrito: 1 abierto, 0 cerrado o descartado. |
| 4 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de apertura. |
| 5 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `tb_carts_ibfk_1` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `PRIMARY` — UNIQUE (`ID`)
- `uk_cart_user` — UNIQUE (`user_ID`)

**Notas**

- user_ID es UNIQUE: relación 1:1 entre usuario y carrito.
- Las líneas viven en tbd_carts_items; el carrito no guarda totales, se calculan al generar el pedido.

### `tbd_carts_items`

**Propósito.** Líneas del carrito. Cada línea identifica producto, proveedor y cantidad.

**Filas:** 22 · **Columnas:** 5 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `cart_ID`, `provider_ID`, `product_ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `cart_ID` | `int unsigned` | No | PK · FK | `—` | `tb_carts.ID` | Carrito al que pertenece la línea; parte de la PK y FK a tb_carts. |
| 2 | `provider_ID` | `int` | No | PK · FK | `—` | `tbd_produtcs_users_providers.user_ID` | Proveedor del producto; parte de la PK y de la FK compuesta. |
| 3 | `product_ID` | `int unsigned` | No | PK · FK | `—` | `tbd_produtcs_users_providers.product_ID` | Producto agregado; parte de la PK y de la FK compuesta. |
| 4 | `quantity` | `int unsigned` | No | — | `1` | — | Piezas solicitadas; debe ser mayor que cero. |
| 5 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora en que se agregó la línea. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_cart_items_cart` | `cart_ID` | `tb_carts`(`ID`) | NO ACTION | NO ACTION |
| `fk_cart_items_provider_product` | `provider_ID`, `product_ID` | `tbd_produtcs_users_providers`(`user_ID`, `product_ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_cart_quantity`: ``(`quantity` > 0)``

**Índices**

- `fk_cart_items_provider_product` — INDEX (`provider_ID`, `product_ID`)
- `PRIMARY` — UNIQUE (`cart_ID`, `provider_ID`, `product_ID`)

**Notas**

- PK compuesta (cart_ID, provider_ID, product_ID): un producto no se repite en el mismo carrito.
- La FK compuesta (provider_ID, product_ID) obliga a que el par exista en tbd_produtcs_users_providers.
- CHECK quantity > 0.

## 7. Pedidos

Cabecera del pedido por vendedor y líneas con snapshot de nombre y precio.

**2 tablas · 17 columnas · 27 filas · 4 FK · 4 CHECK.**

### `tb_buyer_orders`

**Propósito.** Cabecera del pedido de compra. Cada pedido pertenece a un vendedor (seller_ID) y conserva subtotal y costo de envío.

**Filas:** 5 · **Columnas:** 8 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del pedido. |
| 2 | `seller_ID` | `int` | No | FK | `—` | `tb_users.ID` | Usuario vendedor responsable del pedido; FK a tb_users. |
| 3 | `subtotal` | `decimal(12,2)` | No | — | `0.00` | — | Suma de las líneas antes del envío, en MXN. |
| 4 | `shipping_cost` | `decimal(12,2)` | No | — | `0.00` | — | Costo de envío cobrado al comprador. |
| 5 | `fulfillment_status` | `enum('Pending','Accepted','Preparing','Sent','Delivered','Canceled','Returned')` | No | — | `Pending` | — | Etapa logística: Pending, Accepted, Preparing, Sent, Delivered, Canceled o Returned. |
| 6 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del pedido: 1 activo, 0 anulado lógicamente. |
| 7 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación del pedido. |
| 8 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `tb_buyer_orders_ibfk_1` | `seller_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `tb_buyer_orders_chk_1`: ``(`subtotal` >= 0)``
- `tb_buyer_orders_chk_2`: ``(`shipping_cost` >= 0)``

**Índices**

- `PRIMARY` — UNIQUE (`ID`)
- `seller_ID` — INDEX (`seller_ID`)

**Notas**

- seller_ID apunta a tb_users: el vendedor es un usuario, normalmente el proveedor.
- fulfillment_status describe el avance logístico; status es la vigencia lógica del registro.
- CHECK subtotal >= 0 y shipping_cost >= 0.

### `tbd_order_items`

**Propósito.** Líneas del pedido con snapshot del nombre y del precio unitario al momento de la compra.

**Filas:** 22 · **Columnas:** 9 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la línea de pedido. |
| 2 | `seller_order_ID` | `int unsigned` | No | FK | `—` | `tb_buyer_orders.ID` | Pedido al que pertenece; FK a tb_buyer_orders. |
| 3 | `product_ID` | `int unsigned` | No | FK | `—` | `tb_products.ID` | Producto comprado; FK a tb_products. |
| 4 | `provider_ID` | `int` | No | FK | `—` | `tb_users.ID` | Proveedor que surte la línea; FK a tb_users. |
| 5 | `product_name` | `varchar(255)` | No | — | `—` | — | Nombre del producto copiado al momento de la compra. |
| 6 | `quantity` | `int unsigned` | No | — | `—` | — | Piezas compradas; mayor que cero. |
| 7 | `unit_price` | `decimal(12,2)` | No | — | `—` | — | Precio unitario congelado al momento de la compra. |
| 8 | `subtotal` | ``decimal(12,2) · GENERADO (`quantity` * `unit_price`)`` | Sí | — | `NULL` | — | Importe de la línea; columna generada como quantity * unit_price. |
| 9 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación de la línea. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_order_items_order` | `seller_order_ID` | `tb_buyer_orders`(`ID`) | NO ACTION | NO ACTION |
| `fk_order_items_product` | `product_ID` | `tb_products`(`ID`) | NO ACTION | NO ACTION |
| `fk_order_items_provider` | `provider_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_order_items_quantity`: ``(`quantity` > 0)``
- `chk_order_items_unit_price`: ``(`unit_price` >= 0)``

**Índices**

- `PRIMARY` — UNIQUE (`ID`)
- `product_ID` — INDEX (`product_ID`)
- `provider_ID` — INDEX (`provider_ID`)
- `seller_order_ID` — INDEX (`seller_order_ID`)

**Notas**

- subtotal es una columna generada STORED: quantity * unit_price.
- product_name y unit_price congelan el catálogo para que cambios posteriores no alteren el histórico.
- CHECK quantity > 0 y unit_price >= 0.

## 8. Pagos y métodos

Catálogo de métodos, métodos guardados por usuario, pagos por pedido y sus transacciones.

**5 tablas · 48 columnas · 31 filas · 6 FK · 3 CHECK.**

### `tbc_payment_methods`

**Propósito.** Catálogo de tipos de método de pago disponibles (tarjeta, SPEI, efectivo, cupón).

**Filas:** 4 · **Columnas:** 6 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** code_UNIQUE(`code`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del tipo de método. |
| 2 | `code` | `varchar(30)` | No | UK | `—` | — | Código corto único del método (por ejemplo CARD, SPEI, CASH). |
| 3 | `description` | `text` | No | — | `—` | — | Descripción legible del método. |
| 4 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del método: 1 disponible, 0 descontinuado. |
| 5 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de alta. |
| 6 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la última modificación. |

**Índices**

- `code_UNIQUE` — UNIQUE (`code`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- code es único y es la clave de negocio; ID es la clave técnica.
- Es el catálogo vigente que usa tbd_user_payment_methods.

### `tbd_user_payment_methods`

**Propósito.** Métodos de pago guardados por cada usuario, con referencia tokenizada, últimos cuatro dígitos y marca de predeterminado.

**Filas:** 5 · **Columnas:** 11 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** uk_provider_method(`provider`, `provider_method_ref`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `bigint unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del método guardado. |
| 2 | `user_ID` | `int` | No | FK | `—` | `tb_users.ID` | Dueño del método; FK a tb_users. |
| 3 | `payment_method_type_ID` | `int unsigned` | No | FK | `—` | `tbc_payment_methods.ID` | Tipo de método; FK a tbc_payment_methods. |
| 4 | `provider` | `varchar(50)` | No | UK | `—` | — | Emisor o proveedor del instrumento (BBVA, Santander, Spin, GiftCard...). |
| 5 | `provider_method_ref` | `varchar(255)` | No | UK | `—` | — | Referencia tokenizada del instrumento en el proveedor. |
| 6 | `label` | `varchar(100)` | Sí | — | `NULL` | — | Etiqueta visible para el usuario (por ejemplo "Tarjeta de débito BBVA"). |
| 7 | `last_four` | `char(4)` | Sí | — | `NULL` | — | Últimos cuatro dígitos de la tarjeta o cuenta. |
| 8 | `is_default` | `tinyint(1)` | No | — | `0` | — | 1 si es el método predeterminado del usuario; 0 en caso contrario. |
| 9 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del método: 1 activo, 0 eliminado lógicamente. |
| 10 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de alta del método. |
| 11 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_user_payment_methods` | `payment_method_type_ID` | `tbc_payment_methods`(`ID`) | NO ACTION | NO ACTION |
| `fk_user_payment_methods_user` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `fk_user_payment_methods` — INDEX (`payment_method_type_ID`)
- `fk_user_payment_methods_user` — INDEX (`user_ID`)
- `PRIMARY` — UNIQUE (`ID`)
- `uk_provider_method` — UNIQUE (`provider`, `provider_method_ref`)

**Notas**

- UNIQUE (provider, provider_method_ref) evita duplicar el mismo instrumento.
- payment_method_type_ID apunta al catálogo tbc_payment_methods.
- Solo se guardan los últimos cuatro dígitos; no se almacena el PAN completo.

### `tb_payments`

**Propósito.** Pagos aplicados a un pedido. Un pedido puede tener varios pagos (por ejemplo, seis mensualidades).

**Filas:** 10 · **Columnas:** 11 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** uk_payment_reference(`provider`, `provider_reference`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del pago. |
| 2 | `order_ID` | `int unsigned` | No | FK | `—` | `tb_buyer_orders.ID` | Pedido que se está pagando; FK a tb_buyer_orders. |
| 3 | `amount` | `decimal(12,2)` | No | — | `—` | — | Importe del pago en MXN; mayor que cero. |
| 4 | `currency` | `char(3)` | No | — | `MXN` | — | Moneda ISO 4217; por defecto MXN. |
| 5 | `payment_method` | `enum('Card','SPEI','Transfer','Cash')` | No | — | `—` | — | Medio utilizado: Card, SPEI, Transfer o Cash. |
| 6 | `provider` | `varchar(50)` | Sí | UK | `NULL` | — | Emisor o pasarela que procesa el pago; parte de la clave única. |
| 7 | `provider_reference` | `varchar(150)` | Sí | UK | `NULL` | — | Referencia única del proveedor para conciliar el pago. |
| 8 | `payment_status` | `enum('Pending','Authorized','Paid','Failed','Refunded','PartiallyRefunded')` | No | — | `Pending` | — | Estado: Pending, Authorized, Paid, Failed, Refunded o PartiallyRefunded. |
| 9 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación del pago. |
| 10 | `paid_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de confirmación del pago; nula mientras no se cobra. |
| 11 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_payments_buyer_orders` | `order_ID` | `tb_buyer_orders`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_payment_amount`: ``(`amount` > 0)``

**Índices**

- `fk_payments_buyer_orders` — INDEX (`order_ID`)
- `PRIMARY` — UNIQUE (`ID`)
- `uk_payment_reference` — UNIQUE (`provider`, `provider_reference`)

**Notas**

- UNIQUE (provider, provider_reference) evita registrar dos veces la misma referencia del proveedor.
- payment_status usa un enum más amplio que incluye PartiallyRefunded.
- CHECK amount > 0.

### `tb_payment_transactions`

**Propósito.** Bitácora de eventos del ciclo de vida de un pago (creación, autorización, captura, rechazo, reembolso).

**Filas:** 12 · **Columnas:** 7 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la transacción. |
| 2 | `payment_ID` | `int unsigned` | No | FK | `—` | `tb_payments.ID` | Pago al que pertenece el evento; FK a tb_payments. |
| 3 | `event_type` | `enum('Created','Authorized','Captured','Failed','Refunded','PartiallyRefunded')` | No | — | `—` | — | Evento: Created, Authorized, Captured, Failed, Refunded o PartiallyRefunded. |
| 4 | `amount` | `decimal(12,2)` | No | — | `—` | — | Importe involucrado en el evento. |
| 5 | `event_reference` | `varchar(150)` | Sí | — | `NULL` | — | Referencia de la transacción en el proveedor. |
| 6 | `remarks` | `text` | Sí | — | `NULL` | — | Notas o motivo del evento, especialmente en rechazos. |
| 7 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora en que ocurrió el evento. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_transactions_payments` | `payment_ID` | `tb_payments`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_transaction_amount`: ``(`amount` >= 0)``

**Índices**

- `fk_transactions_payments` — INDEX (`payment_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- Cada evento referencia el pago y conserva importe y referencia externa.
- CHECK amount >= 0.

### `tb_payment_methods`

**Propósito.** Tabla heredada de intentos de pago por pedido. Quedó fuera del flujo actual: no tiene filas y su catálogo de tipos no existe en el respaldo.

**Filas:** 0 · **Columnas:** 13 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del intento de pago heredado. |
| 2 | `order_ID` | `int unsigned` | No | IDX | `—` | — | Pedido asociado; índice sin FK declarada. |
| 3 | `user_ID` | `int` | No | FK | `—` | `tb_users.ID` | Usuario que intenta pagar; FK a tb_users. |
| 4 | `payment_method_type_ID` | `int unsigned` | No | FK | `—` | `tbc_payment_methods_types.ID` | Tipo de método; FK declarada a una tabla inexistente (tbc_payment_methods_types). |
| 5 | `payment_reference` | `varchar(150)` | Sí | — | `NULL` | — | Referencia externa del intento de pago. |
| 6 | `amount` | `decimal(12,2)` | No | — | `—` | — | Importe del intento; CHECK amount > 0. |
| 7 | `currency` | `char(3)` | No | — | `MXN` | — | Moneda ISO 4217 de tres letras; por defecto MXN. |
| 8 | `payment_status` | `enum('Pending','Authorized','Paid','Failed','Cancelled','Refunded')` | No | — | `Pending` | — | Estado del intento: Pending, Authorized, Paid, Failed, Cancelled o Refunded. |
| 9 | `payment_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora en que se intentó o confirmó el pago. |
| 10 | `notes` | `text` | Sí | — | `NULL` | — | Notas libres del intento. |
| 11 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 descartado. |
| 12 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 13 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_payment_methods_type` | `payment_method_type_ID` | `tbc_payment_methods_types`(`ID`) | NO ACTION | NO ACTION |
| `fk_payment_methods_user` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_payment_methods_amount`: ``(`amount` > 0)``

**Índices**

- `idx_payment_methods_order` — INDEX (`order_ID`)
- `idx_payment_methods_type` — INDEX (`payment_method_type_ID`)
- `idx_payment_methods_user` — INDEX (`user_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- Deuda técnica: la FK fk_payment_methods_type referencia tbc_payment_methods_types, tabla ausente en el respaldo; se creó con FOREIGN_KEY_CHECKS=0.
- order_ID tiene índice pero no FK a tb_buyer_orders.
- El flujo vigente usa tb_payments + tbd_user_payment_methods. Se conserva por compatibilidad histórica.

## 9. Direcciones y envíos

Direcciones etiquetadas con componentes jerárquicos y envíos con transportista y guía.

**3 tablas · 33 columnas · 45 filas · 5 FK · 4 CHECK.**

### `tb_user_addresses`

**Propósito.** Direcciones de entrega del usuario, etiquetadas (Casa, Trabajo, Casa Papas, punto de recolección) y con coordenadas opcionales.

**Filas:** 5 · **Columnas:** 12 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la dirección. |
| 2 | `user_ID` | `int` | No | FK | `—` | `tb_users.ID` | Dueño de la dirección; FK a tb_users. |
| 3 | `address_label` | `varchar(100)` | No | — | `—` | — | Etiqueta con la que el usuario reconoce la dirección. |
| 4 | `recipient_name` | `varchar(150)` | Sí | — | `NULL` | — | Nombre de quien recibe. |
| 5 | `recipient_phone` | `varchar(25)` | Sí | — | `NULL` | — | Teléfono de contacto para la entrega. |
| 6 | `delivery_instructions` | `varchar(500)` | Sí | — | `NULL` | — | Indicaciones para el repartidor. |
| 7 | `latitude` | `decimal(10,7)` | Sí | — | `NULL` | — | Latitud geográfica; nula si no se geolocalizó. |
| 8 | `longitude` | `decimal(10,7)` | Sí | — | `NULL` | — | Longitud geográfica; nula si no se geolocalizó. |
| 9 | `is_default` | `tinyint(1)` | No | — | `0` | — | 1 si es la dirección predeterminada; 0 en caso contrario. |
| 10 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia de la dirección: 1 activa, 0 eliminada lógicamente. |
| 11 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de alta. |
| 12 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_addresses_users` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_coordinates`: ``(((`latitude` is null) and (`longitude` is null)) or ((`latitude` is not null) and (`longitude` is not null)))``
- `chk_latitude`: ``(`latitude` between -(90) and 90)``
- `chk_longitude`: ``(`longitude` between -(180) and 180)``

**Índices**

- `idx_user_addresses` — INDEX (`user_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- is_default marca la dirección preferida; no hay restricción que impida varias predeterminadas.
- CHECK de coordenadas: latitud y longitud ambas nulas o ambas presentes, con rangos válidos.
- Los componentes de la dirección viven en tbd_address_components.

### `tbd_address_components`

**Propósito.** Componentes clave-valor de una dirección (calle, número, colonia, ciudad, estado, código postal, país) con jerarquía opcional.

**Filas:** 35 · **Columnas:** 8 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** uk_address_component(`address_ID`, `ID`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `bigint unsigned · AUTO_INCREMENT` | No | PK · UK | `—` | — | Identificador del componente. |
| 2 | `address_ID` | `int unsigned` | No | UK · FK | `—` | `tb_user_addresses.ID` | Dirección a la que pertenece; FK a tb_user_addresses. |
| 3 | `value` | `varchar(255)` | No | — | `—` | — | Valor del componente (por ejemplo "Av. Benito Juárez"). |
| 4 | `component_type` | `varchar(50)` | No | — | `—` | — | Tipo de componente (Calle, Numero, Colonia, Ciudad, Estado, Codigo Postal, Pais). |
| 5 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del componente: 1 activo, 0 histórico. |
| 6 | `address_sup_ID` | `bigint unsigned` | Sí | FK | `NULL` | `tbd_address_components.ID` | Componente padre dentro de la misma dirección; auto-FK opcional. |
| 7 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 8 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_component_address` | `address_ID` | `tb_user_addresses`(`ID`) | RESTRICT | NO ACTION |
| `fk_component_parent` | `address_ID`, `address_sup_ID` | `tbd_address_components`(`address_ID`, `ID`) | RESTRICT | NO ACTION |

**Índices**

- `idx_address_parent` — INDEX (`address_ID`, `address_sup_ID`)
- `PRIMARY` — UNIQUE (`ID`)
- `uk_address_component` — UNIQUE (`address_ID`, `ID`)

**Notas**

- UNIQUE (address_ID, ID) permite que la auto-FK jerárquica identifique el componente padre dentro de la misma dirección.
- ON DELETE RESTRICT impide borrar una dirección con componentes.
- component_type es texto libre; los valores observados son Calle, Numero, Colonia, Ciudad, Estado, Codigo Postal y Pais.

### `tb_shipments`

**Propósito.** Envíos de un pedido, con transportista, guía, costo y fechas de tránsito y entrega.

**Filas:** 5 · **Columnas:** 13 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID` · **Únicas:** uk_shipment_tracking(`carrier`, `tracking_number`)


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del envío. |
| 2 | `buyer_order_ID` | `int unsigned` | No | FK | `—` | `tb_buyer_orders.ID` | Pedido enviado; FK a tb_buyer_orders. |
| 3 | `address_ID` | `int unsigned` | No | FK | `—` | `tb_user_addresses.ID` | Dirección de entrega; FK a tb_user_addresses. |
| 4 | `carrier` | `varchar(100)` | Sí | UK | `NULL` | — | Transportista (DHL, FedEx, Estafeta...). |
| 5 | `tracking_number` | `varchar(150)` | Sí | UK | `NULL` | — | Número de guía del transportista. |
| 6 | `shipping_cost` | `decimal(12,2)` | No | — | `0.00` | — | Costo del envío. |
| 7 | `shipment_status` | `enum('Pending','Preparing','Shipped','InTransit','Delivered','Failed','Returned')` | No | — | `Pending` | — | Estado: Pending, Preparing, Shipped, InTransit, Delivered, Failed o Returned. |
| 8 | `shipped_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de salida. |
| 9 | `estimated_delivery_date` | `datetime` | Sí | — | `NULL` | — | Fecha estimada de entrega. |
| 10 | `delivered_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de entrega confirmada. |
| 11 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del envío: 1 activo, 0 anulado. |
| 12 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 13 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_shipments_address` | `address_ID` | `tb_user_addresses`(`ID`) | NO ACTION | NO ACTION |
| `fk_shipments_order` | `buyer_order_ID` | `tb_buyer_orders`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_shipment_cost`: ``(`shipping_cost` >= 0)``

**Índices**

- `idx_shipment_address` — INDEX (`address_ID`)
- `idx_shipment_order` — INDEX (`buyer_order_ID`)
- `PRIMARY` — UNIQUE (`ID`)
- `uk_shipment_tracking` — UNIQUE (`carrier`, `tracking_number`)

**Notas**

- UNIQUE (carrier, tracking_number) evita duplicar una guía del mismo transportista.
- Un pedido puede tener varios envíos: el principal y los reenvíos por devolución.
- CHECK shipping_cost >= 0.

## 10. Posventa

Devoluciones, cancelaciones, sus artículos y los reembolsos que las liquidan.

**5 tablas · 59 columnas · 8 filas · 12 FK · 7 CHECK.**

### `tb_returns`

**Propósito.** Solicitudes de devolución por pedido y artículo, con cantidad, motivo y ciclo de estados.

**Filas:** 1 · **Columnas:** 14 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la devolución. |
| 2 | `buyer_order_ID` | `int unsigned` | No | FK | `—` | `tb_buyer_orders.ID` | Pedido de origen; FK a tb_buyer_orders. |
| 3 | `order_item_ID` | `int unsigned` | No | FK | `—` | `tbd_order_items.ID` | Línea de pedido devuelta; FK a tbd_order_items. |
| 4 | `user_ID` | `int` | No | FK | `—` | `tb_users.ID` | Usuario que solicita la devolución; FK a tb_users. |
| 5 | `quantity` | `int unsigned` | No | — | `1` | — | Piezas devueltas; mayor que cero. |
| 6 | `return_reason` | `varchar(500)` | No | — | `—` | — | Motivo expresado por el cliente. |
| 7 | `return_status` | `enum('Requested','Authorized','Rejected','InTransit','Received','Inspected','Completed')` | No | — | `Requested` | — | Estado: Requested, Authorized, Rejected, InTransit, Received, Inspected o Completed. |
| 8 | `requested_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la solicitud. |
| 9 | `received_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora en que se recibió el artículo. |
| 10 | `resolved_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de resolución. |
| 11 | `resolution_notes` | `text` | Sí | — | `NULL` | — | Notas de la resolución. |
| 12 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 cancelado lógicamente. |
| 13 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 14 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_returns_item` | `order_item_ID` | `tbd_order_items`(`ID`) | NO ACTION | NO ACTION |
| `fk_returns_order` | `buyer_order_ID` | `tb_buyer_orders`(`ID`) | NO ACTION | NO ACTION |
| `fk_returns_user` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_return_quantity`: ``(`quantity` > 0)``

**Índices**

- `idx_return_item` — INDEX (`order_item_ID`)
- `idx_return_order` — INDEX (`buyer_order_ID`)
- `idx_return_user` — INDEX (`user_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- order_item_ID identifica exactamente la línea devuelta.
- CHECK quantity > 0.
- El detalle por artículo se guarda en tbd_return_items.

### `tbd_return_items`

**Propósito.** Detalle de los artículos incluidos en una devolución, con cantidad, importe y condición física.

**Filas:** 1 · **Columnas:** 10 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del artículo devuelto. |
| 2 | `return_ID` | `int unsigned` | No | FK | `—` | `tb_returns.ID` | Devolución a la que pertenece; FK a tb_returns. |
| 3 | `order_item_ID` | `int unsigned` | No | FK | `—` | `tbd_order_items.ID` | Línea de pedido devuelta; FK a tbd_order_items. |
| 4 | `quantity` | `int unsigned` | No | — | `1` | — | Piezas devueltas de esa línea. |
| 5 | `unit_amount` | `decimal(12,2)` | No | — | `0.00` | — | Importe unitario reconocido para el reembolso. |
| 6 | `item_reason` | `varchar(500)` | Sí | — | `NULL` | — | Motivo específico del artículo. |
| 7 | `item_condition` | `enum('Unknown','New','Opened','Damaged')` | No | — | `Unknown` | — | Condición al recibirlo: Unknown, New, Opened o Damaged. |
| 8 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 descartado. |
| 9 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 10 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_return_items_order_item` | `order_item_ID` | `tbd_order_items`(`ID`) | NO ACTION | NO ACTION |
| `fk_return_items_return` | `return_ID` | `tb_returns`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_return_items_amount`: ``(`unit_amount` >= 0)``
- `chk_return_items_quantity`: ``(`quantity` > 0)``

**Índices**

- `idx_return_items_order_item` — INDEX (`order_item_ID`)
- `idx_return_items_return` — INDEX (`return_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- item_condition documenta el estado del artículo recibido (Unknown, New, Opened, Damaged).
- CHECK quantity > 0 y unit_amount >= 0.

### `tb_cancellations`

**Propósito.** Cancelaciones de pedido (totales o parciales) con motivo, estado y fechas de solicitud y resolución.

**Filas:** 2 · **Columnas:** 11 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador de la cancelación. |
| 2 | `buyer_order_ID` | `int unsigned` | No | FK | `—` | `tb_buyer_orders.ID` | Pedido cancelado; FK a tb_buyer_orders. |
| 3 | `user_ID` | `int` | No | FK | `—` | `tb_users.ID` | Usuario que solicita la cancelación; FK a tb_users. |
| 4 | `cancellation_reason` | `varchar(500)` | No | — | `—` | — | Motivo de la cancelación. |
| 5 | `cancellation_status` | `enum('Requested','Approved','Rejected','Completed')` | No | — | `Requested` | — | Estado: Requested, Approved, Rejected o Completed. |
| 6 | `requested_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la solicitud. |
| 7 | `resolved_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de resolución. |
| 8 | `resolution_notes` | `text` | Sí | — | `NULL` | — | Notas de la resolución. |
| 9 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 descartado. |
| 10 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 11 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_cancellations_order` | `buyer_order_ID` | `tb_buyer_orders`(`ID`) | NO ACTION | NO ACTION |
| `fk_cancellations_user` | `user_ID` | `tb_users`(`ID`) | NO ACTION | NO ACTION |

**Índices**

- `idx_cancellation_order` — INDEX (`buyer_order_ID`)
- `idx_cancellation_user` — INDEX (`user_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- Puede referirse a un pedido completo o a artículos concretos mediante tbd_cancellation_items.
- Un reembolso puede originarse en una cancelación (tb_refunds.cancellation_ID).

### `tbd_cancellation_items`

**Propósito.** Artículos afectados por una cancelación, con cantidad e importe a descontar del pedido.

**Filas:** 2 · **Columnas:** 9 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del artículo cancelado. |
| 2 | `cancellation_ID` | `int unsigned` | No | FK | `—` | `tb_cancellations.ID` | Cancelación a la que pertenece; FK a tb_cancellations. |
| 3 | `order_item_ID` | `int unsigned` | No | FK | `—` | `tbd_order_items.ID` | Línea de pedido cancelada; FK a tbd_order_items. |
| 4 | `quantity` | `int unsigned` | No | — | `1` | — | Piezas canceladas. |
| 5 | `unit_amount` | `decimal(12,2)` | No | — | `0.00` | — | Importe unitario que se descuenta del pedido. |
| 6 | `item_reason` | `varchar(500)` | Sí | — | `NULL` | — | Motivo específico del artículo. |
| 7 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 descartado. |
| 8 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 9 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_cancellation_items_cancellation` | `cancellation_ID` | `tb_cancellations`(`ID`) | NO ACTION | NO ACTION |
| `fk_cancellation_items_order_item` | `order_item_ID` | `tbd_order_items`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_cancellation_items_amount`: ``(`unit_amount` >= 0)``
- `chk_cancellation_items_quantity`: ``(`quantity` > 0)``

**Índices**

- `idx_cancellation_items_cancellation` — INDEX (`cancellation_ID`)
- `idx_cancellation_items_order_item` — INDEX (`order_item_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- Permite cancelaciones parciales: solo se enumeran las líneas canceladas.
- CHECK quantity > 0 y unit_amount >= 0.

### `tb_refunds`

**Propósito.** Reembolsos asociados a un pago y originados por una cancelación, una devolución o ambas.

**Filas:** 2 · **Columnas:** 15 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int unsigned · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del reembolso. |
| 2 | `payment_ID` | `int unsigned` | No | FK | `—` | `tb_payments.ID` | Pago reembolsado; FK a tb_payments. |
| 3 | `cancellation_ID` | `int unsigned` | Sí | FK | `NULL` | `tb_cancellations.ID` | Cancelación que origina el reembolso; FK opcional. |
| 4 | `return_ID` | `int unsigned` | Sí | FK | `NULL` | `tb_returns.ID` | Devolución que origina el reembolso; FK opcional. |
| 5 | `amount` | `decimal(12,2)` | No | — | `—` | — | Importe reembolsado en MXN; mayor que cero. |
| 6 | `currency` | `char(3)` | No | — | `MXN` | — | Moneda ISO 4217; por defecto MXN. |
| 7 | `refund_reason` | `varchar(500)` | No | — | `—` | — | Motivo del reembolso. |
| 8 | `refund_status` | `enum('Requested','Approved','Processing','Completed','Rejected','Failed')` | No | — | `Requested` | — | Estado: Requested, Approved, Processing, Completed, Rejected o Failed. |
| 9 | `provider_reference` | `varchar(150)` | Sí | — | `NULL` | — | Referencia del reembolso en la pasarela. |
| 10 | `requested_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de la solicitud. |
| 11 | `processed_date` | `datetime` | Sí | — | `NULL` | — | Fecha y hora de procesamiento. |
| 12 | `resolution_notes` | `text` | Sí | — | `NULL` | — | Notas de la resolución. |
| 13 | `status` | `bit(1)` | No | — | `b'1'` | — | Vigencia del registro: 1 activo, 0 descartado. |
| 14 | `creation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora de creación. |
| 15 | `last_update` | `datetime · ON UPDATE CURRENT_TIMESTAMP` | Sí | — | `NULL` | — | Fecha y hora de la última modificación. |

**Claves foráneas**

| Restricción | Columnas | Referencia | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `fk_refunds_cancellation` | `cancellation_ID` | `tb_cancellations`(`ID`) | NO ACTION | NO ACTION |
| `fk_refunds_payment` | `payment_ID` | `tb_payments`(`ID`) | NO ACTION | NO ACTION |
| `fk_refunds_return` | `return_ID` | `tb_returns`(`ID`) | NO ACTION | NO ACTION |

**CHECK**

- `chk_refund_amount`: ``(`amount` > 0)``
- `chk_refund_origin`: ``((`cancellation_ID` is not null) or (`return_ID` is not null))``

**Índices**

- `idx_refund_cancellation` — INDEX (`cancellation_ID`)
- `idx_refund_payment` — INDEX (`payment_ID`)
- `idx_refund_return` — INDEX (`return_ID`)
- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- CHECK chk_refund_origin exige que cancellation_ID o return_ID no sean nulos: todo reembolso debe tener un origen.
- payment_ID siempre es obligatorio: el reembolso se aplica sobre un pago concreto.
- provider_reference permite conciliar el reembolso con la pasarela.

## 11. Auditoría

Bitácora única escrita por los 72 triggers de la base.

**1 tablas · 7 columnas · 84,146 filas · 0 FK · 0 CHECK.**

### `tb_logs`

**Propósito.** Bitácora de auditoría de toda la base. Los 72 triggers (3 por tabla) escriben aquí cada INSERT, UPDATE y DELETE.

**Filas:** 84,146 · **Columnas:** 7 · **Motor:** InnoDB · **Collation:** utf8mb4_0900_ai_ci

**PK:** `ID`


| # | Columna | Tipo | Nulo | Clave | Default | Referencia | Descripción |
|---:|---|---|:--:|---|---|---|---|
| 1 | `ID` | `int · AUTO_INCREMENT` | No | PK | `—` | — | Identificador del evento de auditoría. |
| 2 | `table_name` | `varchar(80)` | No | — | `—` | — | Nombre de la tabla modificada (texto, sin FK). |
| 3 | `table_operation` | `enum('Create','Read','Update','Delete')` | Sí | — | `NULL` | — | Tipo de operación registrada: Create, Read, Update o Delete. |
| 4 | `db_user` | `varchar(80)` | No | — | `—` | — | Cuenta de conexión que ejecutó la operación (por ejemplo app_web@localhost). |
| 5 | `operation_date` | `datetime` | No | — | `CURRENT_TIMESTAMP` | — | Fecha y hora del evento. |
| 6 | `operation_description` | `text` | No | — | `—` | — | Detalle legible de la operación, con las llaves y valores relevantes. |
| 7 | `operation_status` | `bit(1)` | Sí | — | `b'1'` | — | Resultado lógico del evento: 1 correcto, 0 con error. |

**Índices**

- `PRIMARY` — UNIQUE (`ID`)

**Notas**

- No tiene claves foráneas: registra el nombre de la tabla como texto.
- table_name guarda la tabla afectada y db_user la cuenta de conexión que ejecutó la operación.
- Es la fuente de las 23 vistas vw_trazabilidad_* y de las 6 vistas de trazabilidad de la Práctica 04.
- Con 84,146 filas es la tabla más grande del respaldo.

## 12. Vistas del esquema

El respaldo contiene 38 vistas: 9 de apoyo de la Práctica 04, 6 de trazabilidad de la práctica, 22 de trazabilidad heredadas y 1 de reporte recursivo.

### Vistas de la Práctica 04

| Vista | Columnas | Tablas fuente | Propósito |
|---|---:|---|---|
| `practica04_caso_1` | 27 | tb_carts, tb_products, tb_user_addresses, tbd_address_components, tbd_carts_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Caso 1 resuelto en 27 columnas: Compra exitosa sin modificaciones: usuario nuevo, 5 productos, tarjeta de débito y entrega en casa. |
| `practica04_caso_2` | 27 | tb_carts, tb_products, tb_user_addresses, tbd_address_components, tbd_carts_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Caso 2 resuelto en 27 columnas: Compra con detalles en el último pago, reclamación por producto dañado y reenvío. |
| `practica04_caso_3` | 27 | tb_carts, tb_products, tb_user_addresses, tbd_address_components, tbd_carts_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Caso 3 resuelto en 27 columnas: Compra exitosa con cancelación parcial, ajuste de la orden y reembolso parcial. |
| `practica04_caso_4` | 27 | tb_carts, tb_products, tb_user_addresses, tbd_address_components, tbd_carts_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Caso 4 resuelto en 27 columnas: Compra exitosa del mismo proveedor con entrega en el punto de recolección. |
| `practica04_caso_5` | 27 | tb_carts, tb_products, tb_user_addresses, tbd_address_components, tbd_carts_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Caso 5 resuelto en 27 columnas: Compra fallida por falta de inventario, cancelación y reasignación del cupón. |
| `practica04_casos` | 16 | — | Índice de los 5 casos: descripción y todos los IDs generados (carrito, pedido, pago, envío, cancelación, devolución, reembolso, transacción). |
| `practica04_contexto` | 22 | tb_payment_transactions, tb_payments, tb_people, tb_products, tb_shipments, tb_user_addresses, tb_users, tbc_payment_methods, tbd_address_components, tbd_order_items, tbd_produtcs_users_providers, tbd_user_payment_methods | Contexto de negocio por caso: credenciales, persona, tipo de usuario (Cliente/Proveedor), producto, pago, envío y dirección. 22 columnas fuera del contrato de 27. |
| `practica04_ids` | 16 | tb_cancellations, tb_carts, tb_payment_transactions, tb_payments, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_order_items, tbd_user_payment_methods | Resolver de IDs por caso: carrito, pedido, pago, línea de pedido, envío, dirección, cancelación, devolución, reembolso, transacción y método guardado. |
| `practica04_pasos` | 7 | tb_buyer_orders, tb_cancellations, tb_carts, tb_payment_transactions, tb_payments, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tbd_cancellation_items, tbd_carts_items, tbd_return_items, tbd_user_payment_methods | Guion paso a paso de los 5 casos: caso, orden, operación, detalle, resultado, fecha y consulta SQL. |
| `vw_practica04_caso_1` | 8 | tb_buyer_orders, tb_cancellations, tb_carts, tb_logs, tb_payment_transactions, tb_payments, tb_people, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_address_components, tbd_cancellation_items, tbd_carts_items, tbd_order_items, tbd_produtcs_users_providers, tbd_return_items, tbd_user_payment_methods | Trazabilidad del caso 1 en 8 columnas exactas, leída de tb_logs. |
| `vw_practica04_caso_2` | 8 | tb_buyer_orders, tb_cancellations, tb_carts, tb_logs, tb_payment_transactions, tb_payments, tb_people, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_address_components, tbd_cancellation_items, tbd_carts_items, tbd_order_items, tbd_produtcs_users_providers, tbd_return_items, tbd_user_payment_methods | Trazabilidad del caso 2 en 8 columnas exactas, leída de tb_logs. |
| `vw_practica04_caso_3` | 8 | tb_buyer_orders, tb_cancellations, tb_carts, tb_logs, tb_payment_transactions, tb_payments, tb_people, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_address_components, tbd_cancellation_items, tbd_carts_items, tbd_order_items, tbd_produtcs_users_providers, tbd_return_items, tbd_user_payment_methods | Trazabilidad del caso 3 en 8 columnas exactas, leída de tb_logs. |
| `vw_practica04_caso_4` | 8 | tb_buyer_orders, tb_cancellations, tb_carts, tb_logs, tb_payment_transactions, tb_payments, tb_people, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_address_components, tbd_cancellation_items, tbd_carts_items, tbd_order_items, tbd_produtcs_users_providers, tbd_return_items, tbd_user_payment_methods | Trazabilidad del caso 4 en 8 columnas exactas, leída de tb_logs. |
| `vw_practica04_caso_5` | 8 | tb_buyer_orders, tb_cancellations, tb_carts, tb_logs, tb_payment_transactions, tb_payments, tb_people, tb_products, tb_refunds, tb_returns, tb_shipments, tb_user_addresses, tb_users, tbd_address_components, tbd_cancellation_items, tbd_carts_items, tbd_order_items, tbd_produtcs_users_providers, tbd_return_items, tbd_user_payment_methods | Trazabilidad del caso 5 en 8 columnas exactas, leída de tb_logs. |
| `vw_practica04_trazabilidad_general` | 8 | — | UNION de las 5 trazas de caso; 8 columnas y una fila por evento registrado en tb_logs. |

### Vistas de trazabilidad (heredadas)

| Vista | Columnas | Tablas fuente | Propósito |
|---|---:|---|---|
| `vw_trazabilidad_address_components` | 14 | tb_logs, tbd_address_components | Trazabilidad de address_components: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_buyer_orders` | 15 | tb_buyer_orders, tb_logs, tb_users | Trazabilidad de buyer_orders: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_cancellation_items` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_cancellations` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_carts` | 12 | tb_carts, tb_logs, tb_users | Trazabilidad de carts: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_carts_items` | 14 | tb_carts, tb_logs, tb_products, tb_users, tbd_carts_items, tbd_produtcs_users_providers | Trazabilidad de carts_items: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_categories` | 13 | tb_logs, tbc_categories | Trazabilidad de categories: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_order_items` | 18 | tb_buyer_orders, tb_logs, tb_products, tb_users, tbd_order_items | Trazabilidad de order_items: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_payment_methods` | 11 | tb_logs, tbc_payment_methods | Trazabilidad de payment_methods: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_people` | 18 | tb_logs, tb_people | Trazabilidad de people: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_productos` | 13 | tb_logs, tb_products | Trazabilidad de productos: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_products_categories` | 12 | tb_logs, tb_products, tbc_categories, tbd_products_categories | Trazabilidad de products_categories: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_products_users_providers` | 15 | tb_logs, tb_products, tb_users, tbd_produtcs_users_providers | Trazabilidad de products_users_providers: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_refunds` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_returns` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_shipments` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_tb_payment_transactions` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_tb_payments` ⚠️ | 7 | — | Vista marcador (placeholder): devuelve una sola fila sintética de literales 1 y no consulta la tabla real. Deuda técnica heredada. |
| `vw_trazabilidad_user_addresses` | 18 | tb_logs, tb_user_addresses | Trazabilidad de user_addresses: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_user_payment_methods` | 20 | tb_logs, tb_users, tbc_payment_methods, tbd_user_payment_methods | Trazabilidad de user_payment_methods: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_users` | 13 | tb_logs, tb_users | Trazabilidad de users: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |
| `vw_trazabilidad_users_wishlist_products` | 13 | tb_logs, tb_products, tb_users, tbd_users_wishlist_products | Trazabilidad de users_wishlist_products: une la fila vigente con sus eventos de tb_logs (log_id, operación, usuario, descripción, fecha y estado). |

### Otras vistas

| Vista | Columnas | Tablas fuente | Propósito |
|---|---:|---|---|
| `vw_total_products_by_category` | 6 | tb_products, tbc_categories, tbd_products_categories | Recorrido recursivo de la jerarquía de categorías con el total de productos por categoría y sus subcategorías (6 columnas). |

> ⚠️ = vista marcador: devuelve una sola fila de literales y no lee la tabla que nombra.

### Contrato de 27 columnas de la Práctica 04

Las vistas `practica04_caso_1` a `practica04_caso_5` exponen exactamente estas columnas, en este orden:

```text
caso, usuario_registro, nombre_usuario, email, contrasena, rol, fecha_registro, id_producto, nombre_producto, cantidad, precio_unitario, subtotal, metodo_pago, banco, numero_tarjeta, titular, fecha_pago, id_transaccion, estado_transaccion, id_envio, estado_envio, direccion, operacion, detalle_operacion, resultado, fecha_operacion, consulta
```

### Contrato de 8 columnas de trazabilidad

Las vistas `vw_practica04_caso_1` a `vw_practica04_caso_5` y `vw_practica04_trazabilidad_general` exponen exactamente estas columnas:

```text
usuario_ejecutor, conexion_bd, rol, fecha_evento, tabla_modificada, operacion, detalle_evento, Registro
```

## 13. Triggers de auditoría

Hay 72 triggers AFTER, tres por cada una de las 24 tablas de negocio. Todos escriben en `tb_logs` y registran el nombre de su propia tabla en `table_name`.

| Tabla auditada | AFTER INSERT | AFTER UPDATE | AFTER DELETE |
|---|---|---|---|
| `tb_buyer_orders` | `trg_buyer_orders_after_insert` | `trg_buyer_orders_after_update` | `trg_buyer_orders_after_delete` |
| `tb_cancellations` | `trg_cancellations_after_insert` | `trg_cancellations_after_update` | `trg_cancellations_after_delete` |
| `tb_carts` | `trg_carts_after_insert` | `trg_carts_after_update` | `trg_carts_after_delete` |
| `tb_payment_methods` | `trg_payment_methods_ai` | `trg_payment_methods_au` | `trg_payment_methods_ad` |
| `tb_payment_transactions` | `trg_payment_transactions_ai` | `trg_payment_transactions_au` | `trg_payment_transactions_ad` |
| `tb_payments` | `trg_payments_ai` | `trg_payments_au` | `trg_payments_ad` |
| `tb_people` | `trg_people_after_insert` | `trg_people_after_update` | `trg_people_after_delete` |
| `tb_products` | `trg_products_after_insert` | `trg_products_after_update` | `trg_products_after_delete` |
| `tb_refunds` | `trg_refunds_after_insert` | `trg_refunds_after_update` | `trg_refunds_after_delete` |
| `tb_returns` | `trg_returns_after_insert` | `trg_returns_after_update` | `trg_returns_after_delete` |
| `tb_shipments` | `trg_shipments_after_insert` | `trg_shipments_after_update` | `trg_shipments_after_delete` |
| `tb_user_addresses` | `trg_addresses_after_insert` | `trg_addresses_after_update` | `trg_addresses_after_delete` |
| `tb_users` | `tgr_users_after_insert` | `tgr_users_after_update` | `tgr_users_after_delete` |
| `tbc_categories` | `trg_categories_after_insert` | `trg_categories_after_update` | `trg_categories_after_delete` |
| `tbc_payment_methods` | `trg_payment_methods_after_insert` | `trg_payment_methods_after_update` | `trg_payment_methods_after_delete` |
| `tbd_address_components` | `trg_address_components_after_insert` | `trg_address_components_after_update` | `trg_address_components_after_delete` |
| `tbd_cancellation_items` | `trg_cancellation_items_ai` | `trg_cancellation_items_au` | `trg_cancellation_items_ad` |
| `tbd_carts_items` | `trg_carts_items_after_insert` | `trg_carts_items_after_update` | `trg_carts_items_after_delete` |
| `tbd_order_items` | `trg_order_items_after_insert` | `trg_order_items_after_update` | `trg_order_items_after_delete` |
| `tbd_products_categories` | `trg_products_categories_after_insert` | `trg_products_categories_after_update` | `trg_products_categories_after_delete` |
| `tbd_produtcs_users_providers` | `trg_products_users_providers_after_insert` | `trg_products_users_providers_after_update` | `trg_products_users_providers_after_delete` |
| `tbd_return_items` | `trg_return_items_ai` | `trg_return_items_au` | `trg_return_items_ad` |
| `tbd_user_payment_methods` | `trg_user_payment_methods_after_insert` | `trg_user_payment_methods_after_update` | `trg_user_payment_methods_after_delete` |
| `tbd_users_wishlist_products` | `trg_users_wishlist_products_after_insert` | `trg_users_wishlist_products_after_update` | `trg_users_wishlist_products_after_delete` |

Convención de nombres: `trg_<tabla>_after_<evento>`. `tb_logs` queda fuera para evitar recursión.

## 14. Restricciones CHECK

| Tabla | Dominio | Nombre | Expresión |
|---|---|---|---|
| `tb_buyer_orders` | Pedidos | `tb_buyer_orders_chk_1` | ``(`subtotal` >= 0)`` |
| `tb_buyer_orders` | Pedidos | `tb_buyer_orders_chk_2` | ``(`shipping_cost` >= 0)`` |
| `tb_payment_methods` | Pagos y métodos | `chk_payment_methods_amount` | ``(`amount` > 0)`` |
| `tb_payment_transactions` | Pagos y métodos | `chk_transaction_amount` | ``(`amount` >= 0)`` |
| `tb_payments` | Pagos y métodos | `chk_payment_amount` | ``(`amount` > 0)`` |
| `tb_refunds` | Posventa | `chk_refund_amount` | ``(`amount` > 0)`` |
| `tb_refunds` | Posventa | `chk_refund_origin` | ``((`cancellation_ID` is not null) or (`return_ID` is not null))`` |
| `tb_returns` | Posventa | `chk_return_quantity` | ``(`quantity` > 0)`` |
| `tb_shipments` | Direcciones y envíos | `chk_shipment_cost` | ``(`shipping_cost` >= 0)`` |
| `tb_user_addresses` | Direcciones y envíos | `chk_coordinates` | ``(((`latitude` is null) and (`longitude` is null)) or ((`latitude` is not null) and (`longitude` is not null)))`` |
| `tb_user_addresses` | Direcciones y envíos | `chk_latitude` | ``(`latitude` between -(90) and 90)`` |
| `tb_user_addresses` | Direcciones y envíos | `chk_longitude` | ``(`longitude` between -(180) and 180)`` |
| `tbd_cancellation_items` | Posventa | `chk_cancellation_items_amount` | ``(`unit_amount` >= 0)`` |
| `tbd_cancellation_items` | Posventa | `chk_cancellation_items_quantity` | ``(`quantity` > 0)`` |
| `tbd_carts_items` | Carrito | `chk_cart_quantity` | ``(`quantity` > 0)`` |
| `tbd_order_items` | Pedidos | `chk_order_items_quantity` | ``(`quantity` > 0)`` |
| `tbd_order_items` | Pedidos | `chk_order_items_unit_price` | ``(`unit_price` >= 0)`` |
| `tbd_return_items` | Posventa | `chk_return_items_amount` | ``(`unit_amount` >= 0)`` |
| `tbd_return_items` | Posventa | `chk_return_items_quantity` | ``(`quantity` > 0)`` |

## 15. Práctica 04: casos y roles por etapa

Los cinco casos simulados se resuelven con vistas sobre el esquema real:

| Caso | Descripción |
|---|---|
| 1 | Compra exitosa sin modificaciones: usuario nuevo, 5 productos, tarjeta de débito y entrega en casa. |
| 2 | Compra con detalles en el último pago, reclamación por producto dañado y reenvío. |
| 3 | Compra exitosa con cancelación parcial, ajuste de la orden y reembolso parcial. |
| 4 | Compra exitosa del mismo proveedor con entrega en el punto de recolección. |
| 5 | Compra fallida por falta de inventario, cancelación y reasignación del cupón. |

La columna `rol` de las vistas de resultado no es una columna de `tb_users`: se deriva del rol de MySQL activo en cada etapa del proceso.

| Etapa del proceso | Rol proyectado | Ejemplo de tablas |
|---|---|---|
| Registro de usuario | `user_not_registered` | `tb_users`, `tb_people` |
| Carrito, direcciones y métodos de pago | `common` | `tb_carts`, `tbd_carts_items`, `tb_user_addresses`, `tbd_user_payment_methods` |
| Pedido, pagos, envíos, devoluciones, reembolsos y cancelaciones | `buyer` | `tb_buyer_orders`, `tb_payments`, `tb_shipments`, `tb_returns`, `tb_refunds`, `tb_cancellations` |
| Productos y proveedores | `seller` | `tb_products`, `tbd_produtcs_users_providers` |

## 16. Verificación de cobertura

El diccionario se generó desde los metadatos reales de la base restaurada, no desde el texto del respaldo:

| Comprobación | Resultado |
|---|---|
| Tablas documentadas | 25 / 25 |
| Columnas documentadas | 227 / 227 |
| Descripciones de columna | 227 / 227 |
| FK documentadas | 38 / 38 (40 columnas) |
| CHECK documentados | 19 / 19 |
| Triggers documentados | 72 / 72 |
| Vistas documentadas | 38 / 38 |
| Filas contadas | 114,570 |

**Método.** Se copió el respaldo, se renombró la base a `db_p04_ref`, se restauró en el servidor local y se consultó `information_schema` (`TABLES`, `COLUMNS`, `STATISTICS`, `KEY_COLUMN_USAGE`, `REFERENTIAL_CONSTRAINTS`, `CHECK_CONSTRAINTS`, `TRIGGERS`, `VIEWS`). `db_test_7b` no se modificó.

