# Plan final — Módulo de Reportes (para validar)

**Fecha:** 07/12/2026
**Pantalla:** Back Office → Administración → Reportes (`/admin/administracion/reportes`)
**Objetivo:** que cada reporte muestre datos reales sin cambiar el diseño.

Para cada reporte, este documento explica:
- **Cómo funciona:** de dónde salen los datos y cómo se calculan.
- **Qué hay en pantalla.**
- **Cómo queda.**
- **Qué falta.**
- **Qué hay que confirmar.**

---

## Antes de validar

- Los reportes nuevos dependen de la migración `supabase/migrations/20261207100000_reportes_datos_reales.sql`, que **todavía no está aplicada**. Se aplica desde `molipay-admin` con `supabase db push`.
- El usuario de backoffice necesita el permiso **`reports.read`**. Sin él, los reportes responden "Sin permiso".
- Todas las consultas son de solo lectura: no modifican nada en la base.
- **Qué operación cuenta** en Comisiones y Unidad de Negocio: solo las que están en estado APROBADO, ACREDITADO, COMPLETADO o CONTRACARGO_GANADO. Es el mismo criterio de los dashboards financieros.
- **Qué fecha se usa:** la fecha de la operación.
- El código compila sin errores. **No se probó con datos reales** porque la migración no está aplicada.

**Resumen de estado:**

| Reporte | Antes | Ahora |
|---|---|---|
| Comisiones | Datos fijos | Real |
| Unidad de Negocio | Datos fijos | Real |
| Movimientos por CUIT | Datos fijos | Real |
| Actividad de Usuarios | Datos fijos | Real |
| Conciliaciones BLP | Datos fijos y análisis simulado | Real |
| Impuestos | Datos fijos | Real |
| AFIP (F.8125 / F.8126) | Archivos inventados | Vacío: falta construir |
| BCRA | Real | Sin cambios |
| Conciliaciones Bancarias | Real, con datos de prueba si falla | Sin cambios: falta ajustar |
| Total de Fondos | No existía | Falta construir |

---

## 1. Reportes de Comisiones

**Cómo funciona**
- Agrupa las operaciones por mes y por tipo:

| Tipo en la base | Se muestra como |
|---|---|
| `deposito` | Depósitos |
| `transferencia` | Transferencias |
| `retiro` | Retiros |
| `cobro_pct` | Cobros |
| `pago_pct` | Pagos |
| `tarjeta` con canal `ecommerce` | E-commerce |
| `tarjeta` con otro canal (o sin canal) | Link de Pago |

- **Cantidad:** número de operaciones.
- **Monto operado:** suma del monto de las operaciones.
- **Comisión:** suma de la comisión de MoliPay **sin IVA** registrada en cada operación. En Link de Pago es la tasa sobre la venta, no la de cierre de lote (confirmado).
- **IVA:** IVA débito fiscal de esa comisión, en columna separada. En CVU sale del libro mayor (`IVA_DEBITO_FISCAL`) de la operación; en Link de Pago y E-commerce, del lote de acreditación de la venta.
- Siempre muestra los últimos 12 meses. El mes actual va marcado como "En curso".

**Qué hay en pantalla**
- Aviso arriba: los períodos "En curso" corresponden al mes actual y se van acumulando.
- Tabla con estas columnas:

| Columna | Filtro | Orden |
|---|---|---|
| Periodo (01/MM/AAAA, con "En curso" si es el mes actual) | Por fecha | Sí |
| Tipo | Sí | — |
| Cantidad | Sí | Sí |
| Monto operado | — | Sí |
| Comisión (sin IVA) | — | Sí |
| **IVA** (nueva) | — | Sí |
| XLS (descarga la fila, con IVA) | — | — |

**Cómo queda:** mismo diseño. Solo cambió el título "Monto cobrado" a "Monto operado", porque es el volumen.

**Qué falta:** nada más, salvo lo que se defina abajo.

**A confirmar**
1. ~~¿Con o sin IVA?~~ **Resuelto:** comisión e IVA en columnas separadas. En CVU el IVA sale del libro mayor de la operación; en Link de Pago y E-commerce se toma del lote de acreditación (la parte del IVA de la tasa que corresponde a cada venta). Si el lote todavía no se calculó, sale en $ 0 hasta que se liquide.
2. ¿Hace falta un **selector de rango** o alcanzan los últimos 12 meses?
3. ¿Este número tiene que **coincidir con el libro mayor**? Los dashboards usan el ingreso contable; este reporte suma la comisión de cada operación. Si hubo ajustes contables, pueden diferir.

