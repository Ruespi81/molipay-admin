# Informe final — Módulo de Reportes (Back Office MoliPay)

**Fecha:** 07/12/2026
**Pantalla:** `/admin/administracion/reportes`
**Pedido:** que los reportes muestren datos reales en lugar de datos escritos a mano en el código, sin cambiar el diseño.

---

## 1. Resumen

Al revisar el módulo encontré tres situaciones distintas. Algunos reportes ya funcionaban con datos reales: BCRA, Ingresos Brutos/SIRCUPA y Débitos y Créditos. Otros tenían los datos escritos a mano dentro del código. Y otros directamente no existían.

En esta entrega pasé a datos reales las seis tarjetas que estaban fijas: **Comisiones, Unidad de Negocio, Movimientos por CUIT, Actividad de Usuarios, Conciliaciones BLP e Impuestos**. La tarjeta **AFIP** mostraba archivos inventados; ahora aparece vacía, porque todavía no existe nada que genere esos formularios.

El diseño se mantuvo: cada tarjeta conserva sus columnas, botones y textos. Solo agregué un aviso de "Cargando…" y un mensaje de error cuando la consulta falla. Los pocos cambios visibles que fueron imprescindibles están en la sección 5, para que se aprueben o se rechacen.

**Estado:**
- El código compila sin errores (`tsc`).
- La migración **no está aplicada** en la base. Hasta que se aplique, estas seis tarjetas van a mostrar un error.
- Todavía no probé las pantallas con datos reales.

---

## 2. Cómo ponerlo en marcha

1. Aplicar las migraciones pendientes desde la carpeta `molipay-admin`:
   ```
   supabase db push
   ```
   Esto aplica la migración nueva y también las anteriores que estaban pendientes: 20261126100000, 20261127100000, 20261128100000, 20261130100000, 20261203100000, 20261203110000 y 20261203120000. Todas impactan en la base compartida por los tres proyectos.
2. El usuario de backoffice que use los reportes necesita el permiso **`reports.read`**, que ya existe en el sistema de roles.
3. Entrar a `/admin/administracion/reportes` y abrir cada tarjeta.

---

## 3. Archivos tocados

### Nuevos
| Archivo | Para qué |
|---|---|
| `supabase/migrations/20261207100000_reportes_datos_reales.sql` | Las 7 funciones de base de datos que alimentan los reportes |
| `src/features/regulatory-reports/reports.supabase.ts` | Llama a esas funciones y adapta los datos a lo que muestra cada tabla |
| `src/features/regulatory-reports/reports.queries.ts` | Claves de caché de cada consulta (TanStack Query) |
| `src/features/regulatory-reports/reports.hooks.ts` | Hooks que usan las pantallas (`useFees`, `useBusinessUnits`, `useMovementsByCuit`, `useActivity`, `useBlpFiles`, `useTaxFilings`) |
| `docs/reportes-plan.md` | Plan por fases y dudas (versión corta) |
| `docs/reportes-informe-final.md` | Este informe |

### Modificados
| Archivo | Cambio |
|---|---|
| `reports.types.ts` | Comisiones con montos numéricos; tipo nuevo `UnidadNegocio`; `Movimiento` con `id`; `BlpFile` con totales reales; tipo `BlpLine` |
| `reports.rules.ts` | Borrados los datos fijos (`MOVEMENTS`, `ACTIVIDAD_BASE`, `taxesData`, `blpData`, las filas de `afipData`) y la función `parseDateDMY`, que ya no se usaba. La lista de impuestos quedó en "Ingresos Brutos" y "Débitos y Créditos" |
| `components/reports-fees.tsx` | Comisiones: usa datos reales |
| `components/reports-parts.tsx` | Unidad de Negocio con datos reales y selector de mes; descarga del detalle BLP |
| `components/reports-movements.tsx` | Movimientos: usa datos reales |
| `components/actividad-users.tsx` | Actividad: usa datos reales |
| `components/reports-taxes.tsx` | Impuestos: usa presentaciones reales; los botones de acción llevan a la pantalla del impuesto |
| `components/reconciliations-blp.tsx` | BLP: archivos reales; la carga lleva a Liquidaciones |
| `components/blp-analysis-modal.tsx` | "Analizar" muestra los totales reales del archivo |

---

## 4. Cómo funciona la base de datos (criterios comunes)

