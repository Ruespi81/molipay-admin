# 🧭 Guía del código de molipay-admin

Un recorrido para entender la aplicación **y** el esquema de datos que la acompaña.

## 1. Por dónde empezar

| Orden | Archivo | Qué vas a aprender |
|---|---|---|
| 1️⃣ | `src/routes/admin.tsx` | El layout protegido y cómo se aplican los permisos por ruta. |
| 2️⃣ | `src/features/rbac/route-permissions.ts` y `permission-codes.ts` | El mapa de permisos de toda la app. |
| 3️⃣ | `src/features/payment-links/advances.supabase.ts` | Un módulo que mueve dinero: solo llama RPC. |
| 4️⃣ | `supabase/migrations/20261027103000_ledger_posting.sql` | El corazón contable: `ledger_post`. |
| 5️⃣ | `supabase/migrations/20261030110000_acreditaciones_rpcs.sql` | El flujo de venta → acreditación (el comentario inicial lo resume). |
| 6️⃣ | `supabase/verifications/20261027_ledger_tests.sql` | Cómo se prueba el ledger. |

## 2. Dos mundos, una convención

```text
Navegador (TypeScript)                       Base de datos (SQL)
─────────────────────                        ───────────────────
features/*/…supabase.ts   ── sb.rpc() ──►    función SECURITY DEFINER
   muestra y dispara                            ├─ valida permiso: _puede('recurso','accion')
                                                ├─ calcula importes
                                                └─ ledger_post(...) en una transacción
```

El navegador **muestra, dispara y aprueba**; la base **valida, calcula y contabiliza**. Por eso las pantallas son simples y los números siempre coinciden entre dashboards, reportes y calendario.

## 3. Ideas clave

### 📒 3.1 El ledger
`ledger_post(transacción, clave, líneas, estado)` es la única vía para mover saldos. Bloquea la operación, ignora una etapa ya contabilizada (idempotente), valida que **debe = haber**, bloquea los saldos en orden y aplica los cambios. Los asientos (`ledger_entries`) son inmutables: una corrección es un reverso.

### 🔑 3.2 RBAC en dos capas
- **Catálogo** (`scripts/rbac_catalog.py`) → genera `seeds/rbac_catalog.sql` y `permission-codes.ts`.
- **UI**: `PermissionGuard` y `routePermissions` ordenan la experiencia.
- **Base**: `has_permission`, `_puede` y RLS aplican el control real.

### 🔁 3.3 Acreditaciones
`Programado` (proyección al cobrar) → `Pendiente` (liquidación confirmada de Payway) → `Acreditado` (`acreditacion_ejecutar`). Las diferencias quedan como excepciones; los lotes con descuentos mayores a lo pagado se tratan como negativos con recupero FIFO.

### 🧾 3.4 Impuestos como líneas
Cada impuesto asignado a una operación es una línea propia en el ledger (`_tax_breakdown` → `_tax_ledger_lines`), así el historial muestra exactamente qué se retuvo y por qué.

### 🛡️ 3.5 Guardas en la base
Algunas reglas se aplican con triggers para que valgan sin importar quién escriba: por ejemplo, `tg_link_pago_sin_sobrecobro` serializa los cobros de un link y asegura que lo aprobado nunca supere su total.

## 4. Recetas

### ➕ Agregar una pantalla del backoffice
1. Crea la ruta bajo `src/routes/admin.*.tsx`.
2. Mapea su prefijo en `route-permissions.ts` con un código de `permission-codes.ts`.
3. Implementa el feature (`*.supabase.ts`, `*.queries.ts`, `components/`).
4. Si necesita un permiso nuevo: agrégalo en `scripts/rbac_catalog.py` y regenera (`python scripts/rbac_catalog.py`).

### 🗃️ Agregar una migración
1. Crea `supabase/migrations/AAAAMMDDHHMMSS_descripcion.sql`.
2. Envuélvela en `BEGIN; … COMMIT;` y fija `SET LOCAL lock_timeout`.
3. En funciones `SECURITY DEFINER`: `SET search_path = ''`, valida el permiso al inicio y declara `REVOKE ALL … FROM PUBLIC, anon` + `GRANT` al rol correcto.
4. Si el cambio es crítico, agrega su reversión en `supabase/rollback/` y una verificación en `supabase/verifications/`.
5. Regenera `database.types.ts` y documenta el cambio.

### 🔎 Entender un dato en pantalla
Busca la RPC en el archivo `*.supabase.ts` del feature, abre su definición más reciente en `migrations/` (`grep -l "FUNCTION public.<nombre>"`), y sigue las llamadas a `ledger_post` para ver los asientos que genera.

### 🧪 Probar
`bun run test` cubre las reglas puras del frontend. Para SQL, ejecuta los scripts de `supabase/verifications/` (corren con `ROLLBACK`, no dejan datos).

## 5. Convenciones

- Importes en centavos enteros con `shared/lib/money.ts`; el cálculo final siempre en la base.
- Nombres vigentes: `subaccounts`, `transactions`, `taxes`, `backoffice_users`.
- Las funciones reemplazadas se conservan con su firma y devuelven un mensaje que indica su sustituta (por ejemplo `acreditar_lote` → `acreditacion_ejecutar`).
- Toda acción sensible deja registro en actividad o eventos de seguridad.
