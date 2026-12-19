# Contrato del Calendario de Acreditaciones

> Especificación técnica para que `MollyPay-Enterprises` (app empresa) y
> `admin.molipay.com` (backoffice) muestren el mismo calendario con la
> misma fuente de verdad.
>
> **Fecha:** 2026-10-09
> **Migración SQL:** `supabase/migrations/20261009130000_calendario_enhance.sql`

---

## 🎯 Objetivo

El comercio debe ver un único calendario con:

1. **4 cards de cabecera** (saldos reales, no estimaciones opacas).
2. **Grilla mensual** con el monto por día, badge amarillo si hay adelanto reservado y remanente libre.
3. **Modal/drawer de detalle** al tocar el día, con desglose de bruto → neto.
4. **Acciones claras**: `[ ⚡ Solicitar adelanto ]` si está libre, `[ 👁️ Ver ticket ]` si ya tiene uno en curso.
5. **Botón de export** Excel y PDF del día.

La diferencia entre admin y empresa:

| | Admin (`admin.molipay.com`) | Empresa (`MollyPay-Enterprises`) |
|---|---|---|
| Ruta | `/admin/comercios/link-pago/calendario-acreditaciones` | `/app/liquidaciones` (calendario) |
| Filtro comercio | selector manual (puede ser "Todos") | **forzado al comercio del usuario logueado** (`legajo_de_sesion()` → `comercios.id`) |
| Acciones | aprobar / rechazar / acreditar adelantos | solicitar adelanto / ver ticket |
| Texto botones | "Adelantar" / "Ver Ticket" | "Solicitar Adelanto" / "Ver mi Ticket" |
| KPI global pool | sí (lo ve admin) | **no** (no le importa al comercio) |

El **shape de las queries es el mismo**; solo cambia cómo se filtran y qué botones se muestran.

---

## 📡 RPCs (Supabase Postgres)

Todas son `SECURITY DEFINER` + `STABLE` para que el plan de queries las cachee. La app empresa **debe** llamarlas vía `supabase.rpc(...)` con el cliente autenticado del comercio (RLS sigue activa para tablas directas).

### 1. `calendario_resumen_saldos(p_comercio_id uuid DEFAULT NULL)`

**Header de las 4 cards.**

```ts
// Empresa
const { data } = await supabase.rpc("calendario_resumen_saldos", {
  p_comercio_id: comercioIdDelUsuarioLogueado,  // nunca null
});

// Admin
const { data } = await supabase.rpc("calendario_resumen_saldos", {
  p_comercio_id: null,                          // agregado plataforma
  // o un UUID específico si hay un filtro de comercio
});
```

**Response shape:**

```ts
type ResumenSaldos = {
  falta_cobrar: number;        // Ventas sin lote_acreditacion
  por_acreditar: number;       // Σ importe_neto de lotes NO Acreditados
  adelantos_en_curso: number;  // Σ monto_por_acreditar Pendiente + Aprobado
  disponible_real: number;     // por_acreditar - adelantos_en_curso (≥ 0)
};
```

**Cómo se muestra cada card:**

| Card | Valor | Subtítulo | Color |
|---|---|---|---|
| Falta cobrar | `falta_cobrar` | "Ventas sin lote aún" | neutral |
| Por acreditar | `por_acreditar` | "Lotes no Acreditados" | azul |
| Adelantos en curso | `adelantos_en_curso` | "Pendiente + Aprobado" | ámbar |
| Disponible real | `disponible_real` | "Por acreditar − en curso" | verde |

---

### 2. `calendario_acreditaciones_v2(p_mes, p_anio, p_comercio_id, p_bandera, p_estado)`

**Grilla del mes indexada por fecha de ACREDITACIÓN (no de venta).**

