# Instalación local

## Requisitos

- JDK 21
- MySQL 8 en el puerto 3306
- Node.js 20 o superior

## Backend

1. Copiar `backend/.env.example` como `backend/.env` y completar:

   | Variable | Qué poner |
   |---|---|
   | `DB_USER` / `DB_PASSWORD` | Usuario y contraseña de MySQL |
   | `JWT_SECRET` | Una frase de al menos 32 caracteres |
   | `ADMIN_EMAIL` / `ADMIN_PASSWORD` | El primer administrador (se crea solo al arrancar) |
   | `MP_ACCESS_TOKEN` | Access Token de la cuenta de prueba **Vendedor** de Mercado Pago |

2. Desde `backend/`:

   ```bash
   ./mvnw spring-boot:run
   ```

3. La API queda en `http://localhost:8080`. La base `golden_point` se crea sola la primera vez, con talles, un catálogo de prueba y el administrador.
4. Swagger: `http://localhost:8080/swagger-ui.html`. Para las rutas protegidas: hacer login, copiar el token y pegarlo en **Authorize**.

## Frontend

1. Copiar `frontend/.env.example` como `frontend/.env.local` (por defecto apunta a `http://localhost:8080/api/v1`).
2. Desde `frontend/`:

   ```bash
   npm install
   npm run dev
   ```

3. El sitio queda en `http://localhost:5173`.

## Base creada antes de la traducción al español

Si tenés una base vieja (con tablas en inglés), corré una sola vez y en orden los scripts de `backend/migraciones/`. Las bases nuevas no los necesitan. Ver [[Base de datos|Base-de-datos]].