---

## 2. Reporte por Unidad de Negocio

**Cómo funciona**
- Tres unidades (confirmado): **CVU**, **Link de Pago** y **E-commerce**. "Pago por QR" y "CVU chica U" se desestimaron.
  - **Link de Pago:** ventas con tarjeta cuyo canal no es e-commerce.
  - **E-commerce:** ventas con tarjeta de canal e-commerce.
  - **CVU:** todo lo demás (depósitos, transferencias, retiros, cobros y pagos).
- **Genera MoliPay:** comisiones de las operaciones del mes.
- **Corresponde PayWay:** costo de servicio más impuestos de Payway del lote de cada venta del mes, repartido según el monto de la venta. Va por **fecha de la venta** (confirmado). **Solo informativo**, porque ese costo lo paga el comercio (confirmado).
- **Neto:** lo que gana MoliPay, igual a la comisión (confirmado).
- **Impuestos:** impuestos registrados sobre las operaciones del mes.
- **Total:** monto operado del mes.

**Qué hay en pantalla**
- Texto: "Análisis por unidad de negocio — cuánto deja cada unidad".
- **Selector de mes** arriba a la derecha (nuevo). Abre en el mes actual.
- Columnas: Unidad de negocio (filtrable), Genera MoliPay, Corresponde PayWay, Neto, Impuestos, Total y XLS.

**Cómo queda:** mismo diseño, más el selector de mes y con tres filas en lugar de cinco.

**Qué falta:** nada más, salvo lo que se defina abajo.

**A confirmar**
4. ~~¿Fecha de la venta o de acreditación?~~ **Resuelto:** fecha de la venta. Si Payway todavía no liquidó el lote, su costo puede estar vacío y esa venta suma $ 0 en la columna.
5. ¿Se aprueba el **selector de mes**?

Notas técnicas:
- Una venta con tarjeta sin canal cargado se cuenta como Link de Pago.
- Una venta que no está vinculada a un lote no recibe costo de Payway.

---

## 3. Reportes de Movimientos (por CUIT)

**Cómo funciona**
- Uso confirmado: auditoría interna y pedidos de juzgados o de la UIF.
- Busca depósitos, transferencias y retiros donde el CUIT es alguno de estos dos:
  - el **cliente** de MoliPay dueño de la cuenta, o
  - la **contraparte**: en una transferencia, quien recibe; en un depósito, quien manda la plata. El banco informa ese CUIT y se guarda al acreditar el depósito.
- Ordena de la operación más nueva a la más vieja. Máximo 5.000 resultados.

**Qué hay en pantalla**
- Campo **CUIT**: solo números; si no tiene 11 dígitos, avisa.
- Botón **Buscar**.
- Con resultados: botón **Descargar Excel** y la cantidad encontrada.
- Columnas, todas filtrables:
  - ID COELSA
  - Legajo
  - Email
  - CVU
  - Día y Hora
  - Tipo (Depósito / Retiro)
  - Monto
  - CVU, CUIT y nombre de la contraparte
- Sin resultados: "No se encontraron movimientos para el CUIT consultado".

**Cómo queda:** mismo diseño.

**Qué falta:** depende de las respuestas de abajo.

**A confirmar**
6. ¿Se muestran **todas las operaciones** o solo las **completadas**? Hoy aparecen todas, incluso rechazadas y pendientes.
7. Las transferencias hoy se muestran como **"Retiro"**, porque el diseño solo tiene dos tipos. ¿Se agrega "Transferencia"?
8. ¿Hace falta un **filtro de fechas** (desde/hasta)?
9. ~~¿Más columnas en el Excel?~~ **Resuelto:** la tabla en pantalla no cambia, pero el **Excel** ahora trae:
   - ID COELSA y legajo.
   - Nombre o razón social y CUIT del cliente, y email.
   - Día, hora, tipo, operación, canal, estado y monto.
   - CBU/CVU de origen y de destino, según el sentido.
   - CUIT y nombre de la contraparte.

---

## 4. Actividad de Usuarios

