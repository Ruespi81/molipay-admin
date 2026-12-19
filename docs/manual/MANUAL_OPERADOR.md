<div align="center">

# 📗 Manual del operador — Backoffice MoliPay

**Guía para el equipo que administra clientes, acreditaciones, impuestos y reportes**

</div>

> 📸 **Sobre las capturas:** cada paso con `📸 Captura` indica la imagen que lo acompaña. Guárdalas en `docs/manual/img/` con el nombre sugerido; al final hay una [lista de control](#-lista-de-control-de-capturas).

---

## 📚 Índice

1. [🧭 Antes de empezar](#1--antes-de-empezar)
2. [🔐 Acceso al panel](#2--acceso-al-panel)
3. [📊 Dashboards](#3--dashboards)
4. [👥 Clientes (Usuarios)](#4--clientes-usuarios)
5. [💱 Movimientos](#5--movimientos)
6. [🏪 Comercios](#6--comercios)
7. [🔗 Link de pago: acreditaciones](#7--link-de-pago-acreditaciones)
8. [🛡️ Contracargos y devoluciones](#8-️-contracargos-y-devoluciones)
9. [⚡ Adelantos](#9--adelantos)
10. [🔌 APIs externas](#10--apis-externas)
11. [🧾 Impuestos](#11--impuestos)
12. [📑 Reportes](#12--reportes)
13. [🚨 Alertas y bloqueos](#13--alertas-y-bloqueos)
14. [🧑‍💼 Administración](#14--administración)
15. [⚙️ Sistema](#15-️-sistema)
16. [❓ Preguntas frecuentes](#16--preguntas-frecuentes)
17. [📸 Lista de control de capturas](#-lista-de-control-de-capturas)

---

## 1. 🧭 Antes de empezar

### Cómo se organiza el panel
El menú agrupa los módulos por área. **Solo ves lo que tu rol permite**: si un grupo no aparece, tu rol no incluye ese permiso. Un administrador asigna los roles en **Administración → Roles y permisos**.

### Ideas clave
| Concepto | Qué significa |
|---|---|
| 📒 **Libro de movimientos** | Todo cambio de saldo queda como asientos inmutables. Un error se corrige con un reverso, nunca editando. |
| 🧮 **Cálculos en la base** | Acreditaciones, adelantos y contracargos los calcula el sistema; tú **apruebas y confirmas**. |
| 🔑 **Permisos** | Cada pantalla y acción exige un permiso (por ejemplo `customers.read`). |
| 🔁 **Estados** | Lotes, adelantos y contracargos avanzan por estados y las acciones disponibles dependen del estado actual. |

📸 **Captura:** `img/00-menu-principal.png`

---

## 2. 🔐 Acceso al panel

### 2.1 Iniciar sesión
1. Entra al panel (**Panel de Administración**).
2. Escribe **Correo electrónico** y **Contraseña** y pulsa **Iniciar sesión**.
3. Entras a **/admin**. El pie recuerda: *"Solo administradores autorizados."*

📸 **Captura:** `img/01-login.png`

### 2.2 Definir tu clave (invitación o reseteo)
1. Abre el enlace del correo. Si vence o ya se usó, pide una nueva invitación a un administrador.
2. Escribe **Nueva contraseña** y **Repetí la contraseña**.
3. Cumple las reglas: al menos 10 caracteres, una letra, un número y que no contenga tu email. Cada una se marca con un tilde al cumplirse.
4. Pulsa **Guardar y entrar**.

> 🔎 Si ves **"Sin acceso al backoffice"**, tu usuario aún no está habilitado: pide a un administrador que lo active.

---

## 3. 📊 Dashboards

### 3.1 Dashboard general (`/admin`)
- **KPIs:** Clientes activos, Volumen del día, Volumen 14 días, Alertas sin leer, Preactivados y Clientes totales.
- **Bloques:** Volumen transaccional, Estado de la operación (botón **Resolver**; indica si la liquidación de hoy está cargada, si la recaudadora cubre lo listo, los lotes vencidos, las excepciones abiertas y las diferencias de conciliación), Acreditaciones de link de pago (**Ver detalle**), Recaudadora (saldo conciliado y pendiente de acreditar), Últimos registros (**Ver todos**) y Alertas recientes (**Centro de alertas**). Arriba a la derecha, **Dashboard financiero** abre el detalle financiero.

📸 **Captura:** `img/03-dashboard-general.png`

### 3.2 Financiero — "Flujo total"
- **KPIs:** Volumen operado, Comisiones cobradas, Impuestos cobrados, Recaudación total, Ingresos / Egresos y **A revisar** (clientes fuera de ±5 % de su tarifa).
- **Gráficos:** volumen diario, comisiones por cliente, comisiones + impuesto por día e histórico mensual de 12 meses.
- **Payway:** importe bruto, costo de servicio, impuestos, tasa MoliPay, comisión de cierre de lote y acreditado a comercios.
- **Detalle por cliente:** ingresos, egresos, comisión esperada y cobrada, impuesto cobrado y estado (**REVISAR** / **SIN TARIFA**).

📸 **Captura:** `img/04-dashboard-financiero.png`

### 3.3 Por cliente
1. Elige **Mes** y **Período** (o **Mes completo**).
2. Revisa los KPIs (ingresos, egresos, comisión cobrada, desvío vs. tarifa, ticket promedio, comisión efectiva, crecimiento semanal).
3. En **Recaudado por cliente**, pulsa una fila para abrir su detalle diario. El **Perfil transaccional** alerta si superó su perfil mensual.

### 3.4 Impuestos
KPIs **A pagar (esperado)**, **Cobrado real**, **Diferencia** (o "Sin diferencia"), **Cobertura** y **Alícuota**; **Cuadro semanal**, **Por cliente**, **Presentaciones del mes** (pestañas *Débitos y Créditos* e *Ingresos Brutos*) y **Retenido pendiente de pago (hoy)**.

### 3.5 Rentabilidad — "Gastos y rendimiento"
1. Revisa los KPIs de ingresos, gastos, rendimiento y margen, y el **Resumen mensual**.
2. Para cargar un gasto, pulsa **Cargar gasto** y completa **Categoría**, **Descripción**, **Detalle (opcional)**, **Monto ($)** y **Frecuencia**. Verás "Gasto cargado".
3. En **Gastos cargados** puedes **Editar** o **Eliminar**.

---

## 4. 👥 Clientes (Usuarios)

**Usuarios de la plataforma** tiene cuatro pestañas: **Personas físicas**, **Personas jurídicas**, **Usuarios con CVU** y **Carga de comisiones**.

### 4.1 Buscar clientes
1. Escribe en **Nombre, correo, CUIT o legajo** o filtra por **Estado**. **CSV** exporta el listado.
2. La tabla muestra **Legajo**, **CUIT**, **Cliente / Usuario**, **Estado**, **KYC**, **Riesgo PLAFT**, **PEP**, **CVUs**, **Perfil** y **Fecha de registro**.

| Estado | Significado |
|---|---|
| Pendiente de verificación de email | Falta confirmar el correo |
| Registrado | Alta completa; en revisión |
| Preactivado | Documentación aprobada |
| Activado | Opera con normalidad |
| Suspendido | Operación frenada |
| Deshabilitado | Cuenta cerrada (se conserva el historial) |

📸 **Captura:** `img/08-clientes-lista.png`

### 4.2 Ficha del cliente
Para abrir un cliente, pulsa **Acciones** (los tres puntos) en su fila y elige **Ver / editar ficha**. El mismo menú ofrece **Asignar / gestionar CVU**, **Ver historial de movimientos**, **Deshabilitar** y **Eliminar**.

La ficha muestra arriba el legajo, el CUIT, el correo y la fecha de alta; los indicadores **Saldo disponible**, **Retenido**, **CVUs** y **Nivel de riesgo**; y las pestañas **Resumen**, **Datos y documentos**, **Alta y validaciones**, **Cuentas**, **Impuestos**, **Riesgo** y **Productos**. Con **Historial** ves los cambios de la cuenta y con **Más acciones** las operaciones disponibles según su estado.

📸 **Captura:** `img/09-cliente-ficha.png`

### 4.3 Revisar y aprobar un alta
1. En una persona jurídica **Registrada**, pulsa **Revisar onboarding**. Verás el **Avance de la solicitud** (Completo / Pendiente).
2. Revisa cada documento y declaración y decide: **Verificar identidad**, **Rechazar documento**, **Rechazar declaración**, **Pedir cambios** o **Rechazar solicitud**. Cada decisión pide confirmación (**Confirmar decisión**).
3. Si vinculas a una persona existente: **Vincular sin cambiar sus datos** o **Vincular y actualizar sus datos**.
4. Con todo aprobado, pulsa **Aprobar documentación**: el cliente pasa a **Preactivado**.
5. Para dejarlo operativo, pulsa **Activar** (requiere CVU y comisión cargados).

📸 **Captura:** `img/11-cliente-acciones.png`

### 4.4 Otras acciones del cliente
Desde **Más acciones**: **Suspender**, **Reactivar**, **Nuevo bloqueo preventivo**, **Eximir créditos**, **Deshabilitar** (cancela el CVU y conserva el historial) y **Eliminar** (solo clientes sin movimientos y con permiso).

### 4.5 CVU
1. Abre **Usuarios con CVU** y pulsa **Nuevo CVU**.
2. Elige el cliente, completa el alias y el tipo (Operativa, Recaudación, Garantías, Sueldos).
3. Pulsa **Generar CVU (BDC/COELSA)**: el banco emite el CVU real. Puedes comprobar la disponibilidad del alias antes.
4. Para modificarlo usa **Editar CVU**.

📸 **Captura:** `img/12-cvu-lista.png`

### 4.6 Comisiones
1. Abre **Carga de comisiones** y pulsa **Nueva comisión**.
2. Busca el **Cliente** (email, legajo o nombre), elige **Operación**, **Modalidad** (**Monto fijo** o **Porcentaje**) y el **CVU** (o "General" para todos los que no tengan comisión propia).
3. Pulsa **Guardar**.

> ℹ️ La comisión del CVU prevalece sobre la del cliente, y las transferencias entre CVU del mismo cliente no pagan comisión ni IVA. Si el cliente no tiene evaluación de riesgo vigente, el panel te sugiere **Reevaluar**.

### 4.7 Riesgo y bloqueos del cliente
En la pestaña **Riesgo**, **Asignar** define el nivel de riesgo. **Bloquear cuenta** abre **Nuevo bloqueo manual**.

---

## 5. 💱 Movimientos

Pestañas: **Todos los movimientos**, **Depósitos**, **Retiros**, **Cobro de comisiones**, **Impuestos cobrados** y **Pagos con tarjeta**.

### Leer la tabla
Columnas: **Legajo**, **ID transacción**, **Tipo**, **CVU**, **Email**, **Nombre**, **Nombre destino**, **CUIT**, **Monto**, **Fecha** y **Estado**. Tipos: Depósito, Retiro, Transferencia, Pago con tarjeta, Liquidación de lote, Acreditación de lote, Adelanto y Ajuste de saldo, entre otros.

### Acciones por fila
**Ver detalle de la operación**, **Ver todas las líneas del TXID**, **Filtrar por este TXID**, **Ver movimientos del cliente** y **Cambiar estado**.

### Cambiar el estado de una operación
1. Pulsa **Cambiar estado**.
2. Elige el **nuevo estado** y confirma con **Confirmar cambio**.

### Pagos con tarjeta
Muestra **Fecha**, **TXID**, **Cliente**, **Comercio**, **Bandera**, **Monto**, **Comisión** y **Estado**, con exportación a Excel.

📸 **Captura:** `img/15-movimientos-lista.png` · `img/16-movimiento-detalle.png` · `img/17-movimiento-cambiar-estado.png`

---

## 6. 🏪 Comercios

**Comercios → Gestión** tiene tres pestañas: **Comercios**, **Códigos de categoría** y **Métodos de pago**.

### 6.1 Alta de un comercio
1. Pulsa **Nuevo comercio**.
2. **Cliente (legajo):** busca por nombre, legajo o correo y elige de la lista.
3. Completa **Nombre del comercio**, **Número de comercio / site id** (el número que Payway asignó), **Código de categoría**, **Nivel**, **Estado** y **Ejecutivo responsable**.
4. Pulsa **Crear comercio**.

> ℹ️ Un comercio en **Pendiente de aprobación** no opera hasta que se le asigne CVU y comisión.

📸 **Captura:** `img/18-comercio-nuevo.png`

### 6.2 Gestionar comercios
- Filtros: **Estado**, **Nivel** y **Alta desde / hasta**.
- Menú de fila: **Ver detalle**, **Editar**, **Habilitar** / **Deshabilitar** (cambio de estado) y **Deshabilitar** con motivo para darlo de baja (campo **Motivo de deshabilitación (requerido)**).

### 6.3 Códigos de categoría
**Nueva categoría** → **Código** (`CAT-XXX`), **Nombre**, **Descripción** → **Crear categoría**. Se puede **Editar**, **Activar/Desactivar** y **Eliminar**.

### 6.4 Métodos de pago y banderas
1. **Crear método de pago**: **Nombre** (ej. "Visa Débito"), **Tipo**, **Días hábiles acreditación** y **Estado**.
2. En cada comercio, **Agregar bandera**: elige la **Bandera**, la **Clave método pago**, y define **% Comisión MoliPay** y **% Comisión PayWay**; el **% Neto** se calcula solo.
3. En **Cuotas** define **Número de cuotas** y **TEM — Tasa Efectiva Mensual (%)**.

📸 **Captura:** `img/19-comercios-lista.png`

---

## 7. 🔗 Link de pago: acreditaciones

**Comercios → Link de pago** reúne las pestañas **Links de Pago**, **Lotes de Acreditación**, **Lotes de Venta**, **Calendario**, **Contracargos**, **Adelantos de Dinero**, **Resumen general** y **Parámetros**.

### 7.1 El recorrido de una venta
```text
Venta aprobada ─► Lote "Programado" ─► (archivo de Payway) ─► "Pendiente" ─► conciliar ─► Acreditar ─► "Acreditado"
```

### 7.2 Cargar la liquidación de Payway
1. Abre **Carga de liquidaciones** (*archivo diario de Payway*), origen **Payway / Decidir**.
2. Pulsa **Importar PayWay** y selecciona el archivo.
3. En **Vista previa** revisa las métricas: **Renglones**, **Con importe**, **En cero**, **Excepciones**, **Errores**, **Bruto**, **Costo + impuestos** y **Neto**. Puedes filtrar por **Se importa**, **Excepción**, **Error** o **Se ignora**.
4. Si el archivo está **Lista para confirmar**, pulsa **Confirmar importación**.
   - **Con errores:** corrígelos y vuelve a subirlo.
   - **Archivo ya importado:** no se vuelve a procesar.
5. El **Resultado** muestra "Importada" o "Importada con excepciones", con los **Lotes creados (Pendiente)**.

📸 **Captura:** `img/22-liquidacion-archivo.png`

### 7.3 Resolver excepciones
Los renglones sin comercio asignado o que no cuadran con las ventas pasan a **Excepciones de importación**. Revísalos, elige la resolución, agrega una nota (por ejemplo "devolución neteada en el día, confirmada con Payway") y pulsa **Confirmar**.

📸 **Captura:** `img/25-excepciones.png`

### 7.4 Conciliar y acreditar
1. En **Acreditaciones por día** elige la fecha de pago.
2. Para cada bandera, ingresa **Ingresó a la recaudadora** (el importe real que entró) y concilia. Si coincide, los lotes quedan listos; si no, verás la diferencia y no se concilia.
3. En **Lotes de Acreditación**, filtra los **Pendiente** y pulsa **Acreditar**.
4. En **Confirmar acreditación** revisa los importes y pulsa **Acreditar {monto}**: el neto se acredita en la subcuenta Operativa del comercio.

| Estado del lote | Significado |
|---|---|
| Programado | Payway todavía no pagó |
| Pendiente | Llegó en el archivo; falta acreditar |
| Adelantado | Ya se adelantó al comercio |
| Acreditado | Neto en la cuenta del comercio |
| Contracargo | Afectado por un contracargo |

Acciones por fila: **Ver detalle** (o **Ver liquidación**), **Subir CSV**, **Acreditar** y **Ver contracargo**.

📸 **Captura:** `img/26-acreditaciones-dia.png` · `img/27-lotes-acreditacion.png`

> ℹ️ Los pasos de **Confirmar acreditación** se detallan a continuación: el botón **Acreditar** se habilita solo en lotes *Pendiente* y conciliados.

### 7.5 Ejecución masiva
**Ejecución masiva de acreditaciones**: *seleccionar, revisar, confirmar y ver resultados; solo se acredita si los números cierran*. Pulsa **Nueva ejecución** y sigue el asistente.

### 7.6 Calendario, lotes de venta y resumen
- **Calendario de acreditaciones:** vistas **Lista por fecha** y **Calendario mensual**.
- **Lotes de Venta:** filtra por **Buscar**, **Bandera**, **Comercio** y fechas.
- **Resumen general:** **Total pendiente de acreditar**, **Total bruto**, **Neto MoliPay**, **Neto Payway**, y bloques de conciliado sin acreditar, adelantos sin compensar, deuda de comercios, impuestos y retenido por contracargos.

📸 **Captura:** `img/30-resumen-general.png`

### 7.7 Parámetros de acreditación
En **Parámetros** (permiso de gestión) ajustas lo que usa el cálculo de cada lote: **Cierre de lote** (%), **IVA incluido en el cierre**, **IVA sobre la tasa MoliPay**, **Aplicar impuestos asignados**, **Base de los impuestos asignados** (Neto de Payway / Bruto), **Tolerancia de cuadre**, **Antigüedad mínima para adelantos** (días), **Bloquear retiros con deuda** y **Hora de corte de ventas** (`24:00` = sin corte).

> ℹ️ Un cambio afecta solo a los lotes sin acreditar y queda en el **Historial de cambios** (Fecha, Parámetro, Antes, Después, Usuario).

---

## 8. 🛡️ Contracargos y devoluciones

Un **contracargo** es un reclamo del comprador. El monto se retiene en el lote de la venta.

### 8.1 Importar el reporte de Payway
1. En **Contracargos**, pulsa **Importar reporte** (*Contracargos y Devoluciones de Payway*).
2. Selecciona el archivo y confirma.

📸 **Captura:** `img/32-contracargos-lista.png`

### 8.2 Identificar la venta
1. Abre el contracargo. En **Venta del contracargo** verás las ventas candidatas (las de **Mismo importe** aparecen marcadas).
2. Pulsa **Es esta** en la correcta. Verás "Venta identificada". Puedes **Cambiar** o **Quitar la venta**.

### 8.3 Gestionar el reclamo
| Acción | Cuándo |
|---|---|
| **Iniciar mediación** | Contracargo *Abierto* ("Mediación iniciada") |
| **Aceptar contracargo** | Gana el comprador: la retención queda definitiva (**Cerrar contracargo**) |
| **Resolver a favor del comercio** | Gana el comercio: se devuelve lo retenido |
| **Confirmar simulación** | Para contracargos en estado *Simulado* |

Ciclo de estados: Abierto → En mediación → Cerrado (a favor del comercio o con retención). Los cierres **no se pueden deshacer**.

📸 **Captura:** `img/34-contracargo-detalle.png`

### 8.4 Devolver dinero al comprador
1. En el detalle, abre **Devolución**.
2. Completa **Monto a devolver** y **Motivo de la devolución** (obligatorio).
3. Confirma. El sistema pide la devolución a Payway: verás "Devolución aprobada por Payway" o "Payway rechazó la devolución".

> ⏳ Si Payway no responde, la devolución queda *incierta* y se confirma sola al consultar el pago.

---

## 9. ⚡ Adelantos

**Adelantos de Dinero** — KPI **Adelantos en curso**.

### Flujo
1. La empresa **solicita** un adelanto.
2. Tú revisas: en **Monto aprobado (no puede superar el tope)** defines el importe, en **Tasa (%)** el descuento único y puedes agregar **Notas / motivo**. Puedes **Rechazar**.
3. La empresa **acepta** la oferta.
4. Pulsa **Acreditar y mover saldo**. Solo se acreditan adelantos aceptados.
5. Al acreditar los lotes del comercio, el adelanto se compensa en orden de antigüedad.

> ⚠️ Si la recaudadora no alcanza para cubrir el adelanto, el botón indica **Recaudadora insuficiente** y no se permite la operación.

📸 **Captura:** `img/37-adelantos-lista.png`

---

## 10. 🔌 APIs externas

**Comercios → APIs** (*"APIs externas"*) con pestañas **Credenciales**, **Endpoints**, **Permisos** y **Resolvers**.

### 10.1 Solicitudes de acceso
1. En **Credenciales**, revisa **Solicitudes para revisar**.
2. Acciones por cliente: **Ver detalle**, **Permisos y límites**, **Aprobar acceso (Homologación)**, **Rechazar solicitud**, **Aprobar pase a producción**, **Rechazar pase**, **Suspender**, **Reactivar**, **Habilitar de nuevo (Homologación)** y **Revocar definitivamente**.
3. Cada acción pide un **Motivo (obligatorio)** que queda registrado.
4. Para dar acceso sin esperar una solicitud, usa **Habilitar API a un cliente**: queda aprobada en Homologación y la empresa genera sus propias llaves en su portal.

📸 **Captura:** `img/39-apis-credenciales.png`

### 10.2 Endpoints
**Nuevo endpoint** → **Nombre del endpoint**, **Path**, **Tipo de endpoint**, **Grupo**, **Descripción**, **Estado**. Filtros por **Estado**, **Grupo** y **Método**. Puedes **Editar**, **Habilitar/Deshabilitar** o **Eliminar**.

### 10.3 Permisos
Por cliente y ambiente defines endpoints, métodos, **límite por minuto** e **IPs permitidas** (**Permisos de API**).

### 10.4 Resolvers (pagos con transferencia)
**Nuevo resolver** → **Nombre**, **CUIT (11 dígitos)**, **Nombre Reverso**, **Formato web**, **PCP ID**, **ID del PCP**, **URL** y **Token**. Se pueden **Editar**, **Activar/Desactivar** y **Eliminar**.

---

## 11. 🧾 Impuestos

**Comercios → Impuestos** reúne **Impuestos**, **Usuarios con impuestos**, **Ingresos brutos** y **Débitos y créditos**.

### 11.1 Catálogo
**Nuevo impuesto** → **Código** (ej. `DEBITOS_CREDITOS`), **Nombre**, **Descripción**, **Ámbito** (Interno / Externo), **Estado** y **Fuente de la alícuota** (fija, padrón mensual o por cliente). Agrega al menos una alícuota con su fecha de inicio.

### 11.2 Asignar impuestos a un cliente
1. En **Usuarios con impuestos**, pulsa **Nueva asignación**.
2. Busca al usuario por correo o legajo, elige el **Impuesto**, el **Tipo de operación** (Pay-In / Pay-Out), el **Estado** y el **Cálculo** (**Porcentaje** con **Alícuota (%)** de 0 a 100, o **Monto fijo**).
3. Guarda. *Sin asignación activa, el impuesto no se cobra.*

📸 **Captura:** `img/43-impuestos-catalogo.png`

### 11.3 Ingresos Brutos
Pestañas **Padrones**, **Presentaciones** y **Auditoría**.
1. En **Padrones** carga el padrón SIRCUPA; estados **Borrador**, **Vigente** y **Reemplazado**.
2. Con **Generar reporte** elige **Período** y **Tramo** y pulsa **Continuar**.
3. En **Presentaciones** marca como presentadas las retenciones; al pagarlas se netean de lo retenido.

### 11.4 Débitos y créditos
- **Nueva exención:** **CUIT** (11 dígitos), **Impuesto**, **Dirección** ("Ambos" crea dos altas: entrantes y salientes) y **Tipo** → **Crear exención**.
- **Verificar vencidas:** lista las exenciones vencidas y las pasa a inactivas.
- **Presentaciones:** gestiona las presentaciones ante ARCA.

---

## 12. 📑 Reportes

**Administración → Reportes** ofrece:

| Reporte | Contenido |
|---|---|
| Conciliaciones Bancarias | Cruce con extractos |
| Reportes BCRA | Régimen informativo de proveedores de servicios de pago |
| Reportes AFIP | F.8125 / F.8126 (ARCA) |
| Reportes de Comisiones | Comisiones por período |
| Reportes de Movimientos | Movimientos exportables |
| Actividad de Usuarios | Por legajo |
| Reportes de Impuestos | Retenciones presentadas y pagadas |
| Conciliaciones BLP | Archivos de Payway, pagos y liquidaciones |
| Reporte por Unidad de Negocio | CVU, Link de pago y E-commerce |

### Cómo generar un reporte
1. Abre el reporte y elige el **período**.
2. Pulsa **Generar / Vista previa** y revisa los totales.
3. Descarga: **Descargar Excel**, **TXT/XML** (impuestos) o **Descargar reporte**.
4. Tras presentarlo ante el organismo, pulsa **Marcar como presentado** (puedes anotar el número de presentación y la fecha de envío).

### BCRA
- **Presentaciones** y **Partidas y parámetros**. Archivos: Apartado A, Apartado B, Padrón y Transferencias intraentidades; también el **paquete ZIP**.
- Acciones: **Generar**, **Vista previa**, **Descargar**, **Corregir** y **Marcar presentado**. **Generar faltantes** completa los archivos que falten.

### AFIP
**Generar / Vista previa**, **Descargar .txt oficial**, **Descargar Excel de control**, **Marcar como presentado** y **Generar rectificativa**.

> ✅ **Buena práctica:** valida los reportes regulatorios con el área contable antes de presentarlos. MoliPay los prepara y tú decides cuándo presentarlos.

📸 **Captura:** `img/47-reportes-catalogo.png`

---

## 13. 🚨 Alertas y bloqueos

### 13.1 Listado de alertas
1. Revisa las alertas con estados **Sin asignar**, **Activo** o **En plazo**.
2. Abre una para ver el **Detalle de alerta** (regla, estado, coincidencia PLAFT y **Vencimiento (90 días corridos)**).
3. **Asigna** un **Analista asignado** (**Asignar** / **Reasignar**).
4. Pulsa **Aceptar (iniciar revisión)** o **Descartar: falso positivo**. Escribe el **dictamen** (mínimo 5 caracteres).

### 13.2 Lista restrictiva (PLAFT)
**Cargar lista restrictiva (PLAFT)**: indica el nombre de la lista y sube un CSV o Excel con las columnas `nombre` (obligatoria), `dataid`, `variante/alias`, `documento`, `origen` y `referencia`.

### 13.3 Bloqueos
**Listado de bloqueos**: *un bloqueo activo frena egresos y retiene depósitos.*
- **Nuevo bloqueo manual:** busca al cliente por legajo, correo o nombre y pulsa **Bloquear**.
- **Aceptar bloqueo** (los generados automáticamente) o **Desbloquear** (con **Motivo de liberación**).
- Alcance: **Toda la cuenta** o **Subcuenta**.

### 13.4 Parámetros
- **Parámetros de alertas:** umbrales (monto mínimo por operación, ventana de evaluación en días, aumento respecto del mes anterior) con **Guardar configuración**.
- **Parámetros de bloqueos:** umbrales que activan un bloqueo automático hasta revisión de compliance. **Agregar nuevos parámetros de usuario**, **Guardar cambios** y **Eliminar**.

### 13.5 Centro de alertas
**Centro de alertas** concentra *lo que requiere acción en todos los módulos*; cada alerta se cierra sola al resolverse su causa. Filtra por **Módulo** o por comercio/cliente/marca. La **campana** del encabezado permite **Marcar como leídas las que se ven**.

---

## 14. 🧑‍💼 Administración

### 14.1 Usuarios del backoffice
1. En **Usuarios backoffice**, pulsa **Invitar usuario**.
2. Escribe nombre completo, email y elige un **Rol**. La persona recibe un correo para definir su contraseña.
3. Filtros: **Rol** y **Estado** (Activos, Inactivos, Invitados).
4. Acciones: **Editar**, **Reenviar invitación**, **Resetear contraseña**, **Activar** y **Desactivar**.

> ℹ️ No puedes cambiar tu propio rol, y solo un Admin puede cambiar el rol de otro Admin.

📸 **Captura:** `img/55-usuarios-backoffice.png`

### 14.2 Roles y permisos
1. **Nuevo rol** (o clona uno existente) y ponle nombre.
2. Marca los permisos por módulo. **Expandir todo** / **Contraer todo** y **Buscar permiso** facilitan la tarea.
3. Pulsa guardar ("Permisos guardados.").
4. El rol **Admin** tiene acceso total y no se edita. Para eliminar un rol, no debe tener usuarios asignados.

📸 **Captura:** `img/57-roles-permisos.png`

### 14.3 Actividad
**Eventos de seguridad** y **Roles y permisos**: filtra por **Desde** / **Hasta** y revisa quién cambió qué, con el antes y el después.

### 14.4 Registros (fondos)
- **Fondos por usuario** y **Total de fondos**. El **control de cuadre** compara los saldos de los usuarios más los impuestos retenidos contra el banco: *si no es cero, hay movimientos del banco sin registrar*.
- **Cargar saldo del banco** → **Registrar saldo** (con el N° de extracto o referencia); **Guardar foto del día** conserva el estado. Estados **Conciliado** / **Sin cargar**.

### 14.5 Soporte
- **Consultas frecuentes:** busca por **ID de Coelsa** para ver fecha, monto y estado (Acreditado, Pendiente, Rechazado) de un depósito o retiro.
- **Bloqueo de funciones:** **Nuevo bloqueo** por **Tipo de bloqueo** (Login, Registro, Depósito, Retiro, Transferencia interna) y **A quién se aplica** (email del usuario o todos).

---

## 15. ⚙️ Sistema

| Pantalla | Qué ofrece |
|---|---|
| **Salud de módulos** | Panorama informativo del estado de los módulos |
| **Integraciones / Logins** | Programación y ejecución manual de los procesos configurados (**Ejecutar todos los logins**, **Ejecutar Específico**, **Configurar Logs**) |
| **Notificaciones** | Centro de notificaciones de eventos de negocio |
| **Comunicación** | **Nuevo mensaje de difusión** para registrar avisos de incidentes o mantenimientos, con **Historial de comunicaciones** |

> ℹ️ En **Comunicación**, el mensaje queda registrado como pendiente de envío.

---

## 16. ❓ Preguntas frecuentes

**No veo un módulo del menú.**
Tu rol no incluye el permiso. Pide a un administrador que lo agregue en *Roles y permisos*.

**Un lote no me deja acreditar.**
Debe estar **Pendiente** y conciliado con la recaudadora. Verifica el importe ingresado en *Acreditaciones por día*.

**El archivo de Payway tiene errores.**
Corrígelos y súbelo de nuevo; mientras tenga errores no se puede confirmar. Si ya se importó, el sistema lo informa y no lo duplica.

**¿Cómo corrijo una operación mal registrada?**
Los asientos son inmutables: se corrige con un cambio de estado o un reverso, nunca editando el importe.

**¿Cómo doy de alta a un cliente nuevo?**
El cliente completa su alta en el portal. Tú revisas en **Usuarios**: **Revisar onboarding** → **Aprobar documentación** → asignas CVU y comisión → **Activar**.

**¿Dónde veo por qué un saldo es el que es?**
En **Movimientos**, filtrando por el cliente o por el TXID: cada operación muestra todas sus líneas.

---

## 📸 Lista de control de capturas

> Se capturan solo las **pantallas prioritarias** con datos reales; el resto se explica con texto.

| # | Archivo | Pantalla |
|---|---|---|
| 00 | `img/00-menu-principal.png` | Menú |
| 01–02 | `img/01-login.png`, `img/02-definir-clave.png` | Acceso |
| 03–07 | `img/03-dashboard-general.png` … `img/07-gasto-nuevo.png` | Dashboards |
| 08–14 | `img/08-clientes-lista.png` … `img/14-comision-nueva.png` | Clientes |
| 15–17 | `img/15-movimientos-lista.png` … `img/17-movimiento-cambiar-estado.png` | Movimientos |
| 18–21 | `img/18-comercio-nuevo.png` … `img/21-bandera-nueva.png` | Comercios |
| 22–31 | `img/22-liquidacion-archivo.png` … `img/31-parametros-acreditacion.png` | Acreditaciones |
| 32–36 | `img/32-contracargos-lista.png` … `img/36-devolucion.png` | Contracargos |
| 37–38 | `img/37-adelantos-lista.png`, `img/38-adelanto-gestion.png` | Adelantos |
| 39–42 | `img/39-apis-credenciales.png` … `img/42-apis-resolvers.png` | APIs |
| 43–46 | `img/43-impuestos-catalogo.png` … `img/46-dyc-exenciones.png` | Impuestos |
| 47–49 | `img/47-reportes-catalogo.png` … `img/49-reporte-afip.png` | Reportes |
| 55–60 | `img/55-usuarios-backoffice.png` … `img/60-soporte.png` | Administración |

**Recomendaciones:** resolución 1440 × 900, tema claro, datos de prueba, y un recuadro resaltando el botón o campo del paso.
