# Guía para la demo: Módulo de Reportes

**Dónde está:** Back Office → Administración → **Reportes**

Esta pantalla reúne en tarjetas todos los controles que MoliPay necesita para operar: los reportes que se presentan ante el **Banco Central (BCRA)** y ante **ARCA (ex AFIP)**, los impuestos que se retienen a los clientes, las conciliaciones con el banco y con Payway, y los reportes internos de negocio y auditoría.

Cada sección de esta guía corresponde a una tarjeta. Para cada una se explica:
- **Para qué sirve:** la idea para contar en la demo.
- **Qué se ve en la pantalla.**
- **De dónde salen los datos.**
- **Cómo mostrarlo:** los pasos para la demo.

> **Frase de apertura sugerida:** "Todo lo que MoliPay tiene que informar, controlar o auditar está en un solo lugar, calculado con los datos reales del sistema y con trazabilidad de quién hizo cada cosa."

---

## 1. Conciliaciones Bancarias

**Para qué sirve**
Controla que lo que dice el banco coincida con lo que registra MoliPay. El Banco de Comercio informa todos los días los movimientos de la cuenta. Si el banco dice que entró plata y MoliPay no la tiene registrada, o al revés, hay que detectarlo enseguida: puede ser un depósito sin acreditar a un cliente o un error de monto.

**Qué se ve en la pantalla**
- El texto "El banco sube diariamente (día anterior) todas las transacciones" y el botón **Cargar CSV**.
- La lista de extractos cargados (archivo y fecha), cada uno con:
  - **Descargar:** baja el extracto en Excel.
  - **Analizar:** cruza el extracto con el sistema y muestra el resultado.

**De dónde salen los datos**
- **El extracto:** el archivo del banco con los datos de cada movimiento (fecha, ID DEBIN, tipo, CBU, CUIT, importe, estado, CVU, etc.).
- **El cruce:** cada renglón se compara con las operaciones registradas en MoliPay por su **ID COELSA**. Si el ID no coincide, se busca por monto y día. El resultado clasifica cada movimiento en:
  - **Conciliado:** está en el banco y en el sistema por el mismo monto.
  - **Diferencia de monto:** está en los dos, pero con importes distintos.
  - **No encontrado:** el banco lo informa y el sistema no lo tiene. Queda pendiente de imputar.
  - **No completada:** el banco la rechazó; no se concilia.

**Cómo mostrarlo**
1. Botón **Cargar CSV** → elegir `docs/ejemplos/conciliacion_20261203.csv`, con **fecha de carga 03/12/2026**.
2. Apretar **Analizar** sobre el archivo cargado.
3. Mostrar los cuatro resultados posibles. El archivo de prueba trae dos liquidaciones conciliadas, una diferencia de monto, un depósito no encontrado y una transferencia rechazada.

> **Para contar:** "Cada mañana Tesorería sube el extracto y en un clic sabe si hay plata que no se imputó o movimientos con diferencias."

---

## 2. Reportes BCRA

**Para qué sirve**
Es el **régimen informativo obligatorio** que MoliPay presenta todos los meses ante el Banco Central como proveedor de cuentas de pago (Comunicación "A" 8207, vía SISCEN). Demuestra que el dinero de los clientes está resguardado y cómo se movió.

**Qué se ve en la pantalla**
- **Pestaña Presentaciones:** una fila por mes con cuatro archivos:
  - **Apartado A:** custodia de fondos (saldos de clientes contra lo depositado).
  - **Apartado B:** movimientos del mes.
  - **Padrón:** personas jurídicas.
  - **Intraentidades:** transferencias internas.
- En cada archivo: **Generar**, **Vista previa**, **Descargar**, **Corregir**, **Regenerar** (rectificativa si ya se presentó) y **Marcar presentado** con el número SISCEN.
- Botones **Generar faltantes** y **Descargar paquete ZIP** del mes.
- **Pestaña Partidas y parámetros:** los datos de la entidad, como el CUIT, y la configuración de cada partida.

