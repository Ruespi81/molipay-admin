<div align="center">

# 🛠️ molipay-admin

**El backoffice de MoliPay y la fuente de verdad del esquema de datos**

Clientes · Acreditaciones · Adelantos · Contracargos · Impuestos · Reportes · Alertas · RBAC

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)
![TanStack Start](https://img.shields.io/badge/TanStack%20Start-1.168-FF4154)
![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-131%20migraciones-4169E1?logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/tests-89%20✓-success)

</div>

---

## 📚 Índice

- [✨ Qué es](#-qué-es)
- [🧰 Stack y versiones](#-stack-y-versiones)
- [🚀 Puesta en marcha local](#-puesta-en-marcha-local)
- [🧱 Cómo está organizado](#-cómo-está-organizado)
- [🧭 Módulos del backoffice](#-módulos-del-backoffice)
- [🗄️ La base de datos](#️-la-base-de-datos)
- [🛡️ Seguridad por diseño](#️-seguridad-por-diseño)
- [🧪 Pruebas y calidad](#-pruebas-y-calidad)
- [📖 Documentación](#-documentación)

---

## ✨ Qué es

Este repositorio reúne **dos cosas que evolucionan juntas**:

1. 🖥️ **La aplicación de administración** para el equipo de MoliPay: alta y revisión de clientes, acreditación de ventas, adelantos, contracargos, impuestos, reportes regulatorios y alertas.
2. 🗄️ **El esquema de Supabase** (`supabase/`): migraciones, funciones SQL con las reglas de dinero, Edge Functions, seeds y scripts de verificación. [`MoliPay-Enterprises`](../MoliPay-Enterprises/README.md) y [`molipay-back`](../molipay-back/README.md) usan este esquema.

```text
 👩‍💼 Operador ─► 🛠️ molipay-admin ─┬─► 🗄️ Supabase (RLS + RPC con permisos RBAC)
                                  └─► 💳 molipay-back (devoluciones de Payway, alta de CVU)
```

## 🧰 Stack y versiones

| Capa | Tecnología | Versión |
|---|---|---|
| ⚛️ UI | React | `^19.2` |
| 🧭 Framework / Router | TanStack Start · Router | `1.168` · `1.170` |
| 🔄 Estado de servidor | TanStack Query | `^5.83` |
| 🏗️ Build | Vite · Nitro | `^7.3` · `3.0 beta` |
| 🟦 Lenguaje | TypeScript | `^5.8` |
| 🎨 Estilos | Tailwind CSS · Radix UI | `^4.2` |
| 📈 Gráficos / exportación | Recharts · xlsx · jsPDF | `^2.15` · `^0.18` · `^4.2` |
| 📝 Formularios | React Hook Form · Zod | `^7.71` · `^3.24` |
| 🗄️ Datos | `@supabase/supabase-js` · Postgres | `^2.112` |
| 🧪 Tests | Vitest | `^5.0` |

## 🚀 Puesta en marcha local

**Requisitos:** [Bun](https://bun.sh) y un proyecto Supabase. Para devoluciones y alta de CVU, [`molipay-back`](../molipay-back/README.md) corriendo.

```bash
# 1️⃣ Instalar dependencias
bun install

# 2️⃣ Crear el archivo de entorno
cp .env.example .env

# 3️⃣ Completar VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY y VITE_BACKEND_URL

# 4️⃣ Levantar el entorno de desarrollo
bun run dev
```

| Comando | Descripción |
|---|---|
| `bun run dev` | 🔥 Servidor de desarrollo |
| `bun run build` | 📦 Build de producción |
| `bun run lint` · `bun run format` | 🔎 ESLint · 🎨 Prettier |
| `bun run test` | 🧪 Vitest |
| `bun run typecheck` | 🟦 Chequeo de tipos |
| `bun run format:check` | 🎨 Verifica el formato |
| `bun run gen:kb` | 📚 Regenera la navegación de la base de conocimiento |
| `bun run gen:docs` | 🗺️ Regenera `docs/comportamiento-plataforma.md` desde las rutas |

### 🗄️ Preparar la base (una vez)

```bash
supabase link --project-ref <tu-proyecto>
supabase db push          # aplica supabase/migrations en orden
supabase functions deploy # publica las Edge Functions del backoffice
```

> 💡 Tras una migración que cambie tablas o funciones, regenera los tipos de `src/infrastructure/supabase/database.types.ts`.

## 🧱 Cómo está organizado

```text
src/
├── 🚪 routes/           81 rutas por archivo · admin.tsx es el layout protegido
├── 🧩 features/         Un directorio por módulo (customers, payment-links, taxes…)
├── 🔌 infrastructure/   Supabase, auth, storage y Edge Functions
├── 🧰 shared/           Dinero, errores, formato, UI y formularios
└── 🏠 app/              Env, query client, shell y feature flags
supabase/
├── 🗃️ migrations/       131 migraciones: esquema, RPC, RLS, ledger
├── ⚡ functions/         8 Edge Functions + _shared
├── ↩️ rollback/         Reversiones de migraciones críticas
├── 🌱 seeds/ · seed/    Catálogo RBAC y datos base
└── ✅ verifications/    Scripts SQL de comprobación (ledger, saldos)
```

## 🧭 Módulos del backoffice

| | Módulo | Qué resuelve |
|---|---|---|
| 👥 | `customers` | Clientes, revisión de onboarding y documentos, subcuentas, CVU y ajustes de saldo |
| 🏪 | `merchants` | Comercios, banderas y métodos de pago |
| 🔗 | `payment-links` | Lotes, liquidaciones, acreditaciones, adelantos, contracargos y calendario |
| 🧾 | `taxes` | IIBB, Débitos y Créditos, exenciones y presentaciones |
| 📑 | `regulatory-reports` · `finance` | Reportes BCRA/AFIP/UIF y conciliación de fondos |
| 🚨 | `alerts` | Centro de alertas, parámetros y bloqueos |
| 🔌 | `external-apis` | APIs y endpoints expuestos a comercios |
| 🔐 | `rbac` · `backoffice-users` | Roles, permisos y usuarios del equipo |

## 🗄️ La base de datos

- 📒 **Ledger de doble partida**: todo movimiento de saldo pasa por `ledger_post` (asientos inmutables, debe = haber).
- 🔁 **Acreditaciones calculadas en SQL**: el backoffice muestra y aprueba; la base calcula.
- 🔐 **RBAC en la base**: `has_permission`, `_puede` y RLS aplican los permisos reales.
- 📈 **Línea de tiempo**: octubre (esquema, ledger, acreditaciones) → noviembre (RBAC, impuestos, adelantos) → diciembre (reportes, PLAFT, guardas de cobro).

## 🛡️ Seguridad por diseño

- 🔑 Permisos definidos en un único catálogo (`scripts/rbac_catalog.py`) y aplicados en la base.
- 🧮 Los importes de acreditación, adelantos y contracargos los calcula SQL.
- 🚫 Los saldos solo cambian dentro de `ledger_post`.
- 🧾 Auditoría de actividad y eventos de seguridad.

## 🧪 Pruebas y calidad

```bash
bun run test        # 89 pruebas · 19 archivos
bun run typecheck
```

> ♻️ **Integración continua:** `.github/workflows/ci.yml` ejecuta tipos, lint, formato, pruebas y build en cada cambio.

Además, `supabase/verifications/` incluye scripts SQL que corren en una transacción con `ROLLBACK` (por ejemplo `20261027_ledger_tests.sql`, que imprime `LEDGER OK`).

## 📖 Documentación

| 📄 Documento | Contenido |
|---|---|
| [📗 Manual del operador](docs/manual/MANUAL_OPERADOR.md) | Cómo usar el backoffice, paso a paso, con puntos de captura |
| [🧭 CODE_GUIDE](docs/CODE_GUIDE.md) | Recorrido por el código y por el esquema, con recetas |
| [🏛️ ARCHITECTURE](docs/ARCHITECTURE.md) | Capas, módulos, rutas, datos y RBAC |
| [🔄 FLOWS](docs/FLOWS.md) | Acreditaciones, adelantos, contracargos, impuestos, reportes |
| [🛡️ SECURITY](docs/SECURITY.md) | Modelo de permisos y controles |
| [🛠️ DEVELOPMENT](docs/DEVELOPMENT.md) | Entorno, migraciones, Edge Functions y despliegue |
| [📐 architecture/](docs/architecture/README.md) | Decisiones de diseño y reglas de lint |

🗃️ Historial de decisiones (`ESTADO_ACTUAL.md`, actas de reunión…) y su vigencia: [`../docs/ecosistema/DOCUMENTACION_PREVIA.md`](../docs/ecosistema/DOCUMENTACION_PREVIA.md)

🌍 Visión del ecosistema completo: [`../docs/ecosistema/`](../docs/ecosistema/README.md)