- Todas las funciones son **de solo lectura**: no modifican nada.
- Todas verifican el permiso `reports.read` antes de devolver datos. Sin ese permiso, responden "Sin permiso para ejecutar esta operación".
- Corren con permisos del sistema (`SECURITY DEFINER`, `search_path` vacío). Están cerradas al público y abiertas solo a usuarios logueados.
- **Qué operación cuenta** (en Comisiones y Unidad de Negocio): solo las que están en estado APROBADO, ACREDITADO, COMPLETADO o CONTRACARGO_GANADO. Es el mismo criterio de los dashboards financieros, para que los números coincidan.
- **Qué fecha se usa:** la fecha de la operación, con la misma función que usan los dashboards (`_tx_operation_date`).
- Agregué dos funciones auxiliares internas, sin acceso desde la pantalla:
  - `_rep_estados_ok()`: devuelve los estados que cuentan como operación hecha.
  - `_rep_tipo(tipo, canal)`: traduce el tipo técnico al nombre que ve el operador, así:

| Tipo en la base | Se muestra como |
|---|---|
| `deposito` | Depósitos |
| `transferencia` | Transferencias |
| `retiro` | Retiros |
| `cobro_pct` | Cobros |
| `pago_pct` | Pagos |
| `tarjeta` con canal `ecommerce` | E-commerce |
| `tarjeta` con cualquier otro canal (o sin canal) | Link de Pago |

---

## 5. Cambios visibles en el diseño (para aprobar o rechazar)

1. **Unidad de Negocio:** agregué un selector de mes arriba a la derecha. Sin él, solo se podría ver el mes actual.
2. **Comisiones:** la columna "Monto cobrado" ahora se llama "Monto operado", porque muestra el volumen operado y no lo que se cobró.
3. **BLP, "Cargar nuevo archivo":** antes abría un formulario que guardaba el archivo pero nunca lo procesaba. Ahora lleva a **Link de Pago → Liquidaciones**, donde el archivo de Payway se importa y se concilia renglón por renglón con los lotes.
4. **BLP, "Analizar":** antes mostraba "Análisis ejecutado correctamente" sin hacer nada. Ahora muestra los totales reales del archivo y tiene un botón "Descargar detalle".
5. **Impuestos, "Generar reporte", "Marcar como presentado", "Marcar como pagado" y "ZIP":** antes solo cambiaban el estado en la pantalla, sin guardar nada. Ahora llevan a la pantalla del impuesto (Ingresos Brutos o Débitos y Créditos). Ahí se genera el archivo oficial, se ve la vista previa y se adjunta el comprobante.
6. **AFIP:** la tabla aparece vacía. Antes mostraba cuatro archivos inventados que descargaban un Excel sin contenido real.

Además, todas las tarjetas nuevas muestran "Cargando…" mientras buscan y un mensaje en rojo si la consulta falla.

---

## 6. Detalle de cada reporte

### 6.1 Reportes de Comisiones

**Qué muestra:** por cada mes y tipo de operación, la cantidad de operaciones, el monto operado y la comisión cobrada.

**De dónde salen los datos:** función `reporte_comisiones(p_meses)`, que lee la tabla `transactions`.
- *Cantidad:* número de operaciones.
- *Monto operado:* suma del monto de cada operación (`monto_operacion`, en valor absoluto).
- *Comisión:* suma de la comisión registrada en cada operación (`transactions.comision`).
- *En curso:* indica si el mes es el actual (fecha de Argentina).

**Período:** los últimos 12 meses, contando el actual. La función acepta entre 1 y 36 meses, pero la pantalla siempre pide 12 y no hay selector.

**Columnas:**
| Columna | Contenido | Filtro | Orden |
|---|---|---|---|
| Periodo | 01/MM/AAAA, con etiqueta "En curso" si es el mes actual | Por fecha | Sí |
| Tipo | Depósitos, Transferencias, Retiros, Link de Pago, E-commerce, Cobros, Pagos | Sí | — |
| Cantidad | Número de operaciones | Sí | Sí |
| Monto operado | En pesos | — | Sí |
| Comision | En pesos | — | Sí |
| XLS | Descarga el Excel de esa fila | — | — |

Arriba de la tabla sigue el aviso original: los períodos "En curso" son el mes actual y se van acumulando hasta el cierre.

---

### 6.2 Reporte por Unidad de Negocio

**Qué muestra:** cuánto deja cada línea de negocio en el mes elegido.

**De dónde salen los datos:** función `reporte_unidad_negocio(p_period)`, con el período en formato AAAA-MM. Por defecto, la pantalla abre el mes actual.

