# Versiones

## Ramas

| Rama | Uso |
|---|---|
| `main` | Lo que está publicado. Render y Vercel despliegan desde acá. |
| `rama-secundaria` | Rama de trabajo. Se pasa a `main` por pull request. |

Cada tarea tiene su issue y el commit lo cierra (`closes #N`). Los mensajes empiezan con el área: `equipo:`, `docs:`, `backend:`, `base de datos:`, `frontend:`, `deploy:`.

## Tags

| Tag | Pull request | Fecha | Hito |
|---|---|---|---|
| `v0.1.0` | #50 | 29/10 | Backend y base de datos completos (API, seguridad, Mercado Pago, panel, Docker) |
| `v0.2.0` | #51 | 02/11 | Frontend completo: tienda y panel de administración |
| `v0.3.0` | #52 | 07/11 | Pruebas, diagramas, README y deploy (Aiven, Render, Vercel) |
| `v1.0.0` | #53 | 09/11 | Versión final: webhook de Mercado Pago y correo en producción |
