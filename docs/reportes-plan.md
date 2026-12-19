# Módulo de Reportes — estado, plan y dudas

Fecha: 07/12/2026. Pantalla: `/admin/administracion/reportes` (tarjetas) y `Comercios → Impuestos`.
Regla del trabajo: **no cambiar el diseño**, solo reemplazar datos fijos por datos reales.

---

## 1. Estado actual por reporte

| Tarjeta / reporte | Antes | Ahora | Fuente real |
|---|---|---|---|
| Reportes BCRA (Apartado A, B, Padrón PJ, Intraentidades) | Real | Real (sin cambios) | `bcra_presentaciones`, `bcra_partidas`, `bcra_calcular_*` |
| IIBB / SIRCUPA (Comercios → Impuestos → Ingresos Brutos) | Real | Real (sin cambios) | `tax_filings`, padrón con CRC, `.zip` ISO-8859-1 |
| Débitos y Créditos (Ley de Cheque) | Real | Real (sin cambios) | `dyc_filings`, `.txt` mensual y ajustes en `.zip` |
| Conciliaciones Bancarias | Mixto (mock si fallaba) | Sin cambios todavía | `conciliaciones_archivos` |
| **Reportes de Comisiones** | Array fijo | **Real** | RPC `reporte_comisiones` |
| **Reporte por Unidad de Negocio** | Array fijo | **Real** | RPC `reporte_unidad_negocio` |
| **Reportes de Movimientos (CUIT)** | Array fijo | **Real** | RPC `reporte_movimientos_cuit` |
| **Actividad de Usuarios** | Array fijo | **Real** | RPC `reporte_actividad` |
| **Conciliaciones BLP (Payway)** | Array fijo + análisis simulado | **Real** | RPC `reporte_blp`, `reporte_blp_renglones` |
| **Reportes de Impuestos** | Array fijo (Ganancias, IVA…) | **Real** (IIBB + DyC) | RPC `reporte_presentaciones_impuestos` |
| Reportes AFIP (F.8125 / F.8126) | Archivos inventados | **Vacío** (no hay motor) | — falta construir |
| Total de Fondos (Fórmula 1 y 2) | Datos en `fondos_total()` | Sin pantalla de reporte | `fondos_registros`, `fondos_total()` |
| Auditoría de operaciones manuales | — | Parcial (ver Actividad) | `security_events`, `rbac_audit_log`, `historial_cambios` |
| Portal: certificados de retención PDF | — | No existe | — falta construir |
| Portal: libro mayor de subcuenta | Parcial | Sin cambios | `ledger_entries` |

---

## 2. Cómo se hizo (cambios de esta entrega)

### Base de datos
Migración nueva: `supabase/migrations/20261207100000_reportes_datos_reales.sql` (**no aplicada**).
Todas las funciones son de solo lectura, `SECURITY DEFINER`, piden el permiso `reports.read`.
Mismos criterios que los dashboards financieros (`finanzas_mes`): estados APROBADO / ACREDITADO /
COMPLETADO / CONTRACARGO_GANADO y fecha de operación `_tx_operation_date`.

| Función | Qué devuelve |
|---|---|
| `reporte_comisiones(p_meses)` | Por mes y tipo (Depósitos, Transferencias, Retiros, Link de Pago, E-commerce, Cobros, Pagos): cantidad, monto operado, comisión, si el mes está en curso |
| `reporte_unidad_negocio(p_period)` | Por unidad (CVU, CVU chica U, QR, Link de Pago, E-commerce): genera MoliPay (comisiones), corresponde Payway (costo de servicio + impuestos de los lotes acreditados en el mes, repartido por venta), neto, impuestos, total operado |
| `reporte_movimientos_cuit(p_cuit)` | Depósitos/transferencias/retiros donde el CUIT es el cliente o la contraparte: ID COELSA (`id_txn`), legajo, email, CVU, fecha, monto, CVU/CUIT/nombre de la contraparte |
| `reporte_actividad(p_legajo, desde, hasta)` | Legajo de backoffice (ADM-…): eventos de seguridad y cambios RBAC de ese operador. Legajo de cliente (LPF-/LPJ-): `historial_cambios` |
| `reporte_blp()` / `reporte_blp_renglones(id)` | Archivos de liquidación Payway importados con totales (bruto, costo servicio, impuestos, neto, comisión MoliPay, cierre de lote, neto final, excepciones) y su detalle por renglón |
| `reporte_presentaciones_impuestos()` | Presentaciones vigentes de IIBB y DyC: período, tramo, creada, presentada, pagada, registros, base, monto |

