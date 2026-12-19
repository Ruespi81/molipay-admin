# Desarrollo, base de datos y despliegue de molipay-admin

## 1. Requisitos

- [Bun](https://bun.sh) (`bun.lock`; también existe `package-lock.json`).
- Un proyecto Supabase destino para las migraciones y las Edge Functions.
- Para devoluciones de Payway: `molipay-back` accesible y con el origen del backoffice permitido por CORS (`CORS_ALLOWED_ORIGINS`).

## 2. Ejecución local

```sh
bun install
cp .env.example .env
bun run dev
```

| Variable | Uso |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Cliente de Supabase. |
| `VITE_BACKEND_URL` | Base de `molipay-back`. Por defecto `http://localhost:3000`; en producción es obligatoria. |
| `VITE_STORAGE_BUCKET` | Bucket de documentos. Por defecto `kyc`. |

## 3. Calidad y pruebas

```sh
bun run lint
bun run test         # Vitest: 19 archivos, 89 casos
bun run typecheck    # chequeo de tipos (tsc --noEmit)
bun run format:check # Prettier en modo verificación
bun run build
```

Cobertura automatizada: esquemas de autenticación, usuarios del backoffice, APIs externas, reglas de pruebas masivas, consultas RBAC, impuestos (registro IIBB y reportes), almacenamiento, edge functions, helpers de errores y de consultas, tiempo real y utilidades (dinero, formato, enum).

Verificación de la base de datos (no automatizada):

| Script | Qué verifica |
|---|---|
| `supabase/verifications/20261027_ledger_tests.sql` | Pruebas del ledger. Corren en una transacción con `ROLLBACK`, con clientes y subcuentas propios; imprimen `LEDGER OK` si todo pasa. Ejecutar como `postgres` tras aplicar las migraciones del ledger. |
| `supabase/verifications/20261026120000_subaccounts_split_balances.sql` | Totales de saldos antes y después de separar `subaccount_balances`, y pruebas de humo con `ROLLBACK`. |
| `supabase/tests/reportes_consultas.sql` | Consultas de reportes. |

`test.md` es un plan de pruebas manuales, no una suite ejecutable.

## 4. Base de datos y migraciones

- Las migraciones están en `supabase/migrations` (131 archivos, nombre `AAAAMMDDHHMMSS_descripcion.sql`). El primero, `20261005224751_remote_schema.sql`, es el volcado base del proyecto; los siguientes lo evolucionan.
- Se aplican **en orden** con la CLI de Supabase. Cada archivo está pensado como una transacción y la mayoría fija `lock_timeout`.
- `supabase/rollback/` guarda reversiones de migraciones críticas (por ejemplo del ledger). No todas las migraciones tienen reversión.
- `supabase/seeds/rbac_catalog.sql` se genera con `scripts/rbac_catalog.py`; no editarlo a mano.
- Después de una migración que cambie tablas o RPC, regenerar `src/infrastructure/supabase/database.types.ts`.
- El grafo de conocimiento del ecosistema (`graphify-tools`) se actualiza con `molipay_graph.py rebuild` tras una migración nueva.

### Orden temporal de los cambios

| Período | Temas |
|---|---|
| Octubre 2026 | Esquema base, endurecimiento RLS (`20261010000000`), separación de saldos por subcuenta, renombrado a `subaccounts`/`transactions`, ledger de doble partida, módulo de acreditaciones y motor de alertas. |
| Noviembre 2026 | Modelo RBAC (`20261104100000`), onboarding de personas jurídicas, IIBB y Débitos y Créditos, adelantos, contracargos con retención, dashboards, fondos. |
| Diciembre 2026 | Guarda contra sobrecobro de links y permisos de RPC de cobro (`20261217100000`), adelantos multicomercio, reportes automáticos y coherentes, contracargos con impuestos, PLAFT, API pública de transferencias, cierre de transferencias solo por backend. |

## 5. Edge Functions

```sh
supabase functions deploy <nombre>
```

Las funciones del backoffice están en `supabase/functions/`. Los secretos (`SUPABASE_SERVICE_ROLE_KEY`, `RESEND_API_KEY`, `ALERTAS_CRON_SECRET`, etc.) se configuran con `supabase secrets set`, nunca en el repositorio.

## 6. Build y despliegue

`bun run build` genera el bundle de TanStack Start con Nitro (destino por defecto Cloudflare; no hay `wrangler` en la raíz). El repositorio no define un pipeline de despliegue.

## 7. Checklist de un entorno productivo

1. Migraciones aplicadas en orden y `database.types.ts` regenerado.
2. `acreditacion_permite_antes_de_fecha = 'false'` en `parametros_globales`.
3. `VITE_BACKEND_URL` apuntando al backend productivo y el origen del backoffice en `CORS_ALLOWED_ORIGINS` de `molipay-back`.
4. Edge Functions desplegadas y secretos cargados.
5. `permitir_retiro_sin_banco = 'false'` cuando BDC está conectado (los retiros pasan por reserva → banco → confirmación).

## 8. Convenciones útiles

- **Asignación de CVU**: la pantalla de CVU pide el CVU real a `molipay-back` (`POST /api/bdc/assign-cvu`) con la sesión del operador; el backend verifica el permiso `customers.cvu.manage` y crea la sub-cuenta en BDC con un `originId` derivado de la clave de idempotencia, de modo que reintentar nunca duplica la cuenta. Si el banco no responde, el flujo deja un CVU provisional claramente marcado para reasignar.
- **Cierre de contracargos**: se hace con `contracargo_cambiar_estado`.
- **Dinero**: usar `shared/lib/money.ts` (centavos enteros) para cálculos; `round2` queda para presentación.
