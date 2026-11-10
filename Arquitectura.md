# Arquitectura

## Tecnologías

| Parte | Tecnología |
|---|---|
| Backend | Java 21, Spring Boot 4.1, Spring Data JPA, Spring Security (JWT), Maven |
| Frontend | React 19, React Router 7, Vite, CSS Modules |
| Base de datos | MySQL 8 |
| Pagos | Mercado Pago Checkout Pro (cuentas de prueba) |
| Correo | Brevo |
| Fotos de productos | Cloudinary |
| Deploy | Vercel (frontend), Render con Docker (backend), Aiven (MySQL) |

## Cómo se conectan

```
Navegador ──► Frontend React (Vercel)
                 │  fetch a VITE_API_URL  (token JWT en el encabezado)
                 ▼
             API REST Spring Boot (Render)
              │        │          │            │
              ▼        ▼          ▼            ▼
          MySQL     Mercado     Brevo      Cloudinary
          (Aiven)    Pago      (correos)    (fotos)
                       │
                       └── webhook /api/v1/pagos/webhook ──► API
```

## Estructura del repositorio

```
├── backend/     API REST (Spring Boot) + Dockerfile + migraciones SQL
├── frontend/    Sitio web (React + Vite) + vercel.json
└── docs/        Brief, diagramas, deploy y pruebas con capturas
```

## Decisiones importantes

- **El precio lo calcula el servidor.** El carrito vive en el navegador, pero el total (subtotal, recargo de personalización y envío) se pide a `POST /api/v1/carrito/cotizacion`. Así nadie puede cambiar precios desde el navegador.
- **Todo en español:** tablas, columnas, rutas de la API, clases y archivos.
- **Errores con un formato común** (`ErrorApi`) manejados en `ManejadorGlobalExcepciones`.
- **Eventos internos:** cuando un pedido se paga (`PedidoPagadoEvento`) o se repone stock (`StockRepuestoEvento`), un oyente manda los correos por Brevo.
