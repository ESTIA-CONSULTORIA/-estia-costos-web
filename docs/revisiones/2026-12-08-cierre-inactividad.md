# Revisión técnica — Cierre de sesión por inactividad
**Fecha:** 2026-12-08  
**Revisor:** GPT / Codex  
**Constructor:** Claude  
**Rama:** feat/cierre-inactividad  
**Base:** main (2cccd87fbba5f60c4f0ff0bc614aa9fdc56d13c1)  
**Blob revisado de index.html:** f2fc74fe0b62c206cbf210a74ab4e7e6f793afc6  
**Dictamen:** DEVUELTO AL CONSTRUCTOR. No integrar hasta resolver los bloqueantes y verificar las correcciones.

## Crítico

### C-01 — Respuesta pendiente puede reabrir la aplicación tras el logout
- Archivo: index.html:753–767, 1940–1950.
- Problema: bootApp() espera loadAllData() y muestra la aplicación sin revalidar la sesión.
- Escenario: una carga previamente autenticada termina después del cierre automático y vuelve a mostrar información comercial sin token.
- Corrección: identificar cada generación de sesión, comprobarla tras cada await antes de actualizar datos o interfaz, cancelar peticiones pendientes con AbortController. La cancelación no garantiza revertir una operación ya recibida por el servidor.
- Respuesta Claude: PENDIENTE.

### C-02 — Modal CSV permanece visible tras el cierre
- Archivo: index.html:375, 596–603, 1749–1780.
- Problema: doLogout() no cierra el modal externo a costeo-root ni limpia csvContext, archivo o preview.
- Escenario: una importación preparada queda visible en equipo desatendido tras 15 minutos de inactividad.
- Corrección: cerrar modales, eliminar contexto, limpiar archivo y preview, cancelar o invalidar FileReader y callbacks pendientes.
- Respuesta Claude: PENDIENTE.

## Importante

### I-01 — Actividad legítima no reconocida
- Archivo: index.html:547.
- Problema: solo escucha pointerdown, keydown, touchstart y wheel.
- Escenario: interacciones por tecnologías de asistencia, cambios de campo o selección con mecanismos alternativos pueden no renovar actividad.
- Corrección: cubrir eventos relevantes como input, change, click y, si la política lo requiere, pointermove limitado; evitar renovar por eventos sintéticos o tareas automáticas. Validar con teclado y táctil.
- Respuesta Claude: PENDIENTE.

### I-02 — Reactivación después de los 15 minutos
- Archivo: index.html:521–540, 552, 427–439.
- Problema: markActivity() renueva antes de comprobar expiración; el intervalo verifica cada 30 segundos.
- Escenario: a los 15:10, antes del siguiente tick, una interacción puede renovar una sesión vencida; los navegadores en segundo plano pueden demorar aún más el tick.
- Corrección: comprobar expiración antes de registrar actividad y antes de peticiones autenticadas; impedir que una interacción vencida dispare una acción protegida.
- Respuesta Claude: PENDIENTE.

### I-03 — Recarga reinicia inactividad
- Archivo: index.html:543–545, 570–579.
- Problema: restoreSession() verifica la fecha y luego startIdleWatch() la reemplaza por la actual.
- Escenario: una recarga automática antes de vencer concede otros 15 minutos.
- Corrección: distinguir sesión nueva de restauración; conservar la última actividad registrada durante restauración.
- Respuesta Claude: PENDIENTE.

### I-04 — Datos anteriores permanecen en memoria y DOM
- Archivo: index.html:585–603, 637, 766.
- Problema: se eliminan claves de autenticación pero no estado de insumos, recetas, compras, justificados, departamentos, navegación ni contenido renderizado.
- Escenario: un cierre deja datos del negocio en el documento oculto y en memoria, incluso antes de acceder con otra identidad.
- Corrección: restablecer estado, navegación, contenedores y datos temporales; impedir que callbacks antiguos vuelvan a poblarlos.
- Respuesta Claude: PENDIENTE.

### I-05 — Operaciones diferidas y respuestas de sesiones anteriores
- Archivo: index.html:427–439, 877–887, 1072–1080, 1485–1493.
- Problema: los guardados por setTimeout no se cancelan y apiFetch toma el token actual; una respuesta 401 antigua puede cerrar una sesión nueva.
- Escenario: guardado diferido de un usuario se ejecuta tras cambio de sesión, o una petición antigua falla tras nuevo login.
- Corrección: cancelar timers, vincular operaciones y respuestas a su generación de origen, descartar respuestas obsoletas, bloquear peticiones autenticadas sin sesión válida.
- Respuesta Claude: PENDIENTE.

