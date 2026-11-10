# Pruebas

Las pruebas funcionales se documentaron con capturas de pantalla en `docs/pruebas con capturas de pantalla/`:

| Documento | Qué se probó | Issue |
|---|---|---|
| Pruebas funcionales de la tienda | Registro e ingreso, filtros y búsqueda del catálogo, talle sin stock y aviso de reposición, validación de la personalización, envío gratis y compra grupal con distintos nombres | #40 |
| Pruebas de compra con Mercado Pago | Compra completa: catálogo, carrito con personalización, login, envío, pago con tarjeta y cuotas, resultado en la tienda y pedido pagado en Mis pedidos | #41 |
| Pruebas del panel de administración | Listado de pedidos, filtro de pendientes de pago, detalle de un pedido y productos | #42 |

## Prueba en producción

Compra aprobada cerrando Mercado Pago sin volver al sitio: el pedido quedó **Pagado** gracias al webhook y llegó el mail de confirmación.

## Tests automáticos

`backend/src/test` tiene el test de arranque de la aplicación:

```bash
cd backend
./mvnw test
```
