# Deploy

| Parte | Servicio | Carpeta | URL |
|---|---|---|---|
| Base de datos | Aiven (MySQL, plan gratis, SSL obligatorio) | — | — |
| Backend | Render (Web Service con Docker) | `backend` | https://proyecto-integrador-e-commerce-qwerty123.onrender.com |
| Frontend | Vercel | `frontend` | https://golden-point-kappa.vercel.app |
| Fotos | Cloudinary | — | — |

El orden importa: cada servicio necesita la dirección del anterior. Cada merge a `main` se publica solo en Render y en Vercel.

## 1. Aiven

Crear un servicio MySQL y anotar host, puerto, usuario y contraseña. El plan gratis apaga el servicio si no se usa: **antes de cada presentación, entrar a Aiven y tocar Power on**.

## 2. Render

New → Web Service, Root Directory `backend`, Runtime Docker. Health Check Path: `/api/v1/catalogo/filtros`.

| Variable | Valor |
|---|---|
| `DB_URL` | `jdbc:mysql://HOST:PUERTO/defaultdb?sslMode=REQUIRED` |
| `DB_USER` / `DB_PASSWORD` | Los de Aiven |
| `DDL_AUTO` | `update` la primera vez; después `validate` |
| `JWT_SECRET` | Frase nueva de 32+ caracteres |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Primer administrador |
| `MP_ACCESS_TOKEN` / `MP_WEBHOOK_SECRET` / `MP_NOTIFICATION_URL` | Mercado Pago |
| `BREVO_API_KEY` / `BREVO_SENDER_EMAIL` | Brevo |
| `CLOUDINARY_URL` | `cloudinary://API_KEY:API_SECRET@CLOUD_NAME` |
| `FRONTEND_URL` / `CORS_ORIGINS` | La dirección de Vercel |

Notas: el plan gratis duerme el servidor después de 15 minutos sin uso (el sitio muestra "Estamos despertando el servidor…"). La raíz de la URL responde 401 y es normal: la API solo atiende `/api/v1/...`.

## 3. Vercel

Add New → Project, Root Directory `frontend`, variable `VITE_API_URL = https://<backend>.onrender.com/api/v1`.

## 4. Mercado Pago

Configurar el webhook (ver [[Pagos con Mercado Pago|Pagos-con-Mercado-Pago]]).

Los valores reales de las variables **no están en el repositorio**: solo en Render y Vercel.