**Cómo funciona (hoy)**
- **Legajo de backoffice** (por ejemplo ADM-001):
  - Eventos de seguridad de ese operador.
  - Cambios de roles y permisos que hizo.
  - "Actualizado por" muestra su nombre, email o legajo.
- **Legajo de cliente** (LPF- / LPJ-): su historial de cambios.
- Rango de fechas opcional. "Hasta" incluye ese día completo. Máximo 5.000 registros.

**Qué hay en pantalla**
- Campos **Legajo**, **Desde** y **Hasta**, y botón **Buscar**.
- Con resultados: **Descargar reporte** (Excel) y la cantidad.
- Columnas: Campo actualizado, Valor anterior (tachado), Valor nuevo, Fecha y hora, Actualizado por.

**Cómo queda:** mismo diseño. Solo cambió el texto de ayuda, que explica los dos tipos de legajo.

**Construido ahora (registro por campo)**
- Tabla nueva **`auditoria_cambios`**, de **solo agregar**: la base rechaza modificar, borrar o vaciar.
- Un trigger guarda solo cada campo que cambia, con: tabla, registro, legajo del cliente, campo, valor anterior, valor nuevo, usuario (`admin_user_id`; si está vacío, fue el sistema) y fecha.
- Tablas vigiladas:
  - `clientes`, `comercios`, `adelantos` y `backoffice_users`: modificaciones.
  - `comisiones_cliente` y `tax_exemptions`: altas, modificaciones y bajas.
  - `role_permissions`: altas y bajas.
- No se registran `updated_at`, `created_at` ni el último acceso. Los valores largos se cortan a 2.000 caracteres.
- El reporte suma estos cambios:
  - Con legajo de operador: lo que cambió ese operador.
  - Con legajo de cliente: lo que cambió en sus datos, y quién lo hizo (o "Sistema").
- Se arregló "Deshabilitar comercio": ahora guarda el motivo en `historial_cambios` con las columnas correctas.

**Qué falta:** el registro empieza recién cuando se aplica la migración; no hay historia hacia atrás.

**A confirmar**
10. Además de las tablas mencionadas, ¿qué otros cambios hay que registrar? Por ejemplo límites, datos personales o subcuentas.
11. ¿**Cuánto tiempo** hay que guardar los registros?

---

## 5. Conciliaciones BLP (Payway)

**Cómo funciona**
- Lista los archivos de liquidación de Payway importados en **Link de Pago → Liquidaciones**, con hasta 200 archivos, del más nuevo al más viejo.
- Por cada archivo suma sus renglones: bruto, costo de servicio, impuestos, neto de Payway, comisión MoliPay, comisión de cierre de lote, neto a comercios y renglones en excepción.
- Estado del archivo:

| En la base | Se muestra |
|---|---|
| aplicado | Liquidada |
| procesando | En proceso |
| error | Con error |
| pendiente | Pendiente |

**Qué hay en pantalla**
- Botón **Cargar nuevo archivo**: lleva a Link de Pago → Liquidaciones, que es donde el archivo se importa y se concilia con los lotes. El formulario anterior guardaba el archivo pero no lo procesaba.
- Columnas: Nombre del archivo (filtrable), Fecha (filtrable) y Acción.
- **Descargar:** Excel con todos los renglones del archivo (número, fecha, marca, establecimiento, importes, estado y motivo).
- **Analizar:** si el archivo tiene renglones, abre una ventana con:
  - archivo, fecha, rango que liquida, estado y cantidad de renglones;
  - el desglose: Total bruto − Costo de servicio − Impuestos Payway = Neto Payway − Comisión MoliPay − Cierre de lote = **Neto a comercios**;
  - un aviso si hay renglones en excepción, que se resuelven en Link de Pago → Excepciones;
  - el botón "Descargar detalle".
- Si el archivo no tiene renglones, muestra "no requiere análisis".

**Cómo queda:** mismas columnas. Cambió lo que hacen los botones: "Cargar" lleva a la pantalla real y "Analizar" muestra datos reales en lugar de un mensaje simulado.

**Qué falta:** la conciliación del **archivo de pagos** de Payway contra las ventas. Respondieron "evaluar".

**A confirmar**
12. ¿Se construye la conciliación del archivo de pagos de Payway? ¿Qué formato tiene ese archivo?
13. ¿Se aprueba que "Cargar nuevo archivo" lleve a Liquidaciones?

---

## 6. Reportes de Impuestos