**Cómo se asigna cada operación a una unidad:**
- **Link de Pago:** tipo `tarjeta` con canal distinto de `ecommerce` o sin canal.
- **E-commerce:** tipo `tarjeta` con canal `ecommerce`.
- **CVU:** todo lo demás (depósitos, transferencias, retiros, cobros y pagos).
- **CVU / CVU chica U** y **Pago por QR:** aparecen en la lista porque estaban en el diseño, pero hoy salen siempre en cero, porque en los datos no hay nada que los identifique (ver preguntas).

**Columnas:**
| Columna | Cómo se calcula |
|---|---|
| Unidad de negocio | Nombre de la unidad (filtrable) |
| Genera MoliPay | Suma de las comisiones de las operaciones del mes |
| Corresponde PayWay | Costo de servicio + impuestos de Payway de los lotes **acreditados** en el mes, repartidos entre las ventas del lote según el monto de cada una. Solo aplica a Link de Pago y E-commerce |
| Neto | Genera MoliPay − Corresponde PayWay |
| Impuestos | Suma de los impuestos registrados sobre las operaciones del mes (`transaction_taxes`) |
| Total | Monto operado del mes |
| XLS | Excel de la fila, con período, operaciones y todos los importes |

**Filtros:** el selector de mes y el filtro por unidad en la tabla.

---

### 6.3 Reportes de Movimientos (por CUIT)

**Qué muestra:** los depósitos, transferencias y retiros vinculados a un CUIT.

**Cómo se usa:** se escribe un CUIT. El campo acepta solo números, hasta 11, y si no son 11 avisa "El CUIT debe tener 11 dígitos numéricos". Después se aprieta **Buscar**.

**De dónde salen los datos:** función `reporte_movimientos_cuit(p_cuit)`. Trae las operaciones de tipo depósito, transferencia o retiro donde se cumple alguna de estas dos condiciones:
- es el CUIT de la **contraparte** (`destinatario_cuit`): en una transferencia es quien recibe y en
  un depósito es quien manda la plata (el banco lo informa y se guarda al acreditar), o
- el CUIT es el del **cliente** de MoliPay dueño de la cuenta.

Se ordenan de la más nueva a la más vieja, con un máximo de 5.000.

**Columnas:**
| Columna | Contenido | Filtro |
|---|---|---|
| ID COELSA | Identificador de la operación (`id_txn`) | Sí |
| Legajo | Legajo del cliente | Sí |
| Email | Email del cliente, si está cargado | Sí |
| CVU | CVU de la cuenta MoliPay del cliente | Sí |
| Día / Hora | Fecha y hora de la operación (hora local) | Día por fecha |
| Tipo | "Depósito" si es un depósito; "Retiro" en cualquier otro caso | Sí (Depósito / Retiro) |
| Monto | En pesos | — |
| CVU remitente | CBU/CVU de la otra parte | Sí |
| CUIT remitente | CUIT de la otra parte (en depósitos, el ordenante que informa el banco) | Sí |
| Nombre remitente | Nombre de la otra parte (en depósitos, el titular de origen) | Sí |

Con resultados aparece el botón **Descargar Excel** y la cantidad encontrada. Sin resultados aparece "No se encontraron movimientos para el CUIT consultado".

---

### 6.4 Actividad de Usuarios

**Qué muestra:** lo que pasó con un legajo en un rango de fechas.

**Cómo se usa:** se completa el **Legajo**, opcionalmente **Desde** y **Hasta**, y se aprieta **Buscar**. Si se cambia cualquier dato, hay que volver a apretar Buscar.

**De dónde salen los datos:** función `reporte_actividad(p_legajo, p_desde, p_hasta)`. Funciona distinto según el legajo:

- **Legajo de backoffice** (por ejemplo ADM-001; se busca en `backoffice_users.staff_code`, sin importar mayúsculas):
  - *Eventos de seguridad de ese operador* (`security_events`). "Campo" es el nombre del evento. "Valor anterior" y "valor nuevo" salen de los datos del evento cuando los tiene; si no, "valor nuevo" muestra sobre qué se hizo la acción.
  - *Cambios de roles y permisos de ese operador* (`rbac_audit_log`). "Campo" es el evento o "tabla · operación"; "valor anterior" y "valor nuevo" son los datos antes y después.
  - *Actualizado por:* el nombre, el email o el legajo del operador.
- **Cualquier otro legajo**, por ejemplo de cliente (LPF- / LPJ-): muestra el historial de cambios de ese cliente (`historial_cambios`).

Las fechas son inclusivas: "Hasta" incluye ese día completo. El máximo es 5.000 registros.

