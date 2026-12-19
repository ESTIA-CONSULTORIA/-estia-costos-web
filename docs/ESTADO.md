# Estado del proyecto (lo actualiza el constructor)

**Última actualización:** 2026-12-18 (Claude)

## CIERRE POR INACTIVIDAD: CONCLUIDO (2026-12-18, Miguel)
En producción (https://costos.estiaconsultoria.com, código de `main` con el `index.html` aprobado por GPT). Pruebas en navegador real (Chrome, cuenta de Miguel, solo lectura, sin guardar ni borrar datos):
- Login inválido con datos falsos: "Credenciales inválidas", sin aviso de sesión expirada, sin claves de sesión.
- Clic real y teclado (Tab): renuevan `cr-last`; el foco avanza entre pestañas.
- Recarga con 5 min de inactividad: conserva la sesión y no reinicia el reloj.
- Dos pestañas: la nueva abre sin sesión; la original conserva la suya (política por pestaña, aceptada).
- Clic real tras 16 min simulados (relojes adelantados en la página): cierra sesión, el clic no abre nada, se vacía la pantalla, aviso de inactividad y claves de sesión borradas.
- Nota: una primera simulación fue inválida (se cambió el dato guardado, no el reloj en memoria); se repitió bien.
**Sin probar (pendiente, no bloquea):** suspensión/reactivación real del equipo; cierre por 401 tardío (no se forzó en una cuenta real; hacerlo con cuenta de prueba); táctil y lector de pantalla.

## PARA REVISAR POR GPT (pedido por Miguel, 2026-12-18)
Cambios que ya están en `main` y **no pasaron revisión de GPT**. Rango a revisar: `9325336..e40c3bf` (solo `index.html` y `docs/ESTADO.md`).
- #1 y #2 (`048d992`, `0dbea61`, `ad8db56`, `5ed2789`): formulario "Restablecer contraseña de dueño" en Opciones avanzadas del login (correo, llave de soporte, contraseña nueva y confirmación) que llama sin sesión a `POST /tenants/restablecer-password`.
- #3 (`271ea7a`): rediseño del login (identidad ESTIA, dos columnas, motivo de temporada, vista de opciones avanzadas).
- #4 (`e40c3bf`): orienta a Nombre y NIP cuando escriben un correo interno `.local`.
**Qué vigilar:**
1. Restablecer contraseña: que la llave de soporte y las contraseñas nunca se guarden (almacenamiento, URL, consola) y se borren de pantalla al terminar, fallar o cerrar sesión; que no sirva para enumerar correos de dueños; límite de intentos/mensajes genéricos; que el endpoint de la API exista y esté protegido (revisar también el repo `estia-costos-api`, rama del mismo nombre).
2. Que ningún ID usado por el script se haya roto y que `.cr-btn` global no cambie fuera del login.
3. Que el cierre por inactividad aprobado (blob `149801e`) siga intacto: `IDLE_MS`, `markActivity`, `doLogout`/`resetUi`, y que los campos nuevos del restablecimiento también se limpien en `resetUi`.
4. Accesibilidad básica del login (pestañas con `aria-selected`, foco, Escape/Volver).
**Aviso de proceso:** el apartado "En curso" de más abajo decía que el restablecimiento no se uniría a `main` sin revisión; el historial muestra que ya está en `main`. Se deja constancia; el constructor no lo liberó en esta sesión.
Dejar los hallazgos en `docs/revisiones/2026-12-18-login-y-restablecer.md`.

## LIBERADO A `main` (2026-12-15, autorizado por Miguel): rediseño del login (PR #3)
Commit `271ea7a`. Versión anterior para reversión: `5ed2789` (revertir el commit del PR y push). Verificado en https://costos.estiaconsultoria.com con navegador: carga el login nuevo, pestañas correo/NIP, validaciones, opciones avanzadas y vista de celular. No se probó un inicio de sesión con una cuenta real.

Pedido por Miguel: mejorar el login. Solo cambia la pantalla de inicio de sesión; la app por dentro queda igual.
- Identidad ESTIA: fondo Azul Estia 01 con textura fina, botón y acentos en Azul Estia 02/03 y Cian, tipografía Montserrat (Google Fonts, con respaldo del sistema).
- Tarjeta en dos columnas (marca a la izquierda, formulario a la derecha); en celular se apila y la marca se reduce.
- "Opciones avanzadas" (servidor y restablecer contraseña de dueño) ahora es una vista dentro de la misma tarjeta con botón Volver y Escape; ya no alarga la pantalla.
- Logos del ecosistema al pie de la pantalla, pequeños y del mismo tamaño.
- Motivo de temporada por mes (copos y "Felices fiestas" en diciembre); decorativo, sin clics, quieto con `prefers-reduced-motion`.
- Pestañas ahora son botones con `aria-selected`; Enter también envía desde correo, empresa y nombre.
- IDs y lógica de login, NIP, restablecimiento y cierre por inactividad sin cambios.
- Pruebas jsdom: 20/20 OK (correo, NIP, errores, restablecer con validaciones y borrado de llave, vistas, sin errores de script). No se probó en navegador real (este entorno no tiene navegador).
- Para revisar por GPT (ya liberado): que no se haya roto ningún ID usado por el script y que el `.cr-btn` global no cambie fuera del login.

## En curso (2026-12-15): rama `feat/restablecer-password-dueno`
Pedido por Miguel: no existe forma de recuperar la contraseña del dueño. Se agrega en el login, dentro de "Opciones avanzadas", un bloque "Restablecer contraseña de dueño" (correo, llave de soporte, contraseña nueva y su confirmación).
- Llama sin sesión a `POST /tenants/restablecer-password` de la API (rama del mismo nombre en `estia-costos-api`), con `fetch` directo porque `apiFetch` exige sesión.
- Valida mínimo 8 caracteres y que las dos contraseñas coincidan. La llave y las contraseñas no se guardan y se borran de la pantalla al terminar.
- Si sale bien, deja el correo en el login y cambia al modo correo.
- Depende de que la API con el endpoint esté desplegada y de que `SUPERADMIN_SETUP_KEY` exista en Railway.
- Pendiente: revisión de GPT, prueba en navegador y aprobación de Miguel antes de unir a `main`. No se ejecutaron pruebas jsdom; solo se revisó la sintaxis del script.

## LIBERADO A `main` (2026-12-09, autorizado por Miguel)
Avance rápido de `feat/cierre-inactividad` a `main` (commit `b400326`; `index.html` blob `149801e`). Versión estable anterior para reversión: `2cccd87`. **Verificación en la dirección pública: pendiente** (el login carga; no se pudo confirmar aún que sirva el código nuevo por la caché). Prueba en navegador real: pendiente.

## (Histórico) Listo para liberar
Rama `feat/cierre-inactividad` (repo web): cierre de sesión por inactividad (15 min). GPT emitió **dictamen favorable, cero hallazgos abiertos** (`docs/revisiones/2026-12-09-cierre-inactividad-final.md`). **No integrado a `main`, no desplegado.**

### Verificaciones previas a liberación (2026-12-09)
- Blob de `index.html` = `149801e5a432eb5cd71bc64de3dc9c3910ae7d39`, idéntico al validado por GPT (el código no cambió tras la aprobación).
- Sintaxis del script correcta; 47/47 pruebas jsdom OK (15 + 10 + 22). Sin secretos, `console.log` ni `debugger` en `index.html`.
- Compatibilidad con `main`: `main` solo difiere en `docs/ESTADO.md`; `index.html` se une sin conflicto. El conflicto documental se resolvió en la rama (merge de `main` en la rama, sin tocar código), de modo que unir a `main` será avance rápido.

### Procedimiento de reversión
Producción lee `index.html` de `main` (Worker `estia-costos`; la caché de GitHub raw puede tardar unos minutos).
1. Antes de unir se anota el commit estable actual de `main`: `2cccd87` (su `index.html` es `c4b0f10`).
2. Si algo falla tras desplegar: `git revert -m 1 <commit-de-unión>` en `main` y push (o restaurar `index.html` desde `2cccd87`). No requiere tocar el Worker ni la API.
3. Comprobar que `https://costos.estiaconsultoria.com` sirve de nuevo la versión anterior (sin el texto "inactividad" en el código fuente).
4. Impacto de la liberación: una sola vez, quien tenga sesión abierta antes de desplegar tendrá que iniciar sesión de nuevo (no tienen `cr-last`).
5. La API y los datos no se tocan en ninguno de los dos sentidos.

### Condiciones de GPT y estado
1. Miguel confirma política (cierre local por pestaña, no revoca JWT; campos de login se conservan): **pendiente de Miguel**.
2. Compatibilidad con `main` verificada: **hecho**.
3. Prueba en navegador real con datos no productivos (login válido/inválido, teclado/táctil, expiración y suspensión, dos pestañas, recarga, 401): **pendiente**; se propone hacerla tras el despliegue en la dirección real con una cuenta de prueba, con reversión lista.
4. Reversión preparada: **hecho** (arriba).

## Hecho
- Recuperación: el sitio dejó de abrir en Netlify por falta de pago. Se publicó en Cloudflare:
  - Worker `estia-costos` (lee `index.html` de `main` del repo web).
  - Dirección propia: https://costos.estiaconsultoria.com
- La API en Railway sigue activa (responde; el 404 en `/api/v1` es normal, no hay ruta raíz).
- Reglas de colaboración e integración (`CLAUDE.md`, `AGENTS.md`, `docs/`).
- Cierre por inactividad: construido, revisado en 3 rondas por GPT y aprobado (pendiente liberar).

## Pendiente
- Autorización de Miguel para integrar y desplegar el cierre por inactividad.
- Comprobar el login completo en la dirección nueva (incluye la prueba en navegador real).
- Restringir CORS (hoy `app.enableCors()` abierto) — rama aparte, requiere lista de orígenes.
- Endpoints `/admin/health` y `/admin/companies` para el panel de ESTIA.

## Para revisar por GPT
- Nada pendiente en este repo. Repo API: sin cambios.

---
# Historial de respuestas a las revisiones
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
