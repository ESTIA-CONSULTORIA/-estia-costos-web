# ESTIA Costos — Vida propia e integración al ERP

Principio del dueño: **todo lo que se construye se vende solo (standalone) o dentro del ESTIA ERP, según lo necesite el cliente.** Ninguna de las dos formas debe romper a la otra.

## Identidad (ecosistema)

- Producto: **ESTIA Costos** (división ESTIA Systems).
- Dirección propia: **https://costos.estiaconsultoria.com** (mismo patrón que `tax.`, `tickets.`, `todo.`, `crm.` bajo `estiaconsultoria.com`).
- Siempre lleva el logo de ESTIA Systems. El login muestra solo logos del ecosistema ESTIA, nunca el del cliente.

## Arquitectura actual

- **Web:** un solo `index.html` (repo `-estia-costos-web`). La dirección propia lo sirve desde un Worker de Cloudflare que lo lee de `main`.
- **API:** NestJS + TypeORM + PostgreSQL en Railway (repo `estia-costos-api`). Base de datos propia, autenticación propia (JWT).
- **Excepción documentada:** las apps nuevas de ESTIA prefieren Supabase; Costos nació con Postgres propio en Railway y así se queda mientras no haya un motivo para migrar. Cualquier cambio de base de datos lo decide Miguel.

## Reglas para no chocar con el ERP

1. **Sin base de datos compartida.** El ERP consume la API de Costos como un cliente más; nunca se conecta a su base.
2. **Mismas convenciones que el ERP:** `tenantId`, jerarquía `tenant → empresa → sucursal`, roles `OWNER / ADMIN / STAFF / SOPORTE`.
3. **Modo multiusuario o monousuario:** el sistema debe poder funcionar con un solo usuario sin estorbos.
4. **Sesión:** cerrar por inactividad.
5. **Contrato mínimo para el panel de ESTIA** (pendiente de implementar, ver `Panel_Unificado_y_Principios_Integracion.md`):
   - `GET /api/v1/admin/health`
   - `GET /api/v1/admin/companies`
   Solo accesibles para rol `SOPORTE`.
6. **Módulos del ERP:** si se vende dentro del ERP, se activa por cliente con `modules / plan_modules / tenant_modules`. Nunca restricciones de plan fijas en el código de Costos.
7. **Brecha conocida:** la cadena insumo → subreceta → platillo con rendimiento no existe todavía en el ERP. Cualquier mapeo hacia el ERP debe documentar esa diferencia antes de construir.
8. **Cambios de contrato de API** se avisan por escrito en `docs/ESTADO.md` antes de desplegarse; el ERP no debe enterarse por un error.

## Pendientes de vida propia

- Probar que el sitio abre en `costos.estiaconsultoria.com` y que el login funciona con la API de Railway.
- Cerrar sesión por inactividad (verificar si ya existe).
- Restringir CORS de la API a los dominios de ESTIA (hoy es abierto).
- Endpoints `/admin/*` para el panel unificado.