**De dónde salen los datos**
Del **libro mayor** de MoliPay: las operaciones contabilizadas del mes, clasificadas por tipo, sentido (entrada o salida), contraparte y tipo de persona, más los saldos de los clientes al cierre de cada día. Cada generación queda guardada como foto auditable.

**Cómo mostrarlo**
1. Elegir el mes anterior → **Generar faltantes**.
2. Abrir la **Vista previa** del Apartado A y mostrar el control de saldos.
3. **Descargar paquete ZIP** y explicar que es lo que se sube a SISCEN.

> **Para contar:** "El reporte del Banco Central sale de la contabilidad real y cada versión queda guardada: si hay que rectificar, se ve qué se presentó y qué cambió."

---

## 3. Reportes AFIP (ARCA)

**Para qué sirve**
Son los **regímenes informativos de ARCA** (RG 4614) que MoliPay presenta todos los meses:
- **F.8125, agregadores de medios de pago:** cuánto vendió cada comercio con tarjeta a través de MoliPay y cuánto se le cobró de comisión.
- **F.8126 V300, cuentas virtuales:** los titulares de cuentas CVU cuyos movimientos o saldo superan el umbral, con sus saldos y movimientos.

**Qué se ve en la pantalla**
- **Parámetros para reportes:**
  - Monto de transacción por mes y monto de saldo a fin de mes: los umbrales que definen a quién se informa.
  - Denominación del informante.
  - Se guardan en la base.
- **Tabla por mes** con una columna por formulario (B8125 y B8126). Cada celda muestra el estado:
  - **Pre-cierre:** el mes cerró y todavía no se generó.
  - **Generado:** el archivo está armado.
  - **Presentado:** ya se cargó en ARCA (si es rectificativa, se ve "rect. 01").
- **Acciones de cada formulario:**
  - **Generar / Vista previa:** muestra los totales reales del mes antes de armar nada.
  - **Descargar .txt oficial:** el archivo con el formato exacto que pide ARCA.
  - **Descargar Excel de control:** el mismo contenido con encabezados legibles, para revisar.
  - **Marcar como presentado:** se carga el número de acuse de ARCA y el mes queda **congelado**.
  - **Generar rectificativa:** si hay que corregir algo ya presentado, pide el motivo y sube la secuencia (01, 02…).

**De dónde salen los datos**
- **F.8125:** las ventas con tarjeta (Link de Pago y E-commerce) del mes, agrupadas por comercio, con su comisión y el CVU donde se acreditan.
- **F.8126:** las cuentas CVU de cada cliente, con el saldo a fin de mes y los movimientos del mes del libro mayor. Los movimientos se agrupan en transferencias de terceros, transferencias propias, devoluciones, pagos con transferencia y otros (comisiones e impuestos). Las transferencias que superan el 5 % del umbral se detallan por CBU/CVU.
- **El formato del archivo** (largo y posición de cada campo) es el del manual oficial de ARCA. Se verificó con pruebas.

**Cómo mostrarlo**
1. Cargar la denominación y **Guardar**. Para la demo conviene bajar los montos, así entran más titulares.
2. En un mes cerrado: **Generar / Vista previa** → mostrar los totales → **Generar archivo**.
3. **Descargar .txt oficial** y **Excel de control**.
4. **Marcar como presentado** con un acuse de prueba → mostrar que ya no se puede modificar, solo rectificar.

> **Para contar:** "El archivo para ARCA sale con el formato oficial, se revisa antes de generarlo y, una vez presentado, queda congelado. Cualquier corrección es una rectificativa con motivo."

---

## 4. Reportes de Comisiones

**Para qué sirve**
Muestra **cuánto factura MoliPay** por mes y por tipo de operación. Es el reporte de ingresos del negocio.