```ts
// Empresa
const { data } = await supabase.rpc("calendario_acreditaciones_v2", {
  p_mes: 10,
  p_anio: 2026,
  p_comercio_id: comercioIdDelUsuarioLogueado,  // siempre set
  p_bandera: null,                              // o "Visa", "Mastercard"…
  p_estado: null,                               // o "programado", "pendiente", …
});

// Admin
const { data } = await supabase.rpc("calendario_acreditaciones_v2", {
  p_mes: 10,
  p_anio: 2026,
  p_comercio_id: null,                          // null = todos
  p_bandera: null,
  p_estado: null,
});
```

**Response shape (array):**

```ts
type CalendarioAcreditacion = {
  id: string;                                  // uuid del lote
  codigo: string;                              // ej: "LOTE-2026-10-09-001"
  comercio_id: string;
  comercio_nombre: string;
  comercio_legajo: string;
  bandera: string;                             // "Visa", "Mastercard", "Amex"…
  fecha_venta: string;                         // YYYY-MM-DD
  fecha_acreditacion: string;                  // YYYY-MM-DD (la que indexa la grilla)
  dias_habiles_aplicados: number | null;
  cantidad_operaciones: number;
  importe_bruto: number;
  impuestos: number;
  tasa_payway_pct: number;
  tasa_payway_monto: number;
  tasa_molipay_pct: number;
  tasa_molipay_monto: number;
  comision_cierre_lote_monto: number;
  contracargo_monto: number;
  importe_neto: number;
  estado_lote: string;                         // "Programado", "Pendiente", "Acreditado", "Contracargo", "Rechazado"
  estado_calculado:                            // el que muestra la UI
    "programado" | "pendiente" | "acreditado" | "contracargo" | "cancelado";
  adelantos_reservados_total: number;          // Σ adelantos del comercio Pendiente/Aprobado
  adelantos_aplicados_dia: number;             // LEAST(neto_dia, total_reservado)
};
```

**Cómo se agrupan en la grilla:**

```ts
// Pseudocódigo de la UI
const map = new Map<string, CalendarioAcreditacion[]>();
for (const a of items) {
  if (!map.has(a.fecha_acreditacion)) map.set(a.fecha_acreditacion, []);
  map.get(a.fecha_acreditacion)!.push(a);
}
// Iterar los días del mes y consultar `map.get(YYYY-MM-DD)`
```

**Cálculo de "tiene adelanto reservado" (para el badge amarillo):**

```ts
const tieneAdelanto = (itemsDelDia: CalendarioAcreditacion[]) =>
  itemsDelDia.some((i) => i.adelantos_aplicados_dia > 0);
```

**Cálculo del remanente libre (botón Solicitar Adelanto):**

```ts
const netoTotal = itemsDelDia.reduce((s, i) => s + i.importe_neto, 0);
const adelantoTotal = itemsDelDia.reduce((s, i) => s + i.adelantos_aplicados_dia, 0);
const remanente = Math.max(netoTotal - adelantoTotal, 0);
```

---

### 3. `calendario_adelantos_por_dia(p_comercio_id uuid, p_fecha date DEFAULT NULL)`

**Lista los adelantos del comercio para mostrar en el modal de detalle del día.**

```ts
// Empresa, abriendo el día 09/10/2026
const { data } = await supabase.rpc("calendario_adelantos_por_dia", {
  p_comercio_id: comercioIdDelUsuarioLogueado,
  p_fecha: "2026-10-09",
});
```

**Response shape (array):**

```ts
type AdelantoParaCalendario = {
  id: string;
  monto_solicitado: number;
  monto_por_acreditar: number | null;
  plazo_original_dias: number;
  plazo_adelantado_dias: number;
  tasa_interes_pct: number | null;
  estado: "Pendiente" | "Aprobado" | "Acreditado" | "Rechazado" | "Cancelado";
  fecha_solicitud: string;
  fecha_resolucion: string | null;
  fecha_acreditacion: string | null;
  motivo: string | null;
};
```

**Cómo se muestra en el modal:**

