# Base de datos

MySQL 8. Las tablas las crea JPA a partir de las entidades; `CargadorDatos` carga talles, un catálogo de prueba y el administrador la primera vez.

## Tablas

| Tabla | Campos principales | Relaciones |
|---|---|---|
| `usuarios` | nombre, apellido, email, contraseña (hash), teléfono, rol, fecha de creación | — |
| `marcas` | nombre | — |
| `categorias` | nombre, tipo de talle | — |
| `talles` | tipo de talle, etiqueta (únicos juntos) | — |
| `productos` | nombre, descripción, precio, precio de oferta, precio final, deporte, imagen, personalizable, destacado | categoría, marca |
| `stock_productos` | cantidad (único por producto + talle) | producto, talle |
| `pedidos` | estado, subtotal, recargo de personalización, costo de envío, total, dirección de envío, ids de Mercado Pago | usuario |
| `items_pedido` | cantidad, precio y recargo unitario, nombre y número personalizados | pedido, producto, talle |
| `avisos_stock` | email, notificado | producto, talle |
| `ajustes_tienda` | costo de envío, envío gratis desde, recargo de personalización | — |

## Enums

| Enum | Valores |
|---|---|
| `Rol` | CLIENTE, ADMIN |
| `Deporte` | FUTBOL (pelotas N° 3 a 5), BASQUET (N° 6 y 7), PADEL |
| `TipoTalle` | ROPA (S a XXL), CALZADO (35 a 46), PELOTA (N° 3 a 7), UNICO |
| `EstadoPedido` | PENDIENTE_PAGO → PAGADO → EN_PREPARACION → ENVIADO → ENTREGADO, o CANCELADO |
| `OrdenProducto` | RECIENTES, PRECIO_ASC, PRECIO_DESC, NOMBRE (el precio es el final, con oferta si tiene) |

## Migraciones

En `backend/migraciones/`, se corren **en orden de nombre**, una sola vez por base y **antes** de publicar el código que las necesita (Render valida la base al arrancar):

1. `2026-10-18_nombres_en_espanol.sql` — pasa tablas y columnas de inglés a español copiando los datos.
2. `2026-10-18_ajustes_y_ofertas.sql` — crea `ajustes_tienda` y agrega `precio_oferta` a `productos`.
3. `2026-10-19_talles_de_pelota.sql` — deja a cada pelota solo los talles de su deporte (fútbol N° 3 a 5, básquet N° 6 y 7), sin perder stock.

El diagrama del modelo está en `docs/diagramas/13_6_modelo_de_datos.png`.
