# Colaboración Claude (constructor) + GPT (revisor)

Reglas para que dos asistentes trabajen sobre el mismo proyecto sin chocar. Aplican a `estia-costos-api` y `-estia-costos-web`.

## Roles

| Rol | Quién | Qué hace | Qué NO hace |
|---|---|---|---|
| **Constructor** | Claude | Escribe código, migraciones y documentación. Abre y actualiza ramas. | No une a `main` sin revisión cuando el cambio es de lógica, datos o seguridad. |
| **Revisor** | GPT / Codex | Lee el código del constructor, busca errores, riesgos y desviaciones de las reglas. Deja sus hallazgos por escrito. | No edita archivos de código. Solo escribe en `docs/revisiones/`. |
| **Dueño** | Miguel | Decide qué se une, qué se despliega y qué se paga. | — |

## Flujo

1. El constructor trabaja en una rama `feat/<tema>` o `fix/<tema>`, nunca directo en `main` (salvo documentación).
2. Al terminar, el constructor actualiza `docs/ESTADO.md` (qué hizo, qué falta, qué debe revisarse).
3. El revisor lee `docs/ESTADO.md` y el diff de esa rama, y escribe `docs/revisiones/AAAA-MM-DD-<tema>.md` con hallazgos ordenados por gravedad.
4. El constructor atiende los hallazgos y responde en el mismo archivo (CORREGIDO / NO APLICA + motivo).
5. Miguel aprueba y se une a `main`. Solo entonces se despliega.

## Para no chocar

- **Una rama, un dueño a la vez.** Si el revisor propone un arreglo, lo describe; no lo hace.
- **Migraciones:** solo el constructor las crea. Nunca se edita una migración ya aplicada: se crea otra nueva.
- **Archivos de reglas:** `CLAUDE.md` es del constructor y `AGENTS.md` del revisor. Cambiar reglas compartidas (este archivo, `docs/INTEGRACION_ERP.md`) requiere que Miguel lo apruebe.
- **Secretos:** nunca en el repositorio. Solo en variables de entorno de Railway.
- **Datos reales:** ninguno de los dos asistentes borra ni modifica datos de producción sin que Miguel lo pida.

## Lista mínima del revisor

- ¿El costo se calcula en el servidor y no se confía en lo que manda el cliente?
- ¿Cada consulta está aislada por `tenantId`?
- ¿Hay migración para cada cambio de esquema y nunca `synchronize: true`?
- ¿Se cuidan referencias circulares en recetas?
- ¿Se respetan las reglas de `docs/INTEGRACION_ERP.md` y de marca?
- ¿Algún secreto o dato real quedó en el código?
