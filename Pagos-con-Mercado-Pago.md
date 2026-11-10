# Pagos con Mercado Pago

Se usa **Checkout Pro** en modo de prueba.

## Flujo

1. El cliente confirma la compra en `/finalizar-compra`.
2. El backend crea el pedido en estado `PENDIENTE_PAGO` y una **preferencia** de Mercado Pago (`POST /api/v1/pedidos`).
3. El cliente paga en Mercado Pago.
4. El pedido pasa a `PAGADO` por cualquiera de estos dos caminos:
   - al volver al sitio, `/pago/resultado` llama a `POST /api/v1/pagos/confirmar`;
   - aunque el cliente cierre la pestaña, Mercado Pago avisa al **webhook** `POST /api/v1/pagos/webhook`, firmado con `MP_WEBHOOK_SECRET`.
5. Al quedar pagado se dispara `PedidoPagadoEvento` y se manda el mail de confirmación por Brevo.

El diagrama está en `docs/diagramas/13_7_flujo_del_pago.png`.

## Cuentas de prueba

Se crean en Mercado Pago Developers → *Cuentas de prueba*:

| Cuenta | Para qué |
|---|---|
| **Vendedor** | Es la tienda. Su Access Token va en `MP_ACCESS_TOKEN`. |
| **Comprador** | Es el cliente. Con ella se inicia sesión en Mercado Pago al pagar. |

Para pagar: abrir el link de pago en una ventana de incógnito e ingresar con la cuenta **Comprador**. Con tarjeta de prueba, el nombre del titular define el resultado: `APRO` aprueba y `OTHE` rechaza.

## Webhook

En Mercado Pago Developers → la aplicación → **Webhooks** (modo de prueba):

- URL: `https://<backend>.onrender.com/api/v1/pagos/webhook`
- Evento: **Pagos**
- Copiar la clave secreta en `MP_WEBHOOK_SECRET` (Render).