- Banner amarillo arriba con cada adelanto no Acreditado ni Rechazado ni Cancelado: "Aprobado · $X · Tkt #XXXXXXXX".
- Click en el banner → deep link a la pantalla del ticket:
  - Admin: `/admin/comercios/link-pago/adelantos?comercio=X&adelanto=Y`
  - Empresa: `/app/adelantos?adelanto=Y`

---

### 4. `calendario_exportar_dia(p_fecha date, p_comercio_id uuid DEFAULT NULL)`

**Filas para el botón "Exportar" del modal (Excel/PDF).**

```ts
const { data } = await supabase.rpc("calendario_exportar_dia", {
  p_fecha: "2026-10-09",
  p_comercio_id: comercioIdDelUsuarioLogueado,  // null = todos
});
```

**Response shape:** mismo que el modal de detalle, sin los adelantos.

---

### 5. `getMinMontoAdelanto()`

No es RPC: lee `parametros_globales` con `clave = 'min_monto_adelanto'`.

```ts
// En el cliente
const { data } = await supabase
  .from("parametros_globales")
  .select("valor")
  .eq("clave", "min_monto_adelanto")
  .maybeSingle();
const minMonto = data?.valor ? Number(data.valor) : 100;
```

Si no está seteado, **default 100** (la migración lo crea con ese valor).

**Uso en UI:** deshabilitar el botón `[ Solicitar Adelanto ]` si `remanente < minMonto`.

---

## 🔄 Realtime

La app empresa debe subscribirse a `postgres_changes` para invalidar las queries cuando hay cambios en lotes o adelantos:

```ts
const ch = supabase
  .channel("realtime-calendario-empresa")
  .on("postgres_changes",
    { event: "*", schema: "public", table: "lotes_acreditacion" },
    () => {
      queryClient.invalidateQueries({ queryKey: ["calendario-acreditaciones"] });
      queryClient.invalidateQueries({ queryKey: ["calendario-resumen"] });
    })
  .on("postgres_changes",
    { event: "*", schema: "public", table: "adelantos" },
    () => {
      queryClient.invalidateQueries({ queryKey: ["calendario-acreditaciones"] });
      queryClient.invalidateQueries({ queryKey: ["calendario-resumen"] });
      queryClient.invalidateQueries({ queryKey: ["calendario-adelantos-dia"] });
    })
  .subscribe();
```

> Importante: la app empresa debe filtrar por su propio `comercio_id` (vía `legajo_de_sesion()`). El admin recibe los eventos de TODOS los comercios.

---

## 📐 Layout de la pantalla (mocks ASCII)

```
┌─────────────────────────────────────────────────────────────────────┐
│  CALENDARIO DE ACREDITACIONES                          [Hoy] [<] [>]│
├─────────────────────────────────────────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│ │Falta     │ │Por       │ │Adelantos │ │Disponible│                │
│ │cobrar    │ │acreditar │ │en curso  │ │real      │                │
│ │$ 0,00    │ │$ 1.845,09│ │-$1.845,00│ │$ 0,09    │                │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘                │
├─────────────────────────────────────────────────────────────────────┤
│ ┌───┬───┬───┬───┬───┬───┬───┐                                       │
│ │ L │ M │ M │ J │ V │ S │ D │                                       │
│ ├───┼───┼───┼───┼───┼───┼───┤                                       │
│ │   │   │ 1 │ 2 │ 3 │ 4 │ 5 │                                       │
│ ├───┼───┼───┼───┼───┼───┼───┤                                       │
│ │ 6 │ 7 │ 8 │ 9 │10 │11 │12 │                                       │
│ │   │   │   │ ★ │   │   │   │   ← día 9/10 con $1.845,09 + Adelanto│
│ └───┴───┴───┴───┴───┴───┴───┘                                       │
│                                                                     │
│ [Al tocar el 9/10 se abre el modal con el desglose de la derecha]  │
└─────────────────────────────────────────────────────────────────────┘
```

**Modal del día (al tocar 9/10):**

