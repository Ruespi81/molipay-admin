# Arquitectura de molipay-admin

## 1. Rol

Aplicación interna para el personal de MoliPay. El operador inicia sesión con Supabase Auth y la aplicación consulta y modifica datos con **su propia sesión**: la seguridad la imponen la base (RLS, `has_permission`, `_puede`) y las funciones SQL, no el navegador. El repositorio también aloja el esquema de datos compartido por todo el ecosistema.

```mermaid
flowchart LR
  OP[Operador] --> UI[Rutas /admin/*]
  UI --> F[Features\nqueries · supabase · rules]
  F --> I[Infraestructura]
  I -->|JWT del operador · RLS + RPC| SB[(Supabase)]
  I -->|invoke| EF[Edge Functions\nbackoffice]
  I -->|Bearer JWT| BK[molipay-back\nsolo devoluciones Payway]
  SQL[supabase/migrations\n131 archivos] -.define.-> SB
```

## 2. Estructura

```
src/
├── app/               Env, wiring de dependencias, feature flags, query client, shell, modo demo
├── routes/            81 rutas por archivo (TanStack Router); `admin.tsx` es el layout protegido
├── features/          Módulos de negocio (§3)
├── infrastructure/    supabase/ (client, rpc, errors, realtime, edge-functions, tipos), auth/, file-storage/, browser-storage/
├── shared/            Dinero, errores, formato, escala de comisiones, componentes UI y formularios
└── server.ts          Manejador fetch del servidor
supabase/
├── migrations/        Esquema, RPC, RLS, triggers (fuente de verdad)
├── functions/         8 Edge Functions + _shared
├── rollback/          Reversiones de migraciones críticas
├── seeds/ · seed/     Catálogo RBAC y datos base
├── verifications/     Scripts SQL de comprobación (ledger, balances)
├── tests/             Consultas de prueba de reportes
scripts/               Generadores (`gen-docs`, `generate-kb-nav`, `rbac_catalog.py`)
```

Cada feature sigue la convención `*.supabase.ts` (acceso a datos), `*.queries.ts` (hooks de TanStack Query), `*.rules.ts` (reglas puras) y `components/`, igual que en `MoliPay-Enterprises`.

## 3. Módulos (`src/features`)

| Feature | Responsabilidad |
|---|---|
| `customers` | Clientes (personas físicas y jurídicas), revisión de onboarding y documentos, subcuentas y CVU, comisiones por cliente, ajustes de saldo. |
| `merchants` | Comercios, métodos de pago y banderas, categorías. |
| `payment-links` | Links, lotes de venta, liquidaciones, acreditaciones, adelantos, contracargos, créditos, calendario, conciliación y pruebas masivas. |
| `taxes` | Catálogo de impuestos, asignaciones, exenciones, IIBB, Débitos y Créditos, presentaciones. |
| `regulatory-reports`, `finance` | Reportes BCRA/AFIP/UIF, cumplimiento y fondos del banco. |
| `alerts` | Centro de alertas, parámetros y bloqueos. |
| `movements`, `activity` | Movimientos de la plataforma y registro de actividad. |
| `external-apis` | Integraciones y endpoints expuestos a comercios (APIs por cliente). |
| `rbac`, `backoffice-users` | Roles, permisos y usuarios del backoffice. |
| `system`, `support`, `notifications` | Incidentes, integraciones, soporte (bloqueos, registros) y notificaciones. |
| `auth`, `legal`, `dashboard` | Acceso, páginas legales y dashboards. |

## 4. Rutas

| Área | Prefijo |
|---|---|
| Dashboards | `/admin/dashboard/{clientes,financiero,impuestos,rentabilidad}` |
| General | `/admin/general/{usuarios,movimientos,alertas}/*` |
| Comercios | `/admin/comercios/{gestion,apis,impuestos,link-pago}/*` (acreditaciones, adelantos, calendario, contracargos, liquidaciones, lotes, parámetros, resumen) |
| Administración | `/admin/administracion/{usuarios,registros,reportes,soporte}` |
| Sistema | `configuracion`, `modulos`, `centro-alertas`, `incidentes`, `notificaciones` |
| Públicas | `/`, `/definir-clave`, `/legales/*` |