**Cómo funciona**
- Junta en una sola tabla:
  - **Ingresos Brutos (SIRCUPA):** solo la versión vigente de cada presentación.
  - **Débitos y Créditos:** todas sus presentaciones.
- Se confirmó que MoliPay **no retiene Ganancias ni IVA**, así que se sacaron de la lista.
- Cada presentación se genera, se presenta y se paga en su propia pantalla, donde está el archivo oficial y se adjunta el comprobante. Esta tarjeta solo consolida.

**Qué hay en pantalla**
- Botón **Generar reporte**: se elige el impuesto y lleva a su pantalla.
  - Ingresos Brutos → `/admin/comercios/impuestos/ingresos-brutos`
  - Débitos y Créditos → `/admin/comercios/impuestos/debitos-creditos`
- Columnas:

| Columna | Filtro |
|---|---|
| **Impuesto** (nueva) | Ingresos Brutos / Débitos y Créditos |
| Periodo | Sí |
| Tramo | Todos los tramos que existen (antes solo 1 a 3) |
| Fecha de creación | Por fecha |
| Presentado | Sí / No |
| Pagado | Sí / No |

- Acciones por fila:
  - **Ver detalle:** ventana con impuesto, período, tramo, registros, base e importe.
  - **TXT / XML:** un **resumen** de la presentación, no el archivo oficial.
  - **ZIP:** lleva a la pantalla del impuesto, donde se baja el `.zip` oficial.
  - En el detalle, **Marcar presentado / pagado:** llevan a la pantalla del impuesto para adjuntar el comprobante.

**Cómo queda:** mismo diseño, más la columna "Impuesto". Los botones que antes solo cambiaban el estado en pantalla ahora llevan a la acción real.

**Qué falta:** la ventana "Generar reporte" sigue pidiendo fecha y tramo, aunque solo usa el impuesto. Se puede simplificar si se aprueba.

**A confirmar**
14. ¿Se aprueba que Generar, Marcar presentado/pagado y ZIP lleven a la pantalla del impuesto?
15. ¿Se simplifica la ventana "Generar reporte" para que pida solo el impuesto?

---

## 7. Reportes AFIP (F.8125 y F.8126) — falta construir

**Hoy:** la tabla está vacía. Antes mostraba cuatro archivos inventados. Los parámetros que se ven en pantalla ($500.000 por transacción y $100.000 de saldo) todavía no se usan para nada.

**Confirmado:** MoliPay presenta los dos formularios, todos los meses.

**Plan del F.8125 (Agregadores, RG 4614 Título I)**
- Se genera por mes con las ventas de Link de Pago y E-commerce.
- Archivo `.txt` de ancho fijo, en ISO-8859-1, sin separadores ni decimales. Los números van alineados a la derecha con ceros; los textos, a la izquierda con espacios.
- Registros: 01 Cabecera, 02 Vendedor (uno por comercio), 03 Detalle de operaciones.

**Plan del F.8126 V300 (Cuentas virtuales, RG 4614 Título II)**
- Se genera por mes con los titulares que igualan o superan el umbral, mirando ingresos, egresos o saldo al cierre.
- Registros:
  - 01 Cabecera: formulario 8126, versión 00300, impuesto 0103, concepto 812, secuencia 00 (original) o 01+ (rectificativa).
  - 02 Titular.
  - 03 Cuentas asociadas.
  - 04 Otros integrantes.
  - 05 Movimientos.
  - 06 Transferencias mayores al 5 % del umbral.
- Los umbrales pasan a guardarse como parámetros en la base.

**Flujo en pantalla (los dos formularios)**
1. Elegir el mes y apretar **Generar**.
2. **Vista previa con totales** antes de descargar.
3. **Descargar** el `.txt` o `.zip`.
4. **Marcar presentado**: el mes queda congelado.
5. Para cualquier cambio posterior, **rectificativa** (secuencia 01, 02…), que reemplaza la anterior y registra quién la hizo y por qué.

La posición exacta de cada campo se copia del manual oficial vigente de ARCA; no se inventa.

