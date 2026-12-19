# Seguridad de molipay-admin

## 1. Modelo

El backoffice y la base comparten un único modelo de seguridad: **el navegador pide, la base decide**. La aplicación usa la anon key con la sesión del operador; cada tabla tiene RLS y cada operación sensible pasa por una función SQL que valida el permiso. Las comprobaciones de la interfaz (`PermissionGuard`, `routePermissions`) solo ordenan la experiencia.

## 2. Autenticación

- Supabase Auth con correo y contraseña. Las contraseñas del backoffice se definen en `/definir-clave` tras una invitación.
- Política de contraseña en cliente (`features/auth/password-policy.ts`): mínimo 10 caracteres, con letras y números. El control definitivo es el de Supabase Auth.
- La caché de consultas se vacía al cerrar sesión o cambiar de usuario (`app/session-cache.ts`).

## 3. Autorización

| Capa | Mecanismo |
|---|---|
| Rutas | `routes/admin.tsx` aplica `routePermissions` a todo `/admin`; una ruta sin mapear exige rol Administrador. |
| Interfaz | `PermissionGuard` y `access-gate` muestran u ocultan acciones. |
| Base de datos | `has_permission(código)`, `rls_tiene_permiso`, `_puede(recurso, acción)` e `is_admin()` dentro de políticas RLS y funciones. |
| Edge Functions | `is_admin`, `has_permission` o `requirePermission` según la función (`supabase/functions/_shared/backoffice.ts`). |

Los permisos nacen en un único catálogo (`scripts/rbac_catalog.py`) y se materializan en el seed SQL, en `permission-codes.ts` (137 códigos) y en la tabla de equivalencias con los permisos legados.

## 4. Operaciones de dinero

- Las RPC que mueven dinero validan `_puede` y **recalculan los importes en la base**: `adelanto_ofertar`, `adelanto_acreditar`, `contracargo_importar`, `contracargo_confirmar`, `devolucion_solicitar`, `ajustar_saldo_subcuenta`.
- Las funciones antiguas que aceptaban importes calculados en el navegador (`aplicar_liquidacion_lote`, `acreditar_lote`, `fn_acreditar_adelanto`, `fn_aprobar_adelanto`, `aplicar_contracargo_retenido`) están **desactivadas**: conservan la firma y lanzan error.
- `confirmar_transferencia_bdc` y el cierre contable de transferencias están reservados al backend (`20261211120000_bdc_settle_backend_only.sql`).
- `subaccount_balances` solo acepta escrituras de funciones del ledger; los usuarios autenticados únicamente la leen. Los asientos del ledger son inmutables.
- `lotes_acreditacion` es de solo lectura desde el navegador.

## 5. Protección de información

- **Documentos de clientes**: se entregan por URL firmada mediante `get-document-url`, que verifica el permiso del operador.
- **Eventos de seguridad**: se registran con `security_event_record`, que valida contra un catálogo y filtra claves sensibles.
- **Actividad**: el módulo `activity` deja trazabilidad de acciones del backoffice.
- **Datos personales**: reportes y exportaciones (`xlsx`, `jspdf`) se generan en el navegador del operador con los datos a los que su sesión ya tiene acceso.

## 6. Configuración y secretos

| Elemento | Regla |
|---|---|
| Variables `VITE_*` | Públicas (se incluyen en el bundle): `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_BACKEND_URL`, `VITE_STORAGE_BUCKET`. |
| `service_role` | Solo en Edge Functions y en `molipay-back`. Nunca en este frontend. |
| Archivos locales con llaves | `.env` y similares están ignorados por Git; los scripts de utilidad con credenciales no deben versionarse ni conservarse en el árbol de trabajo. |
| `ALERTAS_CRON_SECRET` | Secreto compartido entre `molipay-back` y la función `alertas-criticas-email`. |

## 7. Buenas prácticas de operación

- Cada función de dinero declara sus permisos de forma explícita (`REVOKE ALL … FROM PUBLIC, anon` y `GRANT` al rol que corresponda), porque PostgreSQL concede `EXECUTE` a `PUBLIC` por defecto. Las RPC de cobro (`registrar_pago_payway`, `registrar_pago_link_completo`) las ejecuta únicamente `service_role`, es decir, `molipay-back`.
- Los cobros de un mismo link se serializan con un bloqueo de fila y una guarda (`tg_link_pago_sin_sobrecobro`): la suma de pagos aprobados nunca supera el total del link.
- Los parámetros de negocio con efecto en el dinero se configuran por entorno: en producción, `acreditacion_permite_antes_de_fecha = 'false'` y `permitir_retiro_sin_banco = 'false'`; los valores por defecto están pensados para pruebas.
