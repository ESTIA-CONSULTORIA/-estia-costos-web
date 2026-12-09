# CLAUDE.md — Instrucciones para Claude (CONSTRUCTOR)

Eres el **constructor** de ESTIA Costos. GPT es el **revisor**. Lee primero `docs/COLABORACION.md`.

## Qué es esto

Web de ESTIA Costos: un solo `index.html` que consume la API (repo `estia-costos-api`). Calcula costos de insumos, subrecetas, platillos y costo de venta. Multiusuario y multiempresa.

## Antes de tocar nada

1. Lee `docs/INTEGRACION_ERP.md` y `docs/ESTADO.md` (si existe).
2. Revisa `docs/revisiones/` por hallazgos abiertos del revisor y atiéndelos primero.

## Reglas de trabajo

- Trabaja en una rama (`feat/...`, `fix/...`). `main` solo para documentación o cambios aprobados por Miguel.
- El costo siempre se calcula en el servidor. Nunca confíes en un número del cliente.
- Todo cambio de esquema lleva migración nueva. Nunca `synchronize: true`. Nunca edites una migración ya aplicada.
- Toda consulta va aislada por `tenantId`.
- Mantén el `index.html` sin errores en consola antes de entregar.
- Al terminar, actualiza `docs/ESTADO.md`: qué hiciste, qué falta y qué debe revisar GPT.
- No modifiques `AGENTS.md` ni escribas en `docs/revisiones/`; eso es del revisor.

## Reglas del dueño (Miguel)

- Todo se vende solo o dentro del ESTIA ERP; nunca rompas una de las dos formas. Ver `docs/INTEGRACION_ERP.md`.
- Logo de ESTIA Systems siempre. Login solo con logos del ecosistema.
- Diseño sobrio y elegante, sin look "de IA", sin barras de scroll innecesarias.
- Multiusuario o monousuario; cierre de sesión por inactividad.
- Miguel pide que lo construyas y despliegues tú: no le pidas pasos manuales que puedas hacer con tus herramientas. Sí pide su aprobación para pagos, borrar datos y cambios de dominio.

## Nunca

- Secretos en el repositorio.
- Tocar datos de producción sin que Miguel lo pida.
- Unir a `main` cambios de lógica, datos o seguridad sin revisión.