**Columnas:** Campo actualizado, Valor anterior (tachado), Valor nuevo, Fecha y hora, Actualizado por. Las columnas tienen los mismos filtros y ordenamientos que antes.

Con resultados aparece **Descargar reporte** (Excel) y la cantidad. Sin resultados aparece "No se encontraron registros para la búsqueda realizada".

---

### 6.5 Conciliaciones BLP (Payway)

**Qué muestra:** los archivos de liquidación de Payway que se importaron en **Link de Pago → Liquidaciones**.

**De dónde salen los datos:** función `reporte_blp()`, que lee los archivos importados (`liquidaciones_importaciones`) y suma sus renglones (`liquidaciones_renglones`). Muestra hasta 200 archivos, del más nuevo al más viejo.

**Estado de cada archivo:**
| En la base | Se muestra |
|---|---|
| aplicado | Liquidada |
| procesando | En proceso |
| error | Con error |
| pendiente | Pendiente |

**Tabla:** se mantienen las columnas originales.
- *Nombre del archivo:* filtrable.
- *Fecha:* fecha de carga, filtrable por fecha.
- *Acción:*
  - **Descargar:** baja un Excel (`<archivo>_detalle.xlsx`, hoja "Liquidación") con un renglón por fila: número de renglón, fecha, marca, establecimiento, total bruto, costo de servicio, impuestos, total neto, comisión MoliPay, comisión de cierre de lote, neto final, estado y motivo. Si el archivo no tiene renglones, avisa "El archivo no tiene renglones".
  - **Analizar:** si el archivo tiene renglones, abre la ventana de análisis; si no, muestra "no requiere análisis".

**Ventana "Analizar":** muestra el archivo, la fecha, el rango que liquida (si está), el estado y la cantidad de renglones. Debajo, los totales:

| Concepto | Signo |
|---|---|
| Total bruto | + |
| Costo de servicio Payway | − |
| Impuestos Payway | − |
| Neto Payway | = |
| Comisión MoliPay | − |
| Comisión cierre de lote | − |
| Neto a comercios | = |

Si hay renglones en excepción, aparece un aviso que indica resolverlos en Link de Pago → Excepciones. Los botones son "Cerrar" y "Descargar detalle".

**Botón "Cargar nuevo archivo":** lleva a Link de Pago → Liquidaciones.

---

### 6.6 Reportes de Impuestos

**Qué muestra:** las presentaciones de impuestos ya generadas.

**De dónde salen los datos:** función `reporte_presentaciones_impuestos()`, que junta dos fuentes:
- **Ingresos Brutos (SIRCUPA):** solo la versión vigente de cada presentación (`tax_filings`).
- **Débitos y Créditos:** todas sus presentaciones (`dyc_filings`).

Se ordenan del período más nuevo al más viejo.

**Columnas de la tabla** (las mismas que había):
| Columna | Contenido | Filtro |
|---|---|---|
| Periodo | AAAA-MM | Sí |
| Tramo | "Tramo N" | Tramo 1, 2 o 3 |
| Fecha de creación | Cuándo se generó | Por fecha |
| Presentado | Sí / No | Sí |
| Pagado | Sí / No | Sí |

**Acciones por fila:**
- **Ver detalle:** ventana con impuesto, período, tramo, registros, base ("total monto") e importe ("total retenciones").
- **TXT / XML:** descargan un **resumen** de la presentación. No son el archivo oficial.
- **ZIP:** lleva a la pantalla del impuesto, donde se descarga el `.zip` oficial.
- En la ventana de detalle, **Marcar como presentado** y **Marcar como pagado** también llevan a la pantalla del impuesto, porque ahí se adjunta el comprobante.

**Botón "Generar reporte":** la ventana pide elegir el impuesto (Ingresos Brutos o Débitos y Créditos) y lleva a la pantalla correspondiente:
- Ingresos Brutos → `/admin/comercios/impuestos/ingresos-brutos`
- Débitos y Créditos → `/admin/comercios/impuestos/debitos-creditos`

---

### 6.7 Reportes AFIP (F.8125 / F.8126)

La tabla queda vacía hasta que exista el generador de los formularios. Los dos parámetros que se ven en pantalla ($500.000 por transacción y $100.000 de saldo) siguen ahí, pero hoy no se usan para nada.

### 6.8 Reportes que no toqué

| Reporte | Estado |
|---|---|
| BCRA (Apartado A, B, Padrón PJ, Intraentidades) | Ya era real. Tiene versiones, correcciones, "marcar presentado" y paquete ZIP |
| Ingresos Brutos / SIRCUPA | Ya era real. Tramos decenales configurables, padrón con CRC, `.zip` en ISO-8859-1 |
| Débitos y Créditos | Ya era real. `.txt` mensual más archivo de ajustes en `.zip` |
| Conciliaciones Bancarias | Real, pero si la consulta falla muestra datos de prueba |