**A confirmar**
16. F.8125: ¿se informa **cada venta** o un **total por comercio**?
17. F.8125: ¿cómo van las **devoluciones y los contracargos**? ¿Restan o van como renglón aparte?
18. F.8125: ¿tiene **montos mínimos** o se informa todo?
19. F.8126: ¿cuál es la **cifra exacta vigente** del umbral?
20. F.8126: ¿dónde están guardados los datos de **cotitulares y apoderados** (registro 04)?
21. F.8126: ¿se incluyen las **cuentas de los comercios**?
22. ¿Alguien confirma el **CUIT informante 30-71861284-1 (Money Life S.R.L.)**?

---

## 8. Reportes BCRA — sin cambios

**Hoy:** ya funcionaba con datos reales. Cubre Apartado A, Apartado B, Padrón PJ e Intraentidades, con versiones, correcciones, "marcar presentado" y paquete ZIP.

**A confirmar**
23. La respuesta recibida menciona un "generador en Python", pero el nuestro está hecho en TypeScript y SQL. ¿El regulador **ya aceptó** los archivos que genera el sistema actual?

---

## 9. Conciliaciones Bancarias — falta ajustar

**Hoy:** se sube el extracto del banco y se analiza. Si la consulta a la base falla, muestra datos de prueba.

**Plan**
- Sacar los datos de prueba.
- Cruzar cada renglón del extracto con el libro mayor (`BANCO_BDC`) por **ID COELSA**.
- Cada renglón queda en uno de tres estados: **Conciliado**, **Pendiente de imputar** o **Rechazado**.

**A confirmar**
24. ¿Qué se hace con un movimiento del banco que no está en el sistema? ¿Se imputa a mano con motivo y comprobante?
25. ¿En qué formato manda el banco el extracto y quién lo sube todos los días?

---

## 10. Total de Fondos (Fórmula 1 y 2) — falta construir

**Confirmado:** el saldo del banco sale del último extracto diario subido en Conciliaciones. La API del banco sirve para verlo al instante.

**Plan**
- **Fórmula 1:** saldos de clientes más impuestos retenidos sin rendir, desde el libro mayor.
- **Fórmula 2:** saldo del último extracto del Banco de Comercio.
- Mostrar la **diferencia**, con alerta si supera la tolerancia.
- Guardar una **foto diaria** en `fondos_registros`.

**A confirmar**
26. ¿Qué entra en **obligaciones con clientes**? ¿Disponibles, retenidos, adelantos?
27. ¿Se incluye lo **pendiente de cobro de Payway**?
28. ¿Qué **tolerancia** se acepta y **a quién se alerta**?

---

## 11. Regla común: permisos y congelamiento

**Plan:** al marcar como presentado cualquier reporte impositivo o regulatorio, el período queda bloqueado. Para cambiarlo hay que hacer una rectificativa, que queda como versión nueva con usuario y motivo. BCRA, Ingresos Brutos y Débitos y Créditos ya funcionan así; falta aplicarlo a AFIP.

**A confirmar**
29. ¿Quién puede **generar** y quién puede **marcar presentado**? ¿Tienen que ser personas distintas?
30. ¿La **rectificativa** necesita aprobación de otra persona?

---

## Resumen para validar

**Hecho (validar en pantalla después de aplicar la migración):** Comisiones, Unidad de Negocio, Movimientos, Actividad (lo que existe hoy), BLP e Impuestos.

**Falta construir:**
- Registro de cambios campo por campo para Actividad.
- F.8125 y F.8126.
- Ajuste de Conciliaciones Bancarias.
- Total de Fondos.
- Conciliación del archivo de pagos de Payway (si se aprueba).

**Cambios de pantalla a aprobar:**
- Selector de mes en Unidad de Negocio.
- Columna "Impuesto" en Impuestos.
- "Monto operado" en Comisiones.
- Botones de BLP e Impuestos que llevan a la pantalla real.
- AFIP vacío.

**Preguntas abiertas:** las 30 numeradas en este documento.

---

## Anexo — ¿Automático o manual? (preguntas para definir)

Varias tarjetas dependen de que alguien genere o suba algo; si no, salen vacías. El sistema ya tiene tareas programadas (pg_cron en la base y workers en el backend), así que cualquiera de estas puede hacerse automática.