`routes/admin.tsx` aplica `routePermissions` (mapa de prefijo de ruta a código de permiso) a todo `/admin`; una ruta sin mapear exige rol Administrador.

## 5. Acceso a datos

- **Cliente Supabase** con la anon key y la sesión del operador (`infrastructure/supabase/client.ts`); `callRpc` unifica el manejo de errores y varios módulos llaman `sb.rpc` directamente.
- **Operaciones de dinero**: se hacen exclusivamente por RPC `SECURITY DEFINER`, que validan el permiso con `_puede(recurso, acción)` y calculan los importes en la base. El navegador **no** calcula montos de acreditación.
  - Adelantos: `adelanto_tope`, `adelanto_ofertar`, `adelanto_acreditar`, `adelanto_rechazar`.
  - Contracargos: `contracargo_importar`, `contracargo_confirmar`, `contracargo_identificar_venta`, `devolucion_solicitar`.
  - Saldos: `ajustar_saldo_subcuenta` (importe con signo, bucket disponible o retenido).
- **Devoluciones**: tras `devolucion_solicitar`, el navegador llama `POST /api/payway/refunds` en `molipay-back` con el JWT del operador; el backend ejecuta la devolución en Payway.
- **TanStack Query**: factories de claves por módulo (`activityKeys`, `rbacKeys`, `financeKeys`, …) y frescura por niveles (15 s, 60 s, 10 min).
- **Dinero**: `shared/lib/money.ts` en centavos enteros.

## 6. Control de acceso (RBAC)

```mermaid
flowchart TD
  C[Catálogo de permisos\nrbac_catalog.py → seeds/rbac_catalog.sql] --> P[permission-codes.ts\n137 códigos]
  P --> R[routePermissions\nguarda de rutas y UI]
  C --> DB[has_permission · _puede · rls_tiene_permiso · is_admin]
  R -.experiencia.-> U[Operador]
  DB ==control real==> U
```

- Los permisos se definen en un catálogo (`scripts/rbac_catalog.py`) del que se generan el seed SQL y los códigos del frontend.
- El frontend usa los permisos para mostrar u ocultar rutas y acciones (`PermissionGuard`); la base los **impone**. Los códigos de UI (`customers.balance.adjust`) y los nombres de la base (recurso/acción) se vinculan con `rbac_legacy_permission_map`.
- Los usuarios del backoffice se gestionan con las Edge Functions `backoffice-user-admin` e `invite-backoffice-user` (exigen `is_admin`).

## 7. Edge Functions (`supabase/functions`)

| Función | Control | Responsabilidad |
|---|---|---|
| `alertas-criticas-email` | Secreto de cron (`ALERTAS_CRON_SECRET`) | Lee alertas críticas y envía el correo; la dispara `molipay-back`. |
| `backoffice-user-admin`, `invite-backoffice-user` | `is_admin` | Alta, edición e invitación de usuarios del backoffice. |
| `cambiar-estado-movimiento` | Authorization | Cambia el estado de un movimiento (la base valida rol). |
| `eliminar-usuario` | Permiso `customers.delete` | Elimina un usuario cliente. |
| `get-document-url` | `has_permission` | URL firmada de documentos de clientes. |
| `probar-onboarding` | `getUser` + `has_permission` | Herramienta de prueba del onboarding. |
| `crear-admin` | — | Desactivada: responde 410. |

## 8. Decisiones de diseño

| Decisión | Motivo |
|---|---|
| El esquema vive junto al backoffice | El backoffice es quien opera y evoluciona las reglas de negocio de la base. |
| Cálculo de acreditaciones en SQL | Un importe calculado en el navegador es manipulable; la base lo recalcula dentro de la misma transacción que lo contabiliza. |
| Funciones antiguas desactivadas, no borradas | `aplicar_liquidacion_lote`, `acreditar_lote`, `fn_aprobar_adelanto`, `fn_acreditar_adelanto` y `aplicar_contracargo_retenido` conservan su firma y devuelven error, por compatibilidad con registros históricos. |
| RBAC con doble capa | La UI da experiencia; la base garantiza cumplimiento. |
| Reglas de lint por capas | Evitan dependencias circulares entre features y filtran accesos directos a infraestructura. |
