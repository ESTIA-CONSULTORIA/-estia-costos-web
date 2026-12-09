# Validación técnica final — Cierre de sesión por inactividad
Fecha: 2026-12-09. Revisor GPT/Codex. Constructor Claude.
Rama: feat/cierre-inactividad. Base main: 2cccd87fbba5f60c4f0ff0bc614aa9fdc56d13c1. Blob de index.html validado: 149801e5a432eb5cd71bc64de3dc9c3910ae7d39.
Dictamen: APROBADO TÉCNICAMENTE dentro del alcance acordado, sujeto a comprobaciones previas a integración/despliegue y autorización expresa de Miguel. Cero hallazgos abiertos de las revisiones anteriores.

## Cierre R3
- R3-I01: CORREGIDO. index.html:2019–2033. Guardia inicial de authToken y activeTab === 'usuarios' antes de tocar DOM o enviar petición; conserva guards después de await.
- R3-M01: CORREGIDO. index.html:1899–1915. Guarda de generación y autenticación después de refreshAndRender, antes de toast; catch descarta error obsoleto.
- Comparación exacta de index.html contra commit documental de R3 2209e65e89f64515a13a2250db0d4cb4b4c71bc2: únicamente dos bloques modificados, +5/-1 líneas. Sin ampliación de alcance. No se identifican nuevas regresiones atribuibles a este último diff.
- Evidencia de Claude en docs/ESTADO.md: 22 comprobaciones nuevas satisfactorias; 15/15 y 10/10 previas satisfactorias (47/47 en total reportadas). Control negativo contra código previo con cinco fallos, corregidos en versión actual. Pruebas de navegación desde Usuarios y logout durante refresco CSV (manual, 401, inactividad). No reproducidas independientemente; jsdom y reloj/red simulados.

## Alcance aprobado
Cierre local por pestaña a 15 min, comprobación periódica cada 10 s y antes de actividad/peticiones autenticadas; no revoca JWT en servidor. cr-last contiene únicamente timestamp. Restauración conserva última actividad y rechaza registro inválido. Limpieza de token, claves, estado, modales, peticiones y temporizadores implementada. Movimiento de puntero sin otros eventos y lectura pasiva no cuentan como actividad. Identificadores de login se conservan intencionalmente; contraseñas/NIP se limpian. Política por pestaña y conservación de identificadores quedan sujetas a conformidad del dueño. No se aprueba ni se modifica backend ni CORS mediante este informe.

## Compatibilidad con main
Antes de este commit documental: 7 commits adelante y 1 atrás. Comparación de ancestro común 785683641da88b56194b931bb2cd406567bf4ef1 contra main confirma que el commit exclusivo de main solo modifica docs/ESTADO.md (+2/-1); no hay cambio paralelo de index.html. Puede existir conflicto documental: preservar avances de ambas ramas al integrar. No se ejecutó merge ni se certificó ausencia de conflictos por simulación de merge.

## Condiciones de liberación
1. Miguel confirma alcance/política local por pestaña y autoriza integración/despliegue.
2. Claude verifica compatibilidad y resuelve cualquier conflicto documental sin alterar el blob de código aprobado; si cambia código, solicitar revisión del diff.
3. Antes de producción, comprobar en navegador real (entorno de prueba con datos no productivos): login válido/inválido, actividad real teclado/táctil/accesibilidad, expiración y reanudación tras suspensión, dos pestañas según política, recarga, logout/401, y operaciones pendientes. Verificar especialmente respuesta 401/abort tardía y cambio de identidad. No se han reproducido de manera independiente estas pruebas.
4. Preparar reversión a última versión estable y comprobar publicación tras autorización; no desplegar sin Miguel.
No se requiere otra ronda de revisión del mismo código si el blob permanece intacto y las verificaciones son satisfactorias.

## Control de intervención
Revisión estática de GitHub y comparación de ramas/archivos, no pruebas propias en navegador, no intervención en producción. Únicamente se crea este informe en docs/revisiones/ de la rama de trabajo. No se modifica index.html, main, base de datos, infraestructura ni despliegue.