```
┌────────────────────────────────────────────────────┐
│  viernes 9 de octubre de 2026         [Excel][PDF]│
│  1 lote · 5 operaciones                             │
│  ─────────────────────────────────────────         │
│  Total bruto:  $ 1.845,09                          │
│  Total neto:   $ 0,00 (después del adelanto)       │
│  Adelantos:   -$ 1.845,00  (Tkt #E8D16BDE)         │
│  ─────────────────────────────────────────         │
│  Concepto                          Importe         │
│  Importe bruto del lote            $ 1.845,09      │
│  (-) Comisión MoliPay (5%)         -$   92,25      │
│  (-) Comisión PayWay (3%)          -$   55,35      │
│  (-) Comisión cierre (0.45%)       -$    8,60      │
│  (-) Impuestos                     -$   36,90      │
│  (-) Contracargo                    $ 0,00          │
│  (-) Adelanto aplicado al día      -$ 1.845,00     │
│  ════════════════════════════════════════           │
│  = Neto a depositar en Operativa   $    0,00       │
│                                                    │
│  [ 👁️ Ver mi Ticket ]   [ ⚡ Solicitar otro ]      │
│  (deshabilitado si neto restante < $100)           │
└────────────────────────────────────────────────────┘
```

---

## 🧪 Datos de prueba

Para verificar la implementación, la migración incluye:

- `parametros_globales.min_monto_adelanto = '100'` (default).

Si la DB no tiene aún la columna `dias_habiles_aplicados` en `lotes_acreditacion`, la RPC cae al fallback del catálogo de banderas (20 días por defecto).

---

## 📋 Checklist para implementar en `MollyPay-Enterprises`

- [ ] Consumir las 4 RPCs con el `comercio_id` del usuario logueado.
- [ ] Renderizar las 4 cards de cabecera con los colores del spec.
- [ ] Renderizar la grilla 7×N con el badge amarillo si `adelantos_aplicados_dia > 0`.
- [ ] Mostrar el monto del día, ops count, y tooltip con `comercio + bandera + importe_bruto`.
- [ ] Al tocar el día, abrir el modal con el desglose completo.
- [ ] Botones del modal:
  - Si NO hay adelanto: `[ ⚡ Solicitar Adelanto ]` (deshabilitado si remanente < min_monto)
  - Si YA hay adelanto: `[ 👁️ Ver mi Ticket ]` (deep link a la pantalla del ticket)
- [ ] Export Excel y PDF usando las mismas libs (`xlsx`, `jspdf` + `jspdf-autotable`).
- [ ] Subscribirse a `realtime` con `postgres_changes` sobre `lotes_acreditacion` y `adelantos`.
- [ ] Cache de queries: `staleTime` 30-60s para evitar refetch en cada navegación.
- [ ] Localizar fechas con `toLocaleDateString("es-AR")` (formato `dd/mm/yyyy`).
- [ ] Formato de moneda: `$ 1.845,09` con `toLocaleString("es-AR", { minimumFractionDigits: 2 })`.

---

## 🔐 Permisos y seguridad

- Las 4 RPCs son `SECURITY DEFINER` + `STABLE`. **El RLS sigue activo** sobre las tablas reales.
- Para la app empresa, validar siempre que el `comercio_id` que se pasa a las RPCs coincida con el del usuario logueado (vía `legajo_de_sesion()` → `comercios`).
- En el admin, se puede pasar `p_comercio_id = null` (agregado plataforma) **solo si el rol lo permite** (recomendado: solo `super_admin` o `finanzas`).
- `adelantos` y `lotes_acreditacion` ya tienen RLS configuradas — no se necesita policy adicional para que las RPCs funcionen.

---

## ❓ Contacto

Cualquier duda sobre el contrato: ver `admin.molipay.com/src/lib/api/calendario-acreditaciones.ts` (el cliente del admin) que ya tiene los tipos y los `dataAccessError` listos para reusar.