---

## 7. Huecos y observaciones que encontré

Las cosas que vi en el código o en los datos y que conviene saber:

1. **Impuestos: no se ve qué impuesto es cada fila.** El diseño original no tiene esa columna, así que una presentación de Ingresos Brutos y una de Débitos y Créditos del mismo período y tramo se ven iguales en la tabla. Solo se distinguen en "Ver detalle".
2. **Impuestos: el filtro de tramo solo ofrece del 1 al 3.** Débitos y Créditos puede tener más tramos según su configuración.
3. **Impuestos: la ventana "Generar reporte" sigue pidiendo fecha y tramo.** Ahora solo importa el impuesto, porque lleva a la pantalla de ese impuesto.
4. **El historial de cambios casi no se llena.** La pantalla de comercios, al deshabilitar uno, intenta guardar en columnas que no existen en `historial_cambios` (`tabla`, `registro_id`, `cambio`, `motivo`, `usuario_id`). El error se ignora y no se avisa a nadie. Por eso la Actividad de un cliente puede salir vacía.
5. **Unidad de Negocio mezcla dos fechas.** Las comisiones y el volumen van por fecha de operación, pero el costo de Payway va por fecha de acreditación del lote. Una venta de fin de mes acreditada al mes siguiente suma su comisión en un mes y su costo de Payway en el otro.
6. **Unidad de Negocio: ventas sin canal.** Si una venta con tarjeta no tiene el canal cargado, se cuenta como Link de Pago.
7. **Comisiones vs. dashboards.** Este reporte suma la comisión registrada en cada operación. Los dashboards financieros suman los ingresos por comisiones del libro mayor. Si alguna comisión se ajustó en el libro mayor, los totales pueden no coincidir.
8. **Movimientos: incluye todos los estados.** No filtra por estado, así que también aparecen operaciones rechazadas o pendientes.
9. **Movimientos: las transferencias salen como "Retiro".** El diseño solo tiene dos tipos (Depósito / Retiro), así que todo lo que no es depósito se muestra como Retiro.
10. ~~Movimientos: sin datos de quien deposita.~~ **Corregido: era un error mío.** El webhook del banco
    (`molipay-back/src/lib/pay-in.ts`) manda CBU, CUIT y titular de origen, y la base
    (`registrar_deposito_entrante`) los guarda en `cvu`, `destinatario_cuit` y `destinatario_nombre`.
    El reporte ya encuentra los depósitos que mandó una persona externa.
11. **Movimientos: el email puede salir vacío** si el cliente no lo tiene cargado.
12. **Unidad de Negocio: el costo de Payway depende de que cada venta esté vinculada a su lote.** Las ventas que no estén vinculadas no reciben costo de Payway.
13. **Conciliaciones Bancarias** todavía muestra datos de prueba si la consulta falla.
14. **No lo probé con datos reales** porque la migración no está aplicada. Las consultas siguen las tablas y columnas de las migraciones, pero hay que verlas funcionando.

---

## 8. Lo que falta hacer (plan)

### Fase A — Rápido (los datos ya existen)
- **Conciliaciones Bancarias:** sacar los datos de prueba; separar conciliadas, pendientes de imputar y rechazadas, cruzando por ID COELSA contra el libro mayor (`BANCO_BDC`).
- **Total de Fondos:** pantalla nueva con la comparación en vivo.
  - Fórmula 1: obligaciones con clientes + impuestos retenidos.
  - Fórmula 2: saldo real en el Banco de Comercio.
  - La diferencia entre ambas.
  - Ya existe la función `fondos_total()` y la tabla `fondos_registros`.
- **Registro de auditoría único:** tabla de solo agregar para operaciones manuales (reversiones, ajustes, acreditaciones), con fecha, hora, usuario de backoffice, motivo y comprobante adjunto. Arreglar de paso el guardado roto del punto 7.4.
- **Libro mayor de subcuenta en el portal:** Excel por rango de fechas desde el libro mayor.

### Fase B — Regulatorio ARCA (necesita los diseños oficiales)

**F.8125 — Agregadores de medios de pago (RG 4614, Título I)**
- **Archivo:** `.txt` de ancho fijo, codificación ISO-8859-1, sin separadores ni decimales. Los números van alineados a la derecha con ceros a la izquierda y los textos a la izquierda con espacios.
- **Registros**, según el manual oficial:
  1. Cabecera.
  2. Vendedores / prestadores, uno por comercio.
  3. Detalle de operaciones.
