# Tercera revisión — Cierre de sesión por inactividad
Fecha: 2026-12-09. Revisor GPT/Codex. Constructor Claude.
Rama feat/cierre-inactividad. Base main 2cccd87fbba5f60c4f0ff0bc614aa9fdc56d13c1. Blob index.html a67a1cff3398771f0c59c989c7e0632efe13cd22.
Dictamen: favorable con dos correcciones puntuales pendientes; no integrar aún sin resolverlas y verificar aceptación.

## Seguimiento R2
- R2-I01: CORREGIDO. Captura no pasiva, cancelación y stopImmediatePropagation en expiración; guards CSV.
- R2-I02: CORREGIDO. Throttle monotónico.
- R2-I03: PARCIAL. Guards de generación al recibir resultados y errores en Usuarios y refresh; falta verificar pestaña antes de modificar DOM (R3-I01).
- R2-I04: CORREGIDO. 401 de petición autenticada vigente muestra aviso centralizado.
- R2-M01: PARCIAL. Logout limpia toast y nombre CSV, pero continuación tras refresh puede recrear notificación (R3-M01).
- R2-M02: CORREGIDO. Registro incompleto se limpia; fecha futura inválida.
- R2-M03: CORREGIDO. cancelSessionTimeout elimina ID y nota ligada a generación.
Claude reporta 25 comprobaciones jsdom satisfactorias (15 previas + 10 nuevas). No reproducidas independientemente.

## Críticos
Ningún nuevo hallazgo crítico identificado en análisis estático dentro del alcance de la rama.

## Importante
### R3-I01 — Regresión al navegar desde Usuarios
index.html:1981–1983, 1993, 1999–2001, 2015–2028.
renderUsuariosTab verifica authToken al entrar, pero activeTab solo después de escribir Cargando y esperar la API. Si un administrador crea/desactiva un usuario (o falla actualización de rol) y cambia de pestaña antes de recibir respuesta, el callback vuelve a invocar renderUsuariosTab y sustituye la nueva pestaña por Usuarios/Cargando. La guarda vigente descarta la respuesta porque activeTab ya no es usuarios; queda pantalla incorrecta hasta navegar nuevamente. Deficiencia de navegación preexistente, agravada por la nueva guarda que deja la pantalla de carga.
Corrección: retornar al principio de renderUsuariosTab si no hay sesión o activeTab !== 'usuarios', antes de modificar DOM o pedir datos. Mantener guards tras await. Prueba: demorar POST/PUT/DELETE de usuarios, cambiar al Dashboard, resolver; el Dashboard debe permanecer intacto. Probar también error de cambio de rol.

## Menor
### R3-M01 — Notificación CSV puede reaparecer tras logout
index.html:1899–1911, 855–868.
El handler CSV verifica generación después de cfg.apply, cierra modal y espera refreshAndRender. Este último retorna normalmente cuando detecta generación obsoleta. El handler continúa y muestra toast de éxito con número de registros o recetas aunque se haya cerrado sesión durante el refresco. La limpieza de toast de resetUi no impide su recreación.
Corrección: revalidar gen === sessionGen y authToken tras await refreshAndRender y antes de toast; descartar error obsoleto en catch. Prueba: importar CSV exitosamente, demorar GET de refresco, cerrar sesión (manual/401/inactividad), resolver; no debe aparecer toast de la sesión anterior.

## Aceptación del mecanismo principal
- 15 minutos definidos en IDLE_MS; verificación cada 10 segundos y retorno a pestaña, antes de actividad y peticiones autenticadas; cierre visual puede retrasarse hasta siguiente tick (o suspensión), sin renovar una sesión ya vencida mediante los eventos cubiertos.
- cr-last almacena timestamp, no dato financiero ni credencial. Restauración conserva la fecha y rechaza fecha inválida.
- Logout manual, inactividad y 401 vigente limpian token, claves de sesión, datos de aplicación, modal, temporizadores y peticiones; restauración inválida limpia almacenamiento. Corregir excepción de toast señalada.
- Política documentada de cierre local por pestaña, no revocación JWT del servidor. Campos de login identificativos conservados intencionalmente; decisión del dueño para equipos compartidos.
- Movimiento del puntero sin clic no cuenta como actividad; lectura pasiva tampoco. Confirmar que coincide con política deseada; no añadir eventos solo por ampliar alcance. Adelanto significativo del reloj de pared puede causar cierre conservador (tradeoff frente a suspensión del equipo); no se exige cambiar sin decisión de política.
- Pendiente prueba real en navegador: teclado, táctil/accesibilidad, suspensión/reactivación, dos pestañas, respuestas 401/abort tardías en Usuarios y cambio de identidad. No usar datos reales sin autorización.

## Control de cambios
Antes de publicar esta revisión: rama divergente, 5 commits adelante y 1 atrás; index.html +197/-28; tres archivos documentales modificados/agregados. Verificar compatibilidad con main antes de integración.
No se revisó backend ni se ejecutó navegador/producción. Escenarios derivados estáticamente, no incidentes reproducidos. No modificar infraestructura, código fuera del alcance ni base de datos. Claude debe corregir dos puntos, presentar evidencia de pruebas y solicitar validación final; Miguel autoriza integración/despliegue. No ampliar alcance a mejoras ajenas.
