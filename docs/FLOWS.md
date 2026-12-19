# Flujos de negocio de molipay-admin

El backoffice **no calcula dinero**: muestra, dispara y aprueba. Todo cálculo de acreditaciones, retenciones, deudas e impuestos vive en funciones SQL (`supabase/migrations`) que validan permisos con `_puede(recurso, acción)` y contabilizan en el ledger con `ledger_post` dentro de la misma transacción. Este documento describe cómo se encadenan.

## 1. De la venta a la acreditación

```mermaid
flowchart TD
  V[Venta aprobada\nmolipay-back → registrar_pago_payway] --> LP[Lote 'Programado'\nproyección por comercio, bandera y fecha]
  ARCH[Archivo de liquidación de Payway] --> PREV[liquidacion_previsualizar]
  PREV --> CONF[liquidacion_confirmar]
  CONF --> LPEND[Lote 'Pendiente' por renglón + excepciones]
  LPEND --> CONC[liquidacion_conciliar\nfecha de pago + marca → asiento de ingreso]
  CONC --> REV[lote_recalcular · acreditacion_revisar]
  REV --> EJ[acreditacion_ejecutar]
  EJ --> OK[Lote 'Acreditado'\nsaldo disponible del comercio]
```

Reglas:

1. **Lote Programado** es una proyección creada al cobrar: la fecha estimada surge de los días hábiles de acreditación de la bandera (`sumar_dias_habiles`) y del corte horario del día (`parametros_globales.hora_corte_ventas`, hora de Argentina).
2. **La liquidación real manda.** Al confirmar el archivo de Payway, cada renglón vincula un lote y pasa a Pendiente; las diferencias quedan como excepciones.
3. **Un lote con descuentos mayores a lo pagado** es *negativo*: el faltante sale del saldo del comercio y lo que no alcanza queda como deuda, con recupero FIFO en los lotes siguientes.
4. **Acreditar solo si corresponde la fecha.** El parámetro `acreditacion_permite_antes_de_fecha` controla si se permite acreditar antes; su valor por defecto es `true` (útil en pruebas) y debe ser `false` en producción.
5. **Saldos y ledger** se conciliarán con `saldos_conciliacion()`, que compara cada saldo contra los asientos y su detalle.
6. La subcuenta de **recaudación** funciona como cuenta puente dentro del saldo del cliente, y los efectos fuera del ledger (saldo conciliado, deudas) solo se aplican si el asiento se contabilizó.

## 2. Adelantos de acreditación

```mermaid
flowchart LR
  S[adelanto_solicitar\nempresa] --> O[adelanto_ofertar\nbackoffice fija la tasa]
  S --> R[adelanto_rechazar]
  O --> A[adelanto_aceptar\nempresa]
  O --> C[cancelar_adelanto]
  A --> AC[adelanto_acreditar\nbackoffice]
  AC --> F[compensación FIFO\nal acreditar lotes]
```

- El tope disponible lo informa `adelanto_tope`; antes de ofertar se valida la operación (`validar_operacion_comercio`).
- El adelanto por venta descuenta IIBB y Débitos y Créditos como lo haría el lote.
- Al acreditar los lotes del comercio se compensa el adelanto en orden FIFO.

## 3. Contracargos y devoluciones

```mermaid
flowchart TD
  IMP[contracargo_importar\nreporte de Payway con site_transaction_id] --> ID[contracargo_identificar_venta]
  ID --> LOTE{¿lote de la venta?}
  LOTE -->|Programado o Pendiente| RET[retención 'pendiente'\nse retiene al acreditar ESE lote]
  LOTE -->|Acreditado o sin lote| DEB[se debita del saldo\nel faltante queda como deuda]
  RET --> NEG[liquidación trae el renglón negativo\nel contracargo se vincula al lote]
  DEB --> NEG
  NEG --> CIERRE{contracargo_cambiar_estado}
  CIERRE -->|Cerrado_acreditado\ngana el comercio| DEV[se devuelve lo retenido y se anula la deuda]
  CIERRE -->|Cerrado_retenido| DEF[la retención queda definitiva]
```

- Lo retenido se guarda en la cuenta `CONTRACARGOS_RETENIDOS` hasta que Payway lo descuente o se resuelva la disputa.
- Si el reporte llega después del renglón negativo, el contracargo creado por la liquidación se completa con los datos de la venta (no se duplica el descuento).
- **Devolución al comprador**: `devolucion_solicitar` (permiso validado en la base) y luego `POST /api/payway/refunds` en `molipay-back`; el backend la envía a Payway y registra el resultado con `devolucion_resultado`. Un resultado incierto se confirma por polling de Payway.

## 4. Clientes y subcuentas

- **Alta y revisión**: el cliente completa el onboarding en `MoliPay-Enterprises`; el backoffice revisa datos y documentos (URL firmada por `get-document-url`) y habilita o rechaza. Los cambios de estado quedan en `cliente_transiciones`.
- **Subcuentas y CVU**: cada subcuenta tiene su fila de saldos (`subaccount_balances`: disponible, retenido, conciliado). El saldo **no se edita directamente**: `subaccount_balances` solo acepta cambios de funciones del ledger.
- **Ajuste de saldo**: `ajustar_saldo_subcuenta` registra un importe con signo contra un *bucket* (disponible o retenido) como asiento del ledger, con permiso `_puede`.
- **Asignación de CVU**: el backoffice llama a `POST /api/bdc/check-alias` y `POST /api/bdc/assign-cvu` de `molipay-back` con la sesión del operador. El backend comprueba el permiso `customers.cvu.manage`, crea la sub-cuenta en BDC (el banco emite el CVU) y devuelve el CVU y el alias definitivos.

## 5. Impuestos

- **Catálogo y asignaciones** (`taxes`, `tax_rates`, `tax_assignments`, exenciones): definen qué impuesto se aplica a cada cliente y operación (`withdrawal`, cobros, etc.). Al crear un cliente se le asignan impuestos por defecto.
- **Cálculo**: `_tax_breakdown` devuelve las líneas de impuesto de una operación; `_tax_ledger_lines` las convierte en asientos, una por impuesto, contra `IMPUESTOS_RETENIDOS`.
- **Presentaciones**: IIBB por tramos parametrizables y Débitos y Créditos con calendario de vencimientos (`tax_filing_*`, `dyc_filings_*`), conciliación por tramo y registro de exportaciones.
- **Exenciones**: `tax_exemptions_expire` permite simular (modo `dry_run`) y ejecutar el vencimiento de exenciones.

## 6. Reportes y cumplimiento

- **Dashboards** (clientes, financiero, impuestos, rentabilidad) y **reportes** BCRA/AFIP/UIF salen de funciones SQL con un criterio único de cálculo, de modo que dashboards, calendario y reportes muestran las mismas cifras.
- **Cumplimiento**: límites de cobro y reglas PLAFT (`compliance_limite_cobros_plaft`) generan bloqueos y alertas; el centro de alertas lista las críticas y `molipay-back` dispara el correo de alertas críticas.
- **Fondos**: `fondos_registrar_saldo_banco` registra el saldo bancario real para compararlo con los saldos de clientes y de la plataforma.

## 7. Usuarios del backoffice

1. Un administrador invita al usuario (`invite-backoffice-user`), que define su clave en `/definir-clave`.
2. Se le asigna un rol; cada rol agrupa permisos del catálogo RBAC.
3. Toda acción sensible pasa por una función SQL que valida el permiso y deja registro (`activity`, eventos de seguridad).