- **Datos:** pagos de Link de Pago y E-commerce, comercios y clientes.

**F.8126 V300 — Cuentas virtuales / CVU (RG 4614, Título II)**
- **Archivo:** mismo formato.
- **Registros**, según el manual oficial:
  1. Cabecera.
  2. Cuenta.
  3. Integrantes de la cuenta.
  4. Movimientos mensuales.
  5. Detalle de transferencias.
- **Datos:** subcuentas, clientes, saldos a fin de mes del libro mayor y operaciones.
- Los montos mínimos ($500.000 / $100.000) tienen que pasar a parámetros guardados en la base.

**Lo que no se puede inventar:** la posición y el largo exactos de cada campo hay que copiarlos de los manuales vigentes de ARCA (ver Fuentes).

**Flujo para los dos formularios:** generar → vista previa con totales → descargar → marcar presentado. Una vez presentado, el período queda bloqueado, igual que hoy en BCRA, Ingresos Brutos y Débitos y Créditos: versión, huella del contenido y no se puede regenerar sin rectificativa.

### Fase C — Portal de empresas
- **Certificado de retención en PDF**, por comercio, período y tramo de Ingresos Brutos. Datos: número, CUIT del agente, CUIT del retenido, base, alícuota, importe y jurisdicción.

---

## 9. Preguntas para quien sepa

Son las cosas que no pude resolver solo y que cambian cómo se calculan o se presentan los reportes.

### Negocio y contabilidad

1. **¿MoliPay retiene Ganancias o IVA?**
   La lista anterior de Impuestos los incluía, pero no hay nada en el sistema que los calcule. Por ahora quedan solo Ingresos Brutos y Débitos y Créditos. Si se retienen, hay que construirlos.

2. **¿Qué es "CVU chica U" y cómo se reconoce un "Pago por QR"?**
   Las dos unidades están en el diseño de Unidad de Negocio, pero en los datos no hay ningún campo que las distinga, por eso hoy salen en cero. ¿Son productos que existen o que van a existir? ¿Cómo se marcan?

3. **El costo de Payway, ¿lo paga MoliPay o el comercio?**
   Hoy el neto es "lo que genera MoliPay menos lo que corresponde a Payway", como estaba en el diseño original. Si ese costo se le descuenta al comercio, MoliPay no lo pierde y el neto debería calcularse distinto.

4. **¿Qué comisión tiene que mostrar el reporte de Comisiones para Link de Pago y E-commerce?**
   Hoy muestra la comisión registrada en cada venta. Existe también la comisión de cierre de lote (0,45 %). ¿Se suman, se muestran por separado o va solo una?

5. **¿Comisiones tiene que coincidir con el libro mayor?**
   Ver la observación 7.7. ¿Cuál es el número oficial: la comisión de cada operación o el ingreso registrado en el libro mayor?

6. **En Unidad de Negocio, ¿el costo de Payway va por fecha de la venta o por fecha de acreditación?**
   Ver la observación 7.5.

7. **¿El banco (BDC) informa el CUIT y el nombre de quien hace un depósito?**
   Hoy solo se guarda su CBU. Si el banco lo informa, hay que guardarlo, porque lo necesitan Movimientos por CUIT y el F.8126.

8. **En Movimientos, ¿se muestran todas las operaciones o solo las completadas?**
   Hoy aparecen todas, incluidas las rechazadas y las pendientes.

9. **En Movimientos, ¿las transferencias deben verse como "Transferencia"?**
   Hoy se muestran como "Retiro" porque el diseño solo tiene dos tipos.

10. **Para Total de Fondos, ¿de dónde sale el saldo real del Banco de Comercio?**
    Las opciones son: la API del banco, una carga manual diaria de Tesorería con comprobante, o el último extracto subido en Conciliaciones.

### Regulatorio

11. **¿MoliPay está inscripto para presentar el F.8125, el F.8126 o los dos? ¿Desde qué período?**

12. **¿Qué versión del F.8126 corresponde: la V300 u otra?** ¿ARCA asignó algún número de formulario o versión que tenga que ir en el archivo?

13. **¿Siguen vigentes los montos mínimos del F.8126?** Son $500.000 por transacción y $100.000 de saldo. ¿Se informan todas las cuentas o solo las que los superan?

14. **¿Hay que presentar SIRCREB además de SIRCUPA?** Hoy se genera SIRCUPA (cuentas de pago). SIRCREB es para cuentas bancarias; ¿le corresponde a MoliPay?

