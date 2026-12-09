# Segunda revisión — Cierre de sesión por inactividad
Fecha de referencia: 2026-12-08. Revisor GPT/Codex. Constructor Claude.
Rama feat/cierre-inactividad; base main 2cccd87fbba5f60c4f0ff0bc614aa9fdc56d13c1; blob index.html e425800ec90e106f5236d166fb00b70c5d31640d.
Dictamen: devolver para correcciones puntuales; no integrar aún. Revisión estática independiente, sin ejecución de navegador ni producción. Claude reporta 15 comprobaciones jsdom satisfactorias; no verificadas independientemente.

## Seguimiento de los 13 hallazgos
C-01 corregido en flujo bootApp; C-02 parcial; I-01 corregido en código (prueba real pendiente); I-02 parcial; I-03 corregido; I-04 parcial; I-05 parcial; I-06 fuera de alcance (logout local); I-07 política por pestaña documentada por constructor, sujeta a aceptación del dueño; M-01 corregido por guard de autenticación; M-02 parcial; M-03 corregido; M-04 opcional. cr-last sigue almacenando únicamente timestamp, sin exposición directa de datos sensibles.

## Críticos
No se identifica un nuevo crítico confirmado en el flujo de arranque o la exposición del modal ya abierto. Subsisten fallas importantes de aislamiento de callbacks y expiración.

## Importantes
### R2-I01 — El evento que descubre la expiración sigue propagándose (I-02, C-02)
index.html:579–587, 600, 939 (bindInsumos), 1823–1832, 1866–1876.
markActivity invoca expireSession y retorna, pero no cancela el evento; el listener está en captura y es passive:true. La ruta de propagación ya está determinada aunque logout elimine nodos. Un click directo de teclado/accesibilidad o un cambio de archivo al vencer puede alcanzar el handler antiguo: abrir nuevamente un modal externo sin sesión, o leer csvContext.tipo cuando es null. apiFetch sí impide escrituras sin token; no se afirma bypass de autorización de servidor.
Corrección: en eventos cancelables, captura no pasiva y preventDefault/stopImmediatePropagation cuando expira; además guards de autenticación/generación en handlers de UI (incluidos modal y FileReader). Probar click confiable como primer evento tras vencer antes del tick; cambio de archivo tras logout.
### R2-I02 — Retroceso del reloj produce cierre de usuario activo (M-02, I-01)
index.html:567–570, 579–587.
La expiración usa reloj de pared y monotónico, pero el throttle usa now-lastActivity del reloj de pared. Tras atrasar reloj 30 min, cada evento real retorna por diferencia negativa, no renueva lastActivityMono; tras 15 min monotónicos se cierra incluso con actividad continua. Usar reloj monotónico para throttle y actualizar ambos relojes en actividad aceptada. Probar retroceso de reloj con actividad periódica.
### R2-I03 — Callbacks de Usuarios y refresco no respetan generación en errores (I-04, I-05)
index.html:839–851, 1969–1972, 1993–2002.
renderUsuariosTab escribe Cargando y luego contenido/error sin guard de generación; el catch de actualización de rol invoca renderUsuariosTab incluso con staleError. Logout aborta petición, pero catch puede volver a escribir DOM ya limpiado; si se inicia otra sesión antes del callback obsoleto, puede iniciar una nueva petición con token nuevo y sustituir vista actual. refreshAndRender también publica toast genérico y nota de guardado tras error obsoleto. Corrección: capturar gen en cada handler, descartar staleError y gen distinto antes de cualquier efecto o nueva petición; renderUsuariosTab comprobar gen y pestaña antes de renderizar tanto éxito como error. Probar 401 tardío/abort y cambio de usuario en Usuarios.
### R2-I04 — Logout por 401 durante boot pierde mensaje de causa
index.html:470–474, 2026–2045.
apiFetch ejecuta doLogout (incrementa gen), lanza error de expiración; bootApp catch retorna porque gen cambió. Durante restauración de JWT vencido, usuario vuelve a login sin aviso de expiración. Corrección: emitir mensaje de causa desde función central de logout/expire, solo para generación vigente; conservar error de login inválido separado. Probar 401 en carga inicial restaurada.

## Menores
### R2-M01 — El nombre del CSV y toast previo permanecen en DOM
index.html:440–446, 654–670, 1834–1842, 1854.
closeCsvModal borra archivo, filas y preview, pero no cr-csv-drop-text (nombre del archivo), y resetUi no borra cr-toast ni su timer. Toast puede mostrar un error/dato de operación anterior sobre login hasta 2.6s. Limpiar texto, clase y timer de toast; resetear texto de selección CSV. Considerar política sobre identificadores de login (correo/nombre/empresa se conservan intencionalmente o limpiar en equipos compartidos).
### R2-M02 — Sesión parcialmente almacenada no se limpia
index.html:624–649.
Si falta cr-token o cr-api-base, restoreSession retorna false sin limpiar otras claves. Limpiar registro incompleto al no restaurar; validar timestamp tolerancia futura de 5s (la documentación afirma no futuro, código permite 5s). No es fuga directa del timestamp.
### R2-M03 — Acumulación de IDs cancelados y temporizador de nota no ligado a sesión
index.html:412–422, 847, 949–952 (y demás debounce).
clearTimeout en debounce no retira ID de sessionTimers: acumulación durante sesión larga; nota usa setTimeout ordinario y puede borrar nota de una sesión posterior. Crear cancelSessionTimeout que retire ID; ligar nota a generación.

## Validación pendiente
- Eventos confiables justo después de 15min, antes del tick; click de accesibilidad y selector de archivo.
- Retroceso de reloj con actividad continua; suspensión/reanudación real.
- Abort/401 en Usuarios, cambio de usuario, error obsoleto y refresco; confirmar DOM y toast no reaparecen.
- 401 en restauración inicial: mensaje explícito.
- Registro de sesión incompleto y CSV/nota/temporizadores.
- Verificar teclado, táctil, accesibilidad y política por pestaña en navegador real.
- Mantener guardas ya corregidas y pruebas previas.

## Control y alcance
Comparación al momento de revisión: 3 commits adelante, 1 atrás; index.html +158/-16; ESTADO.md y revisión documental. No se modificó código ni infraestructura, no se desplegó. No se revisó backend ni se asumió revocación JWT. Los hallazgos son escenarios derivados estáticamente. Solicitar tercera revisión con evidencias. Miguel decide integración y despliegue.