**Qué se ve en la pantalla**
- El aviso: los períodos "En curso" corresponden al mes actual y se van acumulando.
- El botón **Cerrar mes anterior**.
- Una tabla con **Período**, **Tipo** (Depósitos, Transferencias, Retiros, Link de Pago, E-commerce, Cobros, Pagos), **Cantidad**, **Monto operado**, **Comisión** (sin IVA), **IVA** y un botón **XLS** por fila.

**De dónde salen los datos**
- Las operaciones aprobadas, acreditadas o completadas de los últimos 12 meses.
- **Comisión:** la de MoliPay sobre cada operación, sin IVA. En Link de Pago es la tasa de MoliPay sobre la venta, no la comisión de cierre de lote.
- **IVA:** sale de la contabilidad en las operaciones de CVU y del lote de acreditación en las ventas con tarjeta.
- **Cerrar mes anterior:** guarda la foto del mes. Desde ese momento ese mes no cambia aunque se modifiquen tarifas. Hoy es un botón manual; la ejecución automática del día 1 queda pendiente.

**Cómo mostrarlo**
1. Mostrar el mes "En curso" y los meses anteriores.
2. Apretar **Cerrar mes anterior** y explicar que ese mes queda fijo.
3. Descargar una fila en XLS.

> **Para contar:** "Ingresos por línea, con la comisión y el IVA separados, y cada mes cerrado queda fijo para que los números no cambien."

---

## 5. Reportes de Movimientos

**Para qué sirve**
Es la herramienta para **auditoría interna y para responder pedidos de la UIF o de un juzgado**. Con un CUIT se ven todas las operaciones de esa persona o empresa, sea cliente de MoliPay o la otra parte de una operación.

**Qué se ve en la pantalla**
- El campo **CUIT** (11 dígitos) y el botón **Buscar**.
- El botón **Descargar Excel** y la cantidad de movimientos encontrados.
- La tabla: ID COELSA, Legajo, Email, CVU, Día, Hora, Tipo (Depósito/Retiro), Monto, y CVU, CUIT y nombre de la contraparte.

**De dónde salen los datos**
- Los depósitos, transferencias y retiros donde el CUIT es el del cliente dueño de la cuenta o el de la contraparte. En un depósito, la contraparte es quien manda la plata, que el banco informa.
- Aparecen **todas las operaciones**, incluso las rechazadas o pendientes, porque un pedido legal puede necesitar ver también los intentos.
- **El Excel trae más datos que la pantalla:** razón social y CUIT del cliente, tipo de operación, canal, estado, y CBU/CVU de origen y de destino.

**Cómo mostrarlo**
1. Ingresar el CUIT de un cliente con operaciones → **Buscar**.
2. **Descargar Excel** y mostrar las columnas para un pedido de la UIF.

> **Para contar:** "Si llega un oficio judicial o un pedido de la UIF, en segundos tenemos todas las operaciones de ese CUIT listas para entregar."

---

## 6. Actividad de Usuarios

**Para qué sirve**
Es la **trazabilidad de quién hizo qué**. Sirve para auditoría y para cumplimiento: cualquier cambio sensible queda registrado y no se puede borrar.

**Qué se ve en la pantalla**
- Campos **Legajo**, **Desde** y **Hasta**, y el botón **Buscar**.
- El botón **Descargar reporte** (Excel).
- La tabla: Campo actualizado, Valor anterior, Valor nuevo, Fecha y hora, Actualizado por.

**De dónde salen los datos**
- **Con legajo de operador de backoffice** (por ejemplo `andres`): todo lo que hizo esa persona. Incluye sus eventos de seguridad, los cambios de roles y permisos, y cada dato que modificó en clientes, comercios, comisiones, exenciones o adelantos.
- **Con legajo de cliente** (LPF-… / LPJ-…): todos los cambios en sus datos, con quién los hizo (o "Sistema" si fue automático).
- El registro se guarda solo, campo por campo, en una tabla que **no admite modificaciones ni borrado**.