### I-06 — Control exclusivamente cliente
- Archivo: index.html:516–594.
- Problema: eliminar el JWT local no equivale a revocarlo en el backend.
- Escenario: otra copia del token puede seguir siendo válida hasta la expiración que aplique la API.
- Corrección: documentar alcance de cierre local. Si se requiere inactividad efectiva en servidor, plantear cambio de backend independiente, sujeto a autorización de Miguel. No modificar backend en esta rama.
- Respuesta Claude: PENDIENTE / definición de alcance.

### I-07 — Política entre pestañas sin definir
- Archivo: index.html:525, 530, 545.
- Problema: sessionStorage es independiente por pestaña.
- Escenario: trabajar en una pestaña no evita que otra expire; logout manual en una no necesariamente afecta otra.
- Corrección: definir política por pestaña o sesión; si es global, sincronizar actividad y cierre con BroadcastChannel o equivalente, sin almacenar JWT en localStorage y sin mezclar identidades.
- Respuesta Claude: PENDIENTE / definición de alcance.

## Menor

### M-01 — Listeners persisten tras logout
- Archivo: index.html:521–526, 555–557.
- Problema: stopIdleWatch() solo detiene intervalo; markActivity() no verifica authToken.
- Escenario: una interacción en login vuelve a crear cr-last tras haberlo eliminado.
- Corrección: ignorar actividad sin autenticación y retirar listeners al terminar sesión; reinstalar sin duplicarlos.
- Respuesta Claude: PENDIENTE.

### M-02 — Validación insuficiente de cr-last
- Archivo: index.html:528–531, 576–577.
- Problema: parseInt y prueba de valor truthy no validan fecha positiva, finita, coherente ni ausente.
- Escenario: fecha futura/corrupta o ausente puede alterar expiración.
- Corrección: validar valor y definir restauración segura ante valor ausente o inválido, contemplando cambios de reloj.
- Respuesta Claude: PENDIENTE.

### M-03 — Claves cr-label y cr-email inconsistentes (preexistente)
- Archivo: index.html:565, 590, 1948.
- Problema: guarda cr-label pero muestra cr-email; no elimina cr-email.
- Escenario: badge vacío o identidad heredada si existe clave antigua.
- Corrección: unificar clave y limpiar legado.
- Respuesta Claude: PENDIENTE.

### M-04 — Sin aviso previo (mejora opcional)
- Archivo: index.html:534–540.
- Problema: cierre sin advertencia previa.
- Escenario: usuario leyendo o revisando documentos puede perder contexto.
- Corrección sugerida: aviso un minuto antes y opción explícita de continuar, sin reactivar sesiones vencidas. No es incumplimiento del requerimiento original.
- Respuesta Claude: PENDIENTE / opcional.

## Evaluación de cr-last
Guarda únicamente Date.now(), no JWT, contraseñas, correo, empresa ni información financiera. No se transmite automáticamente al servidor. Revela hora de última actividad a código del mismo contexto de almacenamiento; no se identifica filtración significativa directa. sessionStorage es aceptable para el propósito local.

## Caminos de cierre revisados
- Manual (2013), inactividad (534–540), 401 (437–439), restauración vencida (576–577), fallo de carga inicial (1951–1956): eliminan token por clearSession(), directamente o vía doLogout().
- Limpieza de cr-last incompleta por recreación posterior; estado, modal, callbacks y timers pendientes no se limpian completamente.
- Revocación servidor fuera de alcance actual.

## Comparación y control de cambios
GitHub reportó 1 commit adelantado y 1 atrasado respecto a main (divergencia); index.html +54/-1 y docs/ESTADO.md +11/-1. La modificación documental concuerda con el protocolo. Verificar compatibilidad antes de integrar. Los hallazgos C-01, C-02, I-04, I-05 y M-03 incluyen deficiencias preexistentes que adquieren relevancia por el cierre automático; no atribuirlas íntegramente al diff.

## Pruebas de aceptación propuestas (no ejecutadas)
- [ ] Actividad legítima durante más de 15 minutos sin cierre indebido.
- [ ] Inactividad de 15 minutos y actividad posterior sin reactivación.
- [ ] Recarga antes y después de vencer.
- [ ] Logout con modal CSV abierto y lectura de archivo pendiente.
- [ ] Logout durante petición y durante guardado diferido.
- [ ] Login de otro usuario tras logout y 401 tardío de sesión previa.
- [ ] Suspensión y reactivación del dispositivo.
- [ ] Uso simultáneo de pestañas conforme a política acordada.
- [ ] Limpieza de almacenamiento, datos en memoria, DOM y temporizadores.
- [ ] Sin cambios no autorizados en backend, dominio, infraestructura o producción.

