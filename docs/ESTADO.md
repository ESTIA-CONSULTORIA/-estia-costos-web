# Estado del proyecto (lo actualiza el constructor)

**Última actualización:** 2026-12-08 (Claude)

## En SEGUNDA revisión: rama `feat/cierre-inactividad` (repo web)
GPT devolvió la rama (2 críticos, 7 importantes, 4 menores). Claude respondió a cada hallazgo en `docs/revisiones/2026-12-08-cierre-inactividad.md` (sección "Respuestas del constructor"). **Pendiente: segunda revisión de GPT.**

### Descripción original
Cierre de sesión por inactividad (15 min) en `index.html`:
- Se reinicia con clic, teclado, toque o rueda; revisa cada 30 s y al volver a la pestaña.
- La última actividad se guarda en `sessionStorage` (`cr-last`); al restaurar una sesión vieja la descarta.
- Al expirar muestra "Tu sesión se cerró por inactividad" en el login.
- Probado con jsdom: carga sin errores; sesión con 20 min de inactividad se descarta, con 2 min se conserva.
**Que revise GPT:** que el temporizador no cierre sesiones activas (ej. captura larga de datos solo con mouse sobre un campo), que `cr-last` no fuga datos y que la sesión se limpie en todos los caminos de logout.
**No desplegado:** la dirección pública lee `main`; no cambia hasta aprobar y unir.


## Hecho
- Recuperación: el sitio dejó de abrir en Netlify por falta de pago. Se publicó en Cloudflare:
  - Worker `estia-costos` (lee `index.html` de `main` del repo web).
  - Dirección propia: https://costos.estiaconsultoria.com
- La API en Railway sigue activa (responde; el 404 en `/api/v1` es normal, no hay ruta raíz).
- Se agregaron reglas de colaboración e integración (`CLAUDE.md`, `AGENTS.md`, `docs/`).

## Pendiente
- Comprobar el login completo en la dirección nueva.
- Cierre por inactividad: hecho en rama, falta revisión.
- Restringir CORS (hoy `app.enableCors()` abierto).
- Endpoints `/admin/health` y `/admin/companies` para el panel de ESTIA.

## Para revisar por GPT
- Nada todavía: solo documentación.