15. **¿Las planillas del BCRA ya están validadas?** Son las de Apartado A, Apartado B y Padrón. ¿Ya se presentaron y fueron aceptadas, o hay que compararlas con una plantilla nueva del regulador?

### Técnico / producto

16. **¿Qué alcance tiene Actividad de Usuarios?** ¿Alcanza con los eventos de seguridad y los cambios de permisos de cada operador, o hay que registrar cada cambio de campo (valor anterior y nuevo) en todas las pantallas del backoffice?

17. **Para los certificados de retención en PDF, ¿plantilla propia o formato exigido?** ¿Se puede usar una plantilla propia o alguna jurisdicción exige un formato?

18. **¿Se aprueban los cambios visibles de la sección 5?** Selector de mes, botones que llevan a la pantalla real y AFIP vacío.

19. **En Impuestos, ¿se puede agregar una columna "Impuesto"?** Si no, una presentación de Ingresos Brutos y una de Débitos y Créditos se ven iguales en la tabla.

---

## 9 bis. Respuestas recibidas (07/12/2026) y qué queda abierto

| # | Pregunta | Respuesta recibida | Qué se hace |
|---|---|---|---|
| 1 | ¿Ganancias o IVA? | No se retienen. Solo IIBB (SIRCUPA) y Débitos y Créditos (0,6 % + 0,6 %). El IVA 21 % es solo sobre la comisión propia | Ya está así: la lista quedó en IIBB y DyC |
| 2 | "CVU chica U" y "Pago por QR" | QR: **se desestimó** (no se toma en cuenta). "CVU chica U": respondieron que es la CVU común | **Abierto:** el diseño tiene "CVU" y "CVU / CVU chica U" como filas distintas. ¿Qué diferencia hay entre las dos? Hoy la segunda sale en cero |
| 3 | ¿Quién paga el costo de Payway? | El comercio (MoliPay es agregador / PayFac). Neto a acreditar = Bruto − Costo Payway − Comisión MoliPay − Cierre de lote 0,45 % | **Abierto, hay contradicción:** dijeron también que "Neto = Genera MoliPay − Corresponde PayWay" está bien. Si lo paga el comercio, no es costo de MoliPay y no habría que restarlo. Se deja como está hasta confirmar |
| 4 | Comisión de Link de Pago | La tasa de MoliPay sobre la venta (no el cierre de lote) | Ya está así |
| 5 | ¿BDC informa el CUIT del ordenante? | Sí | **Ya se guarda** (ver hueco 10, corregido). No hace falta cambio |
| 6 | Saldo real del Banco de Comercio | Del último extracto diario subido en Conciliaciones; para ver al instante, `GET /accounts` de la API BDC | Pendiente: pantalla Total de Fondos (Fase A) |
| 7 | ¿F.8125, F.8126 o ambos? | Ambos, mensual. CUIT informante 30-71861284-1 (Money Life S.R.L.) | Pendiente Fase B. **Confirmar el CUIT** antes de usarlo en archivos fiscales |
| 8 | Versión del F.8126 | V300. Cabecera: formulario 8126, versión 00300, impuesto 0103, concepto 812, secuencia 00 (original) o 01+ (rectificativa), número verificador de 6 dígitos | Verificar contra el manual oficial V300 antes de programar |
| 9 | Montos mínimos | Se filtran: titulares que igualen o superen el umbral del Art. 3° de la RG 4614 (ingresos, egresos o saldo). Registro 06: solo transferencias que superen el 5 % de ese umbral | **Abierto:** falta la cifra exacta vigente del umbral |
| 10 | SIRCREB o SIRCUPA | Solo SIRCUPA | Ya está así |
| 11 | Planillas BCRA | Alineadas con la Com. "A" 8207 | **Abierto:** la respuesta habla de un generador en Python; el nuestro está en TypeScript/SQL. No se confirmó que el regulador haya aceptado nuestros archivos |
| 12 | Actividad de Usuarios | Registrar cambios campo por campo (valor anterior / nuevo) en operaciones sensibles: estados, adelantos, comisiones, exenciones; en operadores, logins, roles, permisos | Pendiente: hoy `historial_cambios` casi no se llena, el guardado de comercios está roto y la tabla permite modificar/borrar. Hay que construirlo (Fase A, auditoría) |
| 13 | Certificados PDF | Plantilla propia, con: agente (Money Life S.R.L., CUIT), sujeto retenido (razón social y CUIT), período/tramo y fecha, impuesto, base, alícuota y monto | Pendiente Fase C |

