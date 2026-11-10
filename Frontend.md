# Frontend

React 19 + Vite + React Router 7, con estilos en CSS Modules y `oxlint` como linter. Código en `frontend/src/`.

## Carpetas

| Carpeta | Contenido |
|---|---|
| `api/` | Cliente HTTP (`cliente.js`) y un archivo por recurso: autenticación, productos, pedidos, tienda, admin |
| `contexto/` | Proveedores de **autenticación** (sesión con JWT), **carrito** (guardado en el navegador) y **ajustes** de la tienda |
| `hooks/` | `useCotizacionCarrito`: pide al servidor el total del carrito |
| `componentes/` | Encabezado, pie, plantillas (tienda y admin), tarjeta de producto, barra de envío gratis, resumen de compra, pasos del pedido, etiqueta de estado, diálogo de confirmación, aviso de servidor dormido, etc. |
| `paginas/` y `paginas/admin/` | Pantallas de la tienda y del panel |
| `utilidades/` | Formato de precios y fechas, deportes, provincias, pedidos |
| `estilos/` | Estilos globales |

## Rutas de la tienda

| Ruta | Pantalla |
|---|---|
| `/` | Inicio con destacados y deportes |
| `/catalogo` | Catálogo con búsqueda, filtros, orden y paginado |
| `/producto/:id` | Ficha con talles, personalización y aviso de stock |
| `/carrito` | Carrito con cotización y barra de envío gratis |
| `/finalizar-compra` | Dirección de envío y pago con Mercado Pago |
| `/pago/resultado` | Resultado del pago |
| `/ingresar` | Ingresar o crear cuenta |
| `/mis-pedidos` y `/mis-pedidos/:id` | Historial y detalle de pedidos |
| `*` | Página 404 |

## Rutas del panel (`/admin`)

| Ruta | Pantalla |
|---|---|
| `pedidos` y `pedidos/:id` | Pedidos con filtros y avance de estado |
| `productos` y `productos/:id` | Productos con foto, stock y ofertas |
| `catalogo` | Marcas y categorías |
| `usuarios` | Usuarios |
| `ajustes` | Ajustes de la tienda |

`vercel.json` redirige todas las rutas a `index.html` para que recargar `/producto/3` no dé 404.
