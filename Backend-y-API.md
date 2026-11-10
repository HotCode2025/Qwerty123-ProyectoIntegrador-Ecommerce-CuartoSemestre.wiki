# Backend y API

Paquete base: `ar.com.goldenpoint`.

| Paquete | Contenido |
|---|---|
| `controlador` | Controladores REST |
| `servicio` / `servicio.impl` | Interfaces (`I...Servicio`) y sus implementaciones, más `CalculadoraCarrito`, `CorreoServicio` y `AlmacenImagenesServicio` |
| `repositorio` | Repositorios JPA y `EspecificacionesProducto` (filtros dinámicos) |
| `modelo.entidad` / `modelo.enumeracion` | Entidades y enums |
| `modelo.dto` / `modelo.mapeador` | DTOs de solicitud y respuesta, y mapeadores |
| `seguridad` | `TokenServicio` (JWT) y manejo de errores 401/403 |
| `configuracion` | Seguridad, CORS, OpenAPI, propiedades y `CargadorDatos` (datos iniciales) |
| `evento` | Eventos de pedido pagado y stock repuesto, y su oyente de notificaciones |
| `excepcion` | `ExcepcionNegocio`, `RecursoNoEncontradoExcepcion`, `ErrorApi` y el manejador global |

## Seguridad

- Autenticación con **JWT**. El token lleva el claim `rol` (`CLIENTE` o `ADMIN`).
- Públicas: registro e ingreso, `GET` de productos, catálogo y tienda, cotización del carrito, avisos de stock, webhook de pagos y Swagger.
- `/api/v1/admin/**` solo para `ADMIN`. El resto requiere estar logueado.

## Endpoints

Base: `/api/v1`

### Públicos y de clientes

| Método | Ruta | Qué hace | Acceso |
|---|---|---|---|
| POST | `/autenticacion/registro` | Crear cuenta | Público |
| POST | `/autenticacion/ingreso` | Iniciar sesión (devuelve el token) | Público |
| GET | `/autenticacion/perfil` | Datos del usuario logueado | Logueado |
| GET | `/productos` | Buscar con filtros, orden y paginado | Público |
| GET | `/productos/{id}` | Ficha de un producto | Público |
| GET | `/catalogo/filtros` | Deportes, categorías, marcas y talles para filtrar | Público |
| GET | `/tienda/ajustes` | Costo de envío, envío gratis y recargo | Público |
| POST | `/carrito/cotizacion` | Calcular el total del carrito en el servidor | Público |
| POST | `/avisos-stock` | Pedir aviso por mail cuando vuelva un talle | Público |
| POST | `/pedidos` | Crear pedido y preferencia de Mercado Pago | Logueado |
| GET | `/pedidos/mios` | Historial de pedidos | Logueado |
| GET | `/pedidos/{id}` | Detalle de un pedido propio | Logueado |
| POST | `/pagos/confirmar` | Confirmar el pago al volver de Mercado Pago | Logueado |
| POST | `/pagos/webhook` | Notificación de Mercado Pago | Público (firmado) |

### Administración (`ADMIN`)

| Método | Ruta | Qué hace |
|---|---|---|
| GET / POST | `/admin/productos` | Buscar / crear productos |
| GET / PUT / DELETE | `/admin/productos/{id}` | Ver / editar / eliminar |
| PUT | `/admin/productos/{id}/stock` | Actualizar stock por talle |
| POST | `/admin/productos/{id}/imagen` | Subir foto (multipart, a Cloudinary) |
| GET / POST | `/admin/marcas` | Listar / crear marcas |
| PUT / DELETE | `/admin/marcas/{id}` | Editar / borrar marca |
| GET / POST | `/admin/categorias` | Listar / crear categorías |
| PUT / DELETE | `/admin/categorias/{id}` | Editar / borrar categoría |
| GET | `/admin/pedidos` | Buscar pedidos con filtros |
| PATCH | `/admin/pedidos/{id}/estado` | Avanzar el estado de un pedido |
| GET | `/admin/usuarios` | Buscar usuarios |
| PATCH | `/admin/usuarios/{id}/habilitado` | Habilitar o deshabilitar un usuario |
| GET / PUT | `/admin/ajustes` | Ver / cambiar los ajustes de la tienda |