**Preguntas del informe que no se respondieron:**
1. En Unidad de Negocio, ¿el costo de Payway va por fecha de la venta o por fecha de acreditación del lote?
2. ¿Comisiones tiene que coincidir con el ingreso registrado en el libro mayor?
3. En Movimientos, ¿se muestran todas las operaciones o solo las completadas?
4. En Movimientos, ¿las transferencias se muestran como "Transferencia" o como "Retiro"?
5. En Impuestos, ¿se puede agregar la columna "Impuesto"?
6. ¿Se aprueban los cambios visibles de la sección 5?

---

## 9 ter. Segunda ronda de respuestas (07/12/2026)

**Definido y ya aplicado:**
- **Unidad de Negocio:** quedan solo tres unidades: CVU, Link de Pago y E-commerce. Se sacaron "CVU chica U" y "Pago por QR". "Corresponde PayWay" es solo informativo, porque ese costo lo paga el comercio. "Neto" es lo que gana MoliPay (la comisión). El cambio está en la migración `20261207100000`, que todavía no se aplicó.
- **Impuestos:** nueva columna "Impuesto", con filtro Ingresos Brutos / Débitos y Créditos. El filtro de tramo ahora ofrece todos los tramos que existen en los datos, no solo del 1 al 3.
- **Movimientos por CUIT:** se usa para auditoría interna y para requerimientos de juzgados o de la UIF.
- **Rectificativas:** la secuencia sube a 01, 02, etc., y cada una reemplaza por completo la versión anterior.
- **F.8126:** estructura confirmada. 01 Cabecera (formulario 8126, versión 00300), 02 Titular, 03 Cuentas asociadas, 04 Otros integrantes, 05 Movimientos, 06 Transferencias mayores al 5 % del umbral.

**Sigue sin respuesta:**
1. ¿La comisión se muestra con IVA o sin IVA?
2. ¿Comisiones necesita selector de rango?
3. En Movimientos, ¿se muestran todas las operaciones o solo las completadas? ¿Las transferencias se ven como "Transferencia"? ¿Hace falta filtro de fechas? Para un pedido de la UIF o de un juzgado, ¿el Excel necesita más columnas?
4. Actividad: ¿qué otras tablas se registran y cuánto tiempo se guardan los registros?
5. BLP: ¿se concilia también el archivo de pagos de Payway? (respondieron "evaluar")
6. Total de Fondos: qué entra en las obligaciones, si se incluye lo pendiente de cobro de Payway, qué tolerancia se acepta, a quién se alerta, y quién sube el extracto y en qué formato.
7. Conciliación bancaria: ¿qué se hace con un movimiento del banco que no está en el sistema?
8. F.8125: ¿cada venta o un total por comercio? ¿Cómo van las devoluciones y los contracargos? ¿Hay montos mínimos?
9. F.8126: la cifra del umbral, dónde están los datos de cotitulares y apoderados, y si se incluyen las cuentas de los comercios.
10. Certificados: ¿uno por retención o uno por tramo? ¿Llevan numeración correlativa? ¿Débitos y Créditos también lleva certificado? ¿Se envían por email?
11. Portal: el desglose, ¿en Excel o en PDF? ¿Hay un rango máximo de fechas?
12. Permisos: ¿quién genera y quién presenta? ¿Tienen que ser personas distintas? ¿La rectificativa necesita aprobación?
13. El costo de Payway, ¿va por fecha de la venta o por fecha de acreditación? ¿Comisiones tiene que coincidir con el libro mayor?
14. Confirmar el CUIT 30-71861284-1 y que el regulador haya aceptado los archivos del BCRA.

---

## 10. Fuentes consultadas

- [AFIP — Manuales e interfaz (economía digital)](https://www.afip.gob.ar/economia-digital/ayuda/manuales.asp)
- [AFIP — Manual F.8125 (Título I, agregadores)](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8125.pdf)
- [AFIP — Manual F.8126 (Título II, cuentas)](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8126.pdf)
- [AFIP — Manual F.8126 V300](https://www.afip.gob.ar/economia-digital/ayuda/documentos/Manual-usuario-F8126V300.pdf)
- [RG 4614/2019 — Biblioteca AFIP](http://biblioteca.afip.gob.ar/dcp/REAG01004614_2019_10_24)
- [COMARB — Instructivo SIRCREB/SIRCUPA para agentes](https://www.ca.gob.ar/descargas/sircreb/instructivo_sircreb-sircupa_agentes.pdf)