### Frontend (`src/features/regulatory-reports/`)
- Nuevos: `reports.supabase.ts` (RPC), `reports.queries.ts` (claves TanStack), `reports.hooks.ts`.
- Se borraron los datos fijos de `reports.rules.ts` (`MOVEMENTS`, `ACTIVIDAD_BASE`, `taxesData`,
  `blpData`, filas de `afipData`). `TAXES_AVAILABLES` queda en IIBB y DyC.
- Cada tarjeta mantiene sus columnas, botones y textos. Se agregó solo "Cargando…" y el mensaje de error.

### Cambios mínimos de UI que hubo que hacer (para aprobar)
1. **Unidad de Negocio**: selector de mes arriba a la derecha (sin él, solo se vería el mes actual).
2. **BLP → "Cargar nuevo archivo"**: ahora lleva a Link de Pago → Liquidaciones, que es donde se
   importa y concilia de verdad el archivo de Payway. El formulario anterior guardaba el archivo pero
   nunca lo procesaba.
3. **BLP → "Analizar"**: el modal muestra los totales reales del archivo y el botón "Descargar detalle"
   (antes decía "Análisis ejecutado" sin hacer nada). "Descargar" baja un Excel con los renglones.
4. **Impuestos → "Generar reporte", "Marcar presentado/pagado" y "ZIP"**: llevan a la pantalla del
   impuesto (IIBB o DyC), que es la que genera el archivo oficial y pide comprobante. Antes solo
   cambiaban el estado en memoria.
5. **Comisiones**: la columna "Monto cobrado" se llama "Monto operado" (es el volumen, no lo cobrado).
6. **AFIP**: la tabla queda vacía hasta que exista el motor de F.8125/F.8126.

---

## 3. Lo que falta (plan)

### Fase A — rápido (datos ya existen)
- **Conciliaciones Bancarias**: sacar el fallback a mock; mostrar pendientes de imputar / rechazadas.
- **Total de Fondos**: tarjeta nueva con `fondos_total()` (Fórmula 1: obligaciones con clientes +
  impuestos retenidos; Fórmula 2: saldo en Banco de Comercio) y la diferencia.
- **Auditoría (`historial_cambios`)**: hoy casi no se llena (el insert de comercios usa columnas que no
  existen y falla en silencio). Unificar en una tabla de solo agregar con: fecha/hora, `admin_user_id`,
  operación (reversión, ajuste, acreditación), motivo, comprobante adjunto.
- **Libro mayor de subcuenta en portal**: Excel por rango desde `ledger_entries`.

### Fase B — regulatorio ARCA (requiere los diseños oficiales)

**F.8125 — Título I RG 4614 (agregadores de medios de pago)**
- Archivo `.txt` posicional, ISO-8859-1, sin separadores, números alineados a la derecha con ceros,
  texto a la izquierda con espacios, sin decimales (importes en centavos).
- Registros según el manual oficial: **1 Cabecera**, **2 Vendedores/prestadores** (por comercio),
  **3 Detalle de operaciones**.
- Origen de datos: `cliente_links_pago_pagos` + `transactions` tipo `tarjeta` + `comercios`/`clientes`.
- Flujo: generar → vista previa con totales → descargar → marcar presentado → período congelado.

**F.8126 V300 — Título II RG 4614 (cuentas virtuales / CVU)**
- Mismo formato de archivo. Registros según el manual oficial: **1 Cabecera**, **2 Cuenta**,
  **3 Integrantes de la cuenta**, **4 Movimientos mensuales**, **5 Detalle de transferencias**.