| Tarjeta | Hoy | Pregunta |
|---|---|---|
| AFIP (F.8125 / F.8126) | Vacía: no existe el generador. El diseño original no tenía botón "Generar": una fila por mes con la descarga de cada formulario | **A1.** ¿La fila de cada mes cerrado aparece **sola** y el archivo se arma al descargar, con los datos reales de ese mes (respeta el diseño)? ¿O se agrega un botón **"Generar"** con vista previa? |
| AFIP | El diseño descargaba `.xlsx` (B-8-1-25_AAAAMM.xlsx) | **A2.** ARCA pide `.txt` de ancho fijo. ¿Se descarga el `.txt` oficial (o `.zip`), se mantiene un `.xlsx` de control, o los dos? |
| AFIP | El diseño no tiene "Marcar presentado" | **A3.** ¿Dónde se marca la presentación y se congela el mes? ¿Se agrega en la fila? |
| AFIP | Parámetros $500.000 / $100.000 sin uso | **A4.** ¿Esos campos pasan a guardar el umbral real en la base? ¿Cuál es la cifra vigente? |
| Comisiones | Calculado en vivo. El aviso dice "al finalizar el mes se genera el reporte definitivo", pero hoy no se congela nada | **A5.** ¿Hay que guardar un cierre mensual automático (el 1° de cada mes) para que los meses pasados no cambien? |
| BCRA | Se genera a mano desde la tarjeta | **A6.** ¿Se genera solo al cerrar el mes y queda listo para revisar y presentar? |
| Impuestos (IIBB / DyC) | Se genera a mano en la pantalla de cada impuesto | **A7.** ¿Cada tramo se genera solo al cerrarse (decenal en IIBB, por tramo en DyC)? |
| Conciliaciones Bancarias | Depende de subir el extracto a mano | **A8.** ¿Se trae el extracto solo desde la API del Banco de Comercio todos los días? ¿O sigue la carga manual? |
| Conciliaciones BLP | Depende de importar el archivo de Payway en Liquidaciones | **A9.** ¿Payway entrega el archivo por SFTP o API para traerlo solo? ¿O sigue manual? |
| Total de Fondos (por construir) | — | **A10.** ¿La foto diaria se guarda sola a una hora fija (por ejemplo, al cierre del día)? ¿A quién se avisa si no cuadra? |
| Actividad, Movimientos, Unidad de Negocio | Automáticos o en vivo | Nada que definir |

### Respuestas del anexo (07/12/2026)

| # | Decisión |
|---|---|
| A1 | AFIP: el mes cerrado aparece en "Pre-cierre". El operador aprieta **Generar / Vista previa** (cantidad de registros, sumas y saldos) y recién ahí se arma el archivo definitivo |
| A2 | Se descargan **los dos**: `.txt` oficial (ancho fijo, ISO-8859-1) y `.xlsx` de control con encabezados legibles |
| A3 | En cada fila, **Marcar como presentado**: abre una ventana para cargar el número de transacción o acuse de ARCA y, si se quiere, el PDF. El mes queda congelado; los ajustes van por **rectificativa** (secuencia 01, 02…) con motivo |
| A4 | Los umbrales se guardan como parámetros en la base, editables desde la tarjeta. **Sigue faltando la cifra vigente** |
| A5 | Comisiones: cierre automático el 1° de cada mes a las 00:00. Guarda una foto del mes anterior y lo pasa a "Cerrado" |
| A6 | BCRA: el 1° de cada mes se generan solos los borradores (A, B, Padrón) en estado "Borrador listo para revisión". Vencimiento: día 22 |
| A7 | IIBB: al cierre de cada tramo decenal (días 10, 20 y fin de mes, 23:59) se consolida y se congela el tramo. DyC: igual, al cierre de su período |
| A8 | Conciliación bancaria **híbrida**: un proceso nocturno consulta la API del Banco de Comercio, y se mantiene la carga manual de respaldo |
| A9 | BLP: sigue con carga manual. Queda preparado para SFTP o API a futuro |
| A10 | Total de Fondos: foto diaria a las 23:59 en `fondos_registros`. Si la diferencia supera la tolerancia, alerta roja en pantalla y aviso inmediato a Tesorería, Operaciones y Compliance |

**Falta para construir:**
- La cifra vigente del umbral de la RG 4614.
- La tolerancia de Total de Fondos en pesos.
- Los emails o el canal de las alertas.
- El diseño de registro oficial de F.8125 y F.8126 V300, campo por campo, sacado de los manuales de ARCA.
- Confirmar que la API del Banco de Comercio tiene un endpoint de movimientos además de saldos.

---

## Construido con las respuestas del anexo (07/12/2026)

