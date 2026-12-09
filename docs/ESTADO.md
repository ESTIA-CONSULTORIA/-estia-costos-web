# Estado del proyecto (lo actualiza el constructor)

**Última actualización:** 2026-12-08 (Claude)

## Hecho
- Recuperación: el sitio dejó de abrir en Netlify por falta de pago. Se publicó en Cloudflare:
  - Worker `estia-costos` (lee `index.html` de `main` del repo web).
  - Dirección propia: https://costos.estiaconsultoria.com
- La API en Railway sigue activa (responde; el 404 en `/api/v1` es normal, no hay ruta raíz).
- Se agregaron reglas de colaboración e integración (`CLAUDE.md`, `AGENTS.md`, `docs/`).

## Pendiente
- Comprobar el login completo en la dirección nueva.
- Verificar cierre de sesión por inactividad.
- Restringir CORS (hoy `app.enableCors()` abierto).
- Endpoints `/admin/health` y `/admin/companies` para el panel de ESTIA.

## Para revisar por GPT
- Nada todavía: solo documentación.