- Origen: `subaccounts`, `clientes`, `ledger_entries` (saldo a fin de mes), `transactions`.
- Umbrales de la pantalla AFIP (hoy $500.000 por transacción / $100.000 de saldo) deben venir de
  parámetros en base, no del frontend.

Las posiciones exactas de cada campo hay que transcribirlas de los manuales vigentes (ver Fuentes);
no se inventan.

**Congelamiento**: igual que BCRA/IIBB/DyC — tabla de presentaciones con versión, hash del contenido,
`generado/presentado`, y bloqueo de re-generar un período presentado sin rectificativa.

### Fase C — portal
- **Certificado de retención PDF** por comercio, período y tramo (IIBB), con número, CUIT agente,
  CUIT sujeto, base, alícuota, importe y jurisdicción.

---

## 4. Dudas para quien sepa (responder acá)

**Negocio / contable**
1. ¿MoliPay retiene **Ganancias** o **IVA**? La lista vieja los tenía, pero no hay motor para ninguno.
   Si no se retienen, quedan fuera.
2. **Unidad de negocio**: ¿qué es "CVU chica U" y cómo se identifica "Pago por QR" en los datos? Hoy no
   hay nada que los distinga, salen en $ 0.
3. **Unidad de negocio**: el costo de Payway, ¿es costo de MoliPay o lo paga el comercio? Hoy
   "Neto = Genera MoliPay − Corresponde PayWay" (como el diseño original).
4. **Comisiones**: ¿la comisión de Link de Pago/E-commerce se cuenta como la tasa MoliPay de la venta,
   o la del cierre de lote (0,45 %)? Hoy se usa `transactions.comision`.
5. **Movimientos por CUIT**: en los depósitos no se guarda el CUIT del que manda la plata (solo su CBU).
   ¿El banco (BDC) lo informa? Si sí, hay que guardarlo para que este reporte y el F.8126 lo tengan.
6. **Total de Fondos**: ¿de dónde sale el saldo real del Banco de Comercio? (API del BDC, carga manual
   diaria con comprobante, o el último extracto subido en Conciliaciones).

**Regulatorio**
7. ¿MoliPay está inscripto para presentar **F.8125**, **F.8126** o ambos? ¿Desde qué período?
8. ¿Qué versión del F.8126 corresponde (V300 u otra)? ¿Hay número de formulario/versión que ARCA asignó?
9. Umbrales del F.8126: ¿se informan todas las cuentas o solo las que superan $500.000 en el mes /
   $100.000 de saldo? ¿Son los vigentes?
10. **SIRCREB vs SIRCUPA**: hoy se genera SIRCUPA (cuentas de pago). ¿También hay que presentar SIRCREB
    (cuentas bancarias) o no aplica a MoliPay?
11. **BCRA**: ¿las plantillas `.xlsx` actuales (Apartado A, B, Padrón) ya fueron validadas con el
    regulador o hay que compararlas con una versión nueva?

**Técnico**
12. Actividad de Usuarios: ¿alcanza con eventos de seguridad + RBAC del operador, o se necesita además
    registrar cada cambio de campo (valor anterior / nuevo) en todas las pantallas?
13. Certificados PDF: ¿plantilla propia o hay un formato exigido por la jurisdicción?

---

## 5. Para que funcione
1. Aplicar las migraciones pendientes (incluida la nueva):
   `cd molipay-admin && supabase db push`
2. El usuario de backoffice necesita el permiso `reports.read`.

## Fuentes
- [AFIP — Manuales e interfaz (economía digital)](https://www.afip.gob.ar/economia-digital/ayuda/manuales.asp)
- [AFIP — Manual F.8125 (Título I, agregadores)](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8125.pdf)
- [AFIP — Manual F.8126 (Título II, cuentas)](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8126.pdf)
- [AFIP — Manual F.8126 V300](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8126V300.pdf)
- [RG 4614/2019 — Biblioteca AFIP](http://biblioteca.afip.gob.ar/dcp/REAG01004614_2019_10_24)
- [COMARB — Instructivo SIRCREB/SIRCUPA agentes](https://www.ca.gob.ar/descargas/sircreb/instructivo_sircreb-sircupa_agentes.pdf)