**Cómo mostrarlo**
1. Cambiar un dato de un cliente (por ejemplo, su estado o una comisión).
2. Buscar ese cliente por legajo → mostrar el valor anterior, el nuevo, quién y cuándo.
3. Buscar el legajo del operador → mostrar todo lo que hizo.

> **Para contar:** "Nada se modifica sin dejar rastro: sabemos qué cambió, el valor anterior, quién lo hizo y cuándo, y ese registro no se puede borrar."

---

## 7. Reportes de Impuestos

**Para qué sirve**
Junta en una sola vista **las retenciones que MoliPay hace a sus clientes y presenta ante el fisco**:
- **Ingresos Brutos (SIRCUPA):** retención sobre las cuentas de pago, por tramos decenales.
- **Impuesto a los Débitos y Créditos (Ley de Cheque):** 0,6 % sobre ingresos y 0,6 % sobre egresos.

MoliPay no retiene Ganancias ni IVA a sus clientes. El IVA solo aplica sobre su propia comisión.

**Qué se ve en la pantalla**
- Los botones **Generar tramos cerrados** y **Generar reporte**.
- La tabla: **Impuesto**, Período, Tramo, Fecha de creación, Presentado (Sí/No) y Pagado (Sí/No).
- En cada fila:
  - **Ver detalle:** registros, base imponible y monto retenido.
  - **TXT / XML:** un resumen de la presentación.
  - **ZIP:** lleva a la pantalla del impuesto para bajar el archivo oficial.

**De dónde salen los datos**
- Las presentaciones generadas en Comercios → Impuestos (Ingresos Brutos y Débitos y Créditos).
- Ahí se genera el archivo oficial, se marca como presentado o pagado y se adjunta el comprobante. Esta tarjeta consolida todo.
- **Generar tramos cerrados:** genera solos los tramos ya vencidos que todavía no tienen presentación. Hoy es un botón manual; la ejecución automática al cierre de cada tramo queda pendiente.

**Cómo mostrarlo**
1. Apretar **Generar tramos cerrados**.
2. Mostrar la tabla con el estado de cada presentación.
3. Abrir **Ver detalle** de una.

> **Para contar:** "Cada tramo se genera al cerrarse y acá vemos de un vistazo qué se presentó y qué falta pagar."

---

## 8. Conciliaciones BLP (Payway)

**Para qué sirve**
Controla **las liquidaciones de Payway**, la procesadora de los cobros con tarjeta. Payway liquida las ventas de los comercios descontando sus costos. Este reporte muestra cuánto liquidó, cuánto se queda cada parte y cuánto corresponde pagarle a cada comercio.

**Qué se ve en la pantalla**
- El botón **Cargar nuevo archivo**: lleva a Link de Pago → Liquidaciones, donde se importa el archivo de Payway.
- La lista de archivos de liquidación importados, con:
  - **Descargar:** Excel con cada renglón del archivo.
  - **Analizar:** abre una ventana con el desglose.

**El desglose de "Analizar"**

| Concepto | |
|---|---|
| Total bruto | lo vendido |
| − Costo de servicio Payway | |
| − Impuestos Payway | |
| = **Neto Payway** | lo que Payway transfiere |
| − Comisión MoliPay | |
| − Comisión cierre de lote | |
| = **Neto a comercios** | lo que se acredita a los comercios |

Si hay renglones en excepción (no coinciden con un lote o con un comercio), lo avisa para resolverlos en Link de Pago → Excepciones.

**De dónde salen los datos**
De los archivos de liquidación de Payway importados. Cada renglón es un cierre por fecha, marca de tarjeta y establecimiento, ya conciliado contra los lotes de venta.

**Cómo mostrarlo**
1. Abrir un archivo → **Analizar** → recorrer el desglose de bruto a neto.
2. **Descargar** el detalle en Excel.

> **Para contar:** "De cada liquidación de Payway sabemos exactamente cuánto se descontó y cuánto le corresponde a cada comercio."

---

## 9. Reporte por Unidad de Negocio

**Para qué sirve**
Muestra **cuánto deja cada línea de negocio** de MoliPay en un mes, para ver qué productos rinden más.

