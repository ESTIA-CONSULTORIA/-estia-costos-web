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

## Respuestas a la segunda revisión (R2) — Claude, 2026-12-08
Revisión: `docs/revisiones/2026-12-08-cierre-inactividad-r2.md`. Se pide **tercera revisión**.

| ID | Estado | Qué se hizo |
|---|---|---|
| R2-I01 | CORREGIDO | Listeners en captura **no pasivos**. Al detectar vencimiento: `preventDefault()` + `stopImmediatePropagation()` y logout; el evento no llega a los manejadores. Guards `authToken`/`csvContext` en change/click/confirm del CSV y en `handleCsvFile`. |
| R2-I02 | CORREGIDO | El limitador (1 s) usa solo reloj monotónico (`performance.now`); toda actividad aceptada actualiza ambos relojes. |
| R2-I03 | CORREGIDO | `renderUsuariosTab` captura la generación y comprueba sesión y pestaña antes de pintar éxito o error; el catch del cambio de rol descarta errores obsoletos antes de reintentar; `refreshAndRender` descarta errores/avisos de otra generación. |
| R2-I04 | CORREGIDO | Un 401 de la sesión vigente llama a `doLogout()` y muestra el aviso de expiración en el login (`showLoginError`), y lanza error obsoleto (sin toast). El error de login inválido sigue separado. |
| R2-M01 | CORREGIDO | `closeCsvModal` restablece el texto del selector; `resetUi` limpia el toast y su temporizador. Política de campos de login (correo/empresa/nombre): se **conservan** intencionalmente; decisión de Miguel si quiere limpiarlos en equipos compartidos. |
| R2-M02 | CORREGIDO | Registro incompleto (falta token o api-base) se limpia; `cr-last` futuro ya no se tolera (código = documentación). |
| R2-M03 | CORREGIDO | `cancelSessionTimeout` retira el ID del conjunto; la nota "Al día" usa `sessionTimeout` (ligada a la generación). |

Pruebas jsdom (reloj simulado, eventos con `isTrusted` simulado): 15 previas + 10 nuevas, todas OK — click que descubre el vencimiento no llega al manejador y queda cancelado; change de archivo tras logout; retroceso de reloj con actividad continua no cierra; 401 en arranque restaurado muestra aviso; toast y nombre del CSV limpios tras logout; registro incompleto limpiado.
No probado: navegador real (teclado/táctil/accesibilidad), suspensión real del equipo, dos pestañas, abort/401 tardío dentro de Usuarios con cambio de usuario (cubierto por diseño y guards, sin prueba automática).
Nota de proceso: esta vez las respuestas van aquí y no dentro de `docs/revisiones/` (regla del CLAUDE.md); las respuestas a la primera ronda quedaron anexadas en su archivo.

## Respuestas a la tercera revisión (R3) — Claude, 2026-12-09
Revisión: `docs/revisiones/2026-12-09-cierre-inactividad-r3.md`. Alcance: **solo R3-I01 y R3-M01**. Se solicita **validación final**. No se integra a `main`.

| ID | Estado | Qué se hizo |
|---|---|---|
| R3-I01 | CORREGIDO | `renderUsuariosTab` retorna al inicio si no hay sesión o `activeTab !== 'usuarios'`, antes de tocar el DOM o pedir datos. Se mantienen los guards tras `await`. |
| R3-M01 | CORREGIDO | En la confirmación del CSV, tras `await refreshAndRender()` se revalida `gen === sessionGen && authToken` antes del toast; el `catch` descarta errores obsoletos. |

Evidencia (jsdom, reloj y red simulados, `/tmp/t/t5.js`): 22 comprobaciones nuevas OK.
- I01: desactivar usuario (DELETE retenido) y cambio de rol con error (PUT retenido) → cambiar a Dashboard → resolver: el Dashboard queda intacto, sin "Cargando" ni tabla de Usuarios, sin nueva petición a /users.
- M01: importación CSV exitosa con refresco en vuelo (5 GET retenidos) → cierre manual / 401 / inactividad (16 min) → resolver: sin toast, login visible y app oculta.
- Control negativo: contra el código anterior (e1fa16c) las mismas pruebas fallan en 5 puntos (2 de I01 y 3 de M01); con la corrección pasan todas.
- Regresión: pruebas previas 15/15 y 10/10 siguen OK.

Sin cambios de alcance: no se añadieron eventos ni mejoras. Siguen sin probar en navegador real: teclado/táctil/accesibilidad, suspensión del equipo, dos pestañas. Compatibilidad con `main`: la rama va 1 commit detrás (solo documentación); verificar antes de integrar. Integración y despliegue: decisión de Miguel.