Migraciones nuevas, todavía sin aplicar:
- `20261207110000_afip_regimenes_informativos.sql`
- `20261207120000_reportes_automaticos.sql`

**AFIP (A1–A4) — hecho**
- **Tabla:** misma tabla (B8125 · B8126 · Fecha). Una fila por mes cerrado, hasta 24. Cada celda muestra el estado: **Pre-cierre**, **Generado** o **Presentado** (con "rect. 01…" si es rectificativa). Al lado, el menú de acciones y la descarga TXT.
- **Generar / Vista previa:** muestra los totales reales sin guardar nada. Después, **Generar archivo** guarda la foto. Si todavía no se presentó, se puede regenerar.
- **Descargas:** `.txt` oficial en ISO-8859-1, con nombre `F8125.CUIT.AAAAMM00.0000.txt`, y **Excel de control**.
- **Marcar como presentado:** pide el acuse de ARCA y notas. Congela la presentación y la base impide modificarla. Para corregir: **Generar rectificativa** con motivo; la anterior queda "reemplazada".
- **Parámetros:** se guardan en la base. Se agregó **Denominación del informante**, que va en la cabecera. El CUIT informante se toma de Reportes BCRA → Datos de la entidad.
- **Diseño de registro:** copiado de los manuales oficiales.
  - F.8125: cabecera 261, vendedor 42, detalle 41.
  - F.8126 V300: 259 / 203 / 540 / 102 / 34 / 36.
  - F.8126 V300 rige desde el período 04/2026, así que los meses anteriores muestran "V300 rige desde 04/2026".
- **Qué datos usa cada formulario:**
  - **F.8125:** un vendedor por comercio con ventas con tarjeta del mes. Monto total y comisión. Un detalle "acreditado en CVU" con el CVU del comercio. Rubro "08 Otros".
  - **F.8126:** titulares cuyas cuentas CVU superan el umbral (ingresos o egresos ≥ monto de transacción, o saldo ≥ monto de saldo).
    - Reg. 02: titular. Reg. 03: cada CVU con su saldo a fin de mes, del libro mayor.
    - Reg. 05: movimientos agrupados por ingreso/egreso y por detalle: 02 terceros, 03 propia, 06 devoluciones, 08 pagos con transferencia, 09 otros (comisiones e impuestos).
    - Reg. 06: transferencias por CBU/CVU que superan el 5 % del umbral.
  - Sin datos: el archivo lleva solo la cabecera (SIN MOVIMIENTOS).

**Tareas de cierre (A5, A6, A7, A10) — hecho como botón manual; automático PENDIENTE**
- Sin pg_cron, porque el plan actual de Supabase no lo trae. Se ejecutan con botones:
  - **Comisiones → "Cerrar mes anterior":** guarda la foto del mes (los meses cerrados ya no cambian) y genera los borradores BCRA A, B e Intraentidades que falten.
  - **Impuestos → "Generar tramos cerrados":** genera los tramos vencidos de IIBB y de DyC que no tengan presentación.
  - **Administración → Registros → Total de fondos → "Guardar foto del día":** guarda la Fórmula 1 y 2 en `fondos_fotos` y marca alerta si la diferencia supera la tolerancia.
- Todo queda registrado en `reportes_tareas_log`.
- **PENDIENTE:** programarlas con pg_cron cuando haya plan Pro. Los horarios están anotados en la migración. También el usuario de sistema (`reportes_usuario_sistema`).

**Sigue pendiente**
- **Conciliación bancaria automática (A8):** la API del Banco de Comercio que usa el backend no tiene endpoint de extracto ni de movimientos, solo saldos, transferencias y webhooks. Queda la carga manual.
- **Envío de la alerta de Total de Fondos por email o Telegram (A10):** hoy queda la alerta en la foto y en el log. Faltan los emails y la tolerancia (parámetros `fondos_alerta_emails` y `fondos_tolerancia`, hoy en 0).
- **Comprobante PDF de ARCA al marcar presentado:** hoy se guarda el número de acuse y notas.
- **Confirmar:**
  - El umbral vigente de la RG 4614.
  - Si para PF va CUIT (80) o CUIL (86).
  - Si el rubro F.8125 se mapea desde la categoría del comercio.
  - Si la comisión del F.8125 va con o sin IVA (hoy sin IVA).
  - Si las ventas con tarjeta acreditadas van en el detalle "09 Otros" del F.8126.