**Qué se ve en la pantalla**
- El selector de **mes** arriba a la derecha.
- Una fila por unidad: **CVU**, **Link de Pago** y **E-commerce**.
- Las columnas:
  - **Genera MoliPay:** comisiones cobradas.
  - **Corresponde PayWay:** costo de Payway; es informativo, porque lo paga el comercio.
  - **Neto:** lo que gana MoliPay.
  - **Impuestos:** los retenidos.
  - **Total:** el volumen operado.
  - **XLS:** descarga de la fila.

**De dónde salen los datos**
- Las operaciones del mes elegido, por fecha de la venta. Las ventas con tarjeta se separan en Link de Pago o E-commerce según su canal; el resto es CVU.
- El costo de Payway sale del lote de cada venta. Mientras Payway no liquida (24 a 48 horas), aparece en $ 0 y se completa solo cuando se importa la liquidación.

**Cómo mostrarlo**
1. Elegir el mes anterior.
2. Comparar lo que genera cada unidad y su volumen.

> **Para contar:** "Vemos el negocio por producto: cuánto volumen mueve y cuánto le deja a MoliPay cada línea."

---

## Total de Fondos (Administración → Registros)

No es una tarjeta de Reportes, pero conviene mostrarlo junto con estos reportes porque es el **control más importante**.

**Para qué sirve**
Compara todos los días **lo que MoliPay le debe a sus clientes**, más los impuestos retenidos que todavía no pagó, contra **la plata que efectivamente hay en el Banco de Comercio**. Si los números no cuadran, hay que investigar enseguida.

**Qué se ve**
- La Fórmula 1 (obligaciones con clientes más impuestos retenidos), la Fórmula 2 (saldo del banco) y la diferencia.
- El botón **Cargar saldo del banco**: el saldo del extracto del día.
- El botón **Guardar foto del día**: guarda el control diario y marca una **alerta** si la diferencia supera la tolerancia. Hoy es un botón manual; la ejecución automática a las 23:59 queda pendiente.

> **Para contar:** "Todos los días verificamos que el 100 % de la plata de los clientes esté en el banco. Si algo no cuadra, salta la alerta."

---

## Orden sugerido para la demo

1. **Total de Fondos:** el control central (la plata de los clientes está en el banco).
2. **Conciliaciones Bancarias:** cargar el CSV de prueba y analizar.
3. **Conciliaciones BLP:** el desglose de una liquidación de Payway.
4. **Comisiones** y **Unidad de Negocio:** cuánto gana MoliPay y en qué línea.
5. **Impuestos:** retenciones presentadas y pagadas.
6. **BCRA** y **AFIP:** los reportes obligatorios, con vista previa, archivo oficial y congelamiento.
7. **Movimientos** y **Actividad de Usuarios:** auditoría y pedidos legales.

## Antes de la demo

- Aplicar las migraciones pendientes (ver `docs/plan-final.md`).
- En Reportes BCRA → Partidas y parámetros: cargar el CUIT de la entidad.
- En Reportes AFIP: cargar la denominación del informante y, para la demo, bajar los montos de los umbrales.
- Tener a mano el archivo `docs/ejemplos/conciliacion_20261203.csv`.

## Lo que hoy es manual y queda pendiente de automatizar

El plan actual de Supabase no incluye tareas programadas (pg_cron). Por eso estas tareas se ejecutan hoy con un botón y, cuando haya plan Pro, se programan con los horarios ya definidos:

| Tarea | Botón | Horario automático previsto |
|---|---|---|
| Cierre mensual de comisiones y borradores BCRA | Comisiones → Cerrar mes anterior | Día 1 de cada mes, 00:05 |
| Tramos de Ingresos Brutos y Débitos y Créditos | Impuestos → Generar tramos cerrados | Todos los días, 00:10 |
| Foto diaria de Total de Fondos | Registros → Guardar foto del día | Todos los días, 23:59 |