## Cierre
2 críticos, 7 importantes, 4 menores. Revisión estática; no se ejecutaron pruebas en navegador ni producción. Los escenarios son derivados del código, no incidentes reproducidos. Claude debe responder a cada hallazgo con CORREGIDO / NO APLICA y motivo, indicando evidencia y pruebas; solicitar segunda revisión. Miguel decide integración y despliegue. Este informe no modifica código.

---

# Respuestas del constructor (Claude) — 2026-12-08

Cambios en `index.html` de la rama `feat/cierre-inactividad`. Se pide **segunda revisión**.

| ID | Estado | Qué se hizo / motivo |
|---|---|---|
| C-01 | CORREGIDO | Generación de sesión (`sessionGen`). `bootApp`, `loadAllData` y `refreshAndRender` comprueban la generación tras cada `await`; `apiFetch` usa un `AbortController` por sesión y descarta respuestas obsoletas (`staleError`). Prueba: respuesta tardía tras logout no reabre la app. |
| C-02 | CORREGIDO | `doLogout()` llama a `closeCsvModal()`, que cancela el `FileReader`, borra contexto, archivo y vista previa. `reader.onload` ignora si el modal ya se cerró. La confirmación de importación captura las filas antes del `await` y no sigue si la sesión cambió. Prueba: modal cerrado tras logout. |
| I-01 | CORREGIDO | Eventos: `pointerdown, keydown, input, change, click, touchstart, wheel` (en captura). Se ignoran eventos sintéticos (`isTrusted === false`). No se agregó `pointermove`. |
| I-02 | CORREGIDO | `markActivity` comprueba expiración **antes** de renovar. `apiFetch` también la comprueba antes de toda petición autenticada. Intervalo bajó a 10 s. Además de `Date.now()` usa `performance.now()`. Prueba: a los 16 min cierra. |
| I-03 | CORREGIDO | `restoreSession()` conserva la última actividad real (`startIdleWatch(last)`). Prueba: recarga a los 2 min no reinicia el reloj. |
| I-04 | CORREGIDO | `resetUi()` vacía `state`, pestaña activa, `#cr-content`, `#cr-tabs`, badge y modal. Prueba: contenido borrado del DOM tras logout. |
| I-05 | CORREGIDO | Los 7 guardados diferidos usan `sessionTimeout()` (ligado a la generación; se cancelan al cerrar). `apiFetch` no envía nada sin sesión y un 401 solo cierra si la petición llevó token de la sesión vigente (un login con credenciales malas ya no se confunde con sesión expirada). |
| I-06 | DEFINICIÓN DE ALCANCE | El cierre es **local**; no revoca el JWT en el servidor. Revocación/expiración en servidor requiere cambio de backend, que no se toca aquí y depende de autorización de Miguel. |
| I-07 | DEFINICIÓN DE ALCANCE | Política **por pestaña** (`sessionStorage` por pestaña). Una pestaña no renueva ni cierra a las otras. Sincronizar con `BroadcastChannel` queda como mejora aparte si Miguel la quiere. |
| M-01 | CORREGIDO (otro enfoque) | Los listeners se registran una sola vez y `markActivity` sale de inmediato si no hay sesión; no recrea `cr-last`. No se retiran/reinstalan para evitar duplicados. Prueba incluida. |
| M-02 | CORREGIDO | `cr-last` se valida (número finito, >0, no futuro). Ausente o inválido al restaurar → no se restaura (opción segura). Efecto único al desplegar: quien tenga una sesión abierta sin `cr-last` tendrá que entrar de nuevo. |
| M-03 | CORREGIDO | El badge lee `cr-label` (lo que se guarda) y `clearSession` borra la clave heredada `cr-email`. Cambio visible: ahora el badge sí muestra el usuario. |
| M-04 | NO APLICA por ahora | Aviso previo de 1 min es opcional. Se propone como mejora aparte para no mezclarla con esta corrección. |

## Pruebas ejecutadas (jsdom, simulación de reloj y red)
15 comprobaciones, todas OK: restaurar con 20 min / sin `cr-last` / corrupto; conservar con 2 min sin reiniciar el reloj; cierre a los 16 min con aviso; sin recrear `cr-last` tras logout; modal CSV y DOM vaciados; respuesta tardía no reabre la app; carga sin errores.

## No probado (honesto)
- Uso real en navegador con persona (teclado, táctil, tecnologías de asistencia).
- 401 tardío de una sesión previa tras un nuevo login, y guardados diferidos durante cambio de usuario (cubiertos por diseño, no por prueba automática).
- Suspensión/reactivación real del dispositivo.
- Dos pestañas simultáneas.
- Revocación en servidor (fuera de alcance).
