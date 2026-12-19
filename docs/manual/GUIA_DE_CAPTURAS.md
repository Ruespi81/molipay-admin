# 📸 Guía de capturas — Manual del operador

Todo lo necesario para tomar las capturas de [`MANUAL_OPERADOR.md`](MANUAL_OPERADOR.md) en orden y después generar el PDF.

---

## 1. 🧰 Preparación del entorno

| Qué | Cómo |
|---|---|
| 🗄️ Base de datos | Proyecto Supabase **de pruebas** con todas las migraciones aplicadas |
| 💳 Backend | `cd molipay-back && bun run dev` (`http://localhost:3000`) con BDC en `sandbox` |
| 🛠️ Backoffice | `cd molipay-admin && bun run dev` con `VITE_BACKEND_URL=http://localhost:3000` |
| 🏢 Portal | `cd MoliPay-Enterprises && bun run dev`: se usa para generar ventas y altas de prueba |
| 💠 Payway | Sandbox; las ventas se generan con **Simular pago** del checkout |

## 2. 👤 Usuarios del backoffice necesarios

| Usuario | Rol | Para qué |
|---|---|---|
| **Admin** | Superadministrador | Casi todas las capturas |
| **Operador acotado** | Rol con pocos permisos (por ejemplo solo *Clientes: lectura*) | Mostrar un menú reducido (`00-menu-principal` alternativo) y "Sin permiso" |
| **Invitado** | Usuario recién invitado | `02-definir-clave` |

## 3. 🧪 Datos de prueba que debes cargar antes

| Dato | Cómo conseguirlo |
|---|---|
| 👥 **Clientes en cada estado** | Usa el portal para crear altas y avanza algunos desde el backoffice: 1 *Registrado*, 1 *Preactivado*, 2 *Activado*, 1 *Suspendido*; 1 **persona jurídica** con onboarding por revisar |
| 🆔 **CVU** | 1 cliente con CVU asignado y 1 sin CVU (para *Nuevo CVU*) |
| 💲 **Comisiones** | 1 comisión cargada por cliente y 1 por CVU |
| 🏪 **Comercios** | 2 comercios *Activo*, 1 *Pendiente de aprobación*; 3 categorías; 4 métodos de pago con sus banderas y cuotas |
| 🛒 **Ventas** | 8 a 10 ventas aprobadas (desde el checkout con **Simular pago**) en 2–3 fechas y 2 banderas |
| 📦 **Lotes** | Lotes *Programado*, *Pendiente*, *Acreditado* y uno *Contracargo* (usa las ayudas de prueba del encabezado de **Lotes de Acreditación**: *generar archivo Payway de prueba* y *CSV de contracargos de prueba*) |
| 📄 **Archivo de liquidación** | Uno **correcto**, uno **con excepciones** y uno **con errores** (para la vista previa) |
| 🛡️ **Contracargos** | 1 *Abierto*, 1 *En mediación*, 1 cerrado, 1 *Simulado* |
| ⚡ **Adelantos** | 1 *Pendiente* (por gestionar) y 1 *Aceptado* (para acreditar) |
| 🔌 **APIs** | 1 solicitud de acceso pendiente, 1 cliente en Homologación, 1 resolver |
| 🧾 **Impuestos** | 2 impuestos en el catálogo, 2 asignaciones, 1 padrón en *Borrador*, 1 exención |
| 📑 **Reportes** | Datos suficientes en el último mes para generar al menos BCRA y AFIP en vista previa |
| 🚨 **Alertas** | 3 alertas (usa **Simular depósito** en entorno de pruebas), 1 bloqueo activo, 1 lista PLAFT cargada |
| 🧑‍💼 **Equipo** | 3 usuarios backoffice con distintos roles (activo, invitado, inactivo) |
| 💰 **Fondos** | 1 saldo de banco cargado y 1 "foto del día" |

> ⚠️ **Simular depósito**, **Simular historial** y las ayudas de prueba existen **solo para entornos de prueba**. Úsalas para generar datos, pero no las incluyas en el manual de producción.

## 4. 🎨 Reglas de estilo

| Regla | Valor |
|---|---|
| Resolución | **1440 × 900**, zoom 100 % |
| Navegador | Chrome o Edge limpio, sin extensiones visibles |
| Tema / idioma | Claro · Español |
| Formato | **PNG**, ancho máximo 1600 px |
| Nombres | Exactos, `img/NN-descripcion.png` |
| Datos | Solo ficticios; difumina correos, CUIT y CBU reales |
| Resaltado | Recuadro **rojo** de 3 px sobre el botón o campo del paso |
| Estado | Pantalla completamente cargada, sin toasts a medias |
| Tablas | Con 5–8 filas visibles; sin filas vacías ni "undefined" |

## 5. ✅ Lista de capturas

> ⭐ **Solo se capturan las pantallas prioritarias**: 00, 01, 03, 04, 08, 09, 11, 12, 15, 16, 17, 18, 19, 22, 25, 26, 27, 30, 32, 34, 37, 39, 43, 47, 55, 57.
> Las demás filas se dejan como referencia y no se toman.

| # | Archivo | Ruta / Pantalla | Preparar | Resaltar |
|---|---|---|---|---|
| 00 | `00-menu-principal.png` | `/admin` | Admin, menú completo | — |
| 01 | `01-login.png` | `/` | Sin sesión | **Iniciar sesión** |
| 02 | `02-definir-clave.png` | `/definir-clave` | Enlace de invitación; contraseña a medias con reglas marcadas | **Guardar y entrar** |
| 03 | `03-dashboard-general.png` | `/admin` | Con datos | Tarjetas KPI |
| 04 | `04-dashboard-financiero.png` | `/admin/dashboard/financiero` | Mes con movimientos | **A revisar** |
| 05 | `05-dashboard-clientes.png` | `/admin/dashboard/clientes` | Mes y cliente elegidos | Selectores **Mes** / **Período** |
| 06 | `06-dashboard-rentabilidad.png` | `/admin/dashboard/rentabilidad` | 2 gastos cargados | **Rendimiento** |
| 07 | `07-gasto-nuevo.png` | Modal *Cargar gasto* | Datos de ejemplo | **Monto ($)** |
| 08 | `08-clientes-lista.png` | `/admin/general/usuarios` | Clientes en varios estados | Columna **Estado** |
| 09 | `09-cliente-ficha.png` | `/admin/general/usuarios/<legajo>` | Cliente Activado | Pestañas |
| 10 | `10-onboarding-revision.png` | Ficha de persona jurídica → *Revisar onboarding* | Solicitud con documentos | **Avance de la solicitud** |
| 11 | `11-cliente-acciones.png` | Barra de acciones del cliente | Cliente Registrado con **Más acciones** desplegado | **Aprobar documentación** |
| 12 | `12-cvu-lista.png` | `/admin/general/usuarios/cvu` | Con CVU | **Nuevo CVU** |
| 13 | `13-cvu-nuevo.png` | Modal *Nuevo CVU* | Cliente elegido | **Generar CVU (BDC/COELSA)** |
| 14 | `14-comision-nueva.png` | `/admin/general/usuarios/comisiones` → *Nueva comisión* | Modalidad elegida | **Guardar** |
| 15 | `15-movimientos-lista.png` | `/admin/general/movimientos` | Varios tipos | Columna **Tipo** |
| 16 | `16-movimiento-detalle.png` | Detalle de una operación | Operación con comisión e impuestos | Líneas de la operación |
| 17 | `17-movimiento-cambiar-estado.png` | Modal *Cambiar estado* | Estado elegido | **Confirmar cambio** |
| 18 | `18-comercio-nuevo.png` | Modal *Nuevo comercio* | Cliente elegido | **Crear comercio** |
| 19 | `19-comercios-lista.png` | `/admin/comercios/gestion` | 3 comercios | Menú de fila |
| 20 | `20-metodo-pago-nuevo.png` | Modal *Crear método de pago* | Datos de ejemplo | **Días hábiles acreditación** |
| 21 | `21-bandera-nueva.png` | Diálogo *Agregar bandera* | Comisiones cargadas | **% Neto (autocalculado)** |
| 22 | `22-liquidacion-archivo.png` | `/admin/comercios/link-pago/liquidaciones` (paso *Archivo*) | Sin archivo | **Importar PayWay** |
| 23 | `23-liquidacion-vista-previa.png` | Paso *Vista previa* | Archivo correcto | **Confirmar importación** |
| 24 | `24-liquidacion-resultado.png` | Paso *Resultado* | Importada con excepciones | **Lotes creados (Pendiente)** |
| 25 | `25-excepciones.png` | `/admin/comercios/link-pago/excepciones` | 2–3 excepciones | **Confirmar** |
| 26 | `26-acreditaciones-dia.png` | `/admin/comercios/link-pago/acreditaciones` | Fecha con lotes | **Ingresó a la recaudadora** |
| 27 | `27-lotes-acreditacion.png` | Pestaña *Lotes de Acreditación* | Lotes en varios estados | **Acreditar** |
| 28 | `28-confirmar-acreditacion.png` | Modal *Confirmar acreditación* | Lote Pendiente conciliado | **Acreditar {monto}** |
| 29 | `29-calendario.png` | Pestaña *Calendario* | Vista *Calendario mensual* | Pestañas de vista |
| 30 | `30-resumen-general.png` | Pestaña *Resumen general* | Con datos | KPI **Total pendiente de acreditar** |
| 31 | `31-parametros-acreditacion.png` | Pestaña *Parámetros* | Con historial de cambios | **Hora de corte de ventas** |
| 32 | `32-contracargos-lista.png` | Pestaña *Contracargos* | 4 contracargos | **Importar reporte** |
| 33 | `33-contracargos-importar.png` | Diálogo de importación | Archivo de prueba elegido | Zona de carga |
| 34 | `34-contracargo-detalle.png` | Detalle de contracargo *Abierto* | — | **Iniciar mediación** |
| 35 | `35-contracargo-identificar-venta.png` | Sección *Venta del contracargo* | Candidatas con "Mismo importe" | **Es esta** |
| 36 | `36-devolucion.png` | Sección de devolución | Monto y motivo completos | **Monto a devolver** |
| 37 | `37-adelantos-lista.png` | Pestaña *Adelantos de Dinero* | 2 adelantos | KPI **Adelantos en curso** |
| 38 | `38-adelanto-gestion.png` | Detalle de adelanto *Pendiente* | Monto y tasa cargados | **Acreditar y mover saldo** |
| 39 | `39-apis-credenciales.png` | `/admin/comercios/apis` | Solicitud pendiente | **Aprobar acceso (Homologación)** |
| 40 | `40-apis-endpoints.png` | Pestaña *Endpoints* | Varios endpoints | **Nuevo endpoint** |
| 41 | `41-apis-permisos.png` | Pestaña *Permisos* | Cliente elegido | Límite por minuto / IPs |
| 42 | `42-apis-resolvers.png` | Pestaña *Resolvers* | 1 resolver | **Nuevo resolver** |
| 43 | `43-impuestos-catalogo.png` | `/admin/comercios/impuestos` | 2 impuestos | **Nuevo impuesto** |
| 44 | `44-impuestos-asignacion.png` | Modal *Nueva asignación de impuesto* | Cálculo *Porcentaje* | **Alícuota (%)** |
| 45 | `45-iibb-padrones.png` | Pestaña *Ingresos brutos* → *Padrones* | 1 padrón Borrador | **Generar reporte** |
| 46 | `46-dyc-exenciones.png` | Pestaña *Débitos y créditos* | 1 exención | **Nueva exención** |
| 47 | `47-reportes-catalogo.png` | `/admin/administracion/reportes` | — | Tarjetas de reportes |
| 48 | `48-reporte-bcra.png` | Reportes BCRA → *Presentaciones* | Mes con archivos generados | **Descargar paquete ZIP** |
| 49 | `49-reporte-afip.png` | Reportes AFIP | Vista previa abierta | **Descargar .txt oficial** |
| 50 | `50-alertas-lista.png` | `/admin/general/alertas` | 3 alertas | Columna de estado |
| 51 | `51-alerta-detalle.png` | Detalle de alerta | Dictamen en blanco | **Aceptar (iniciar revisión)** |
| 52 | `52-bloqueos.png` | Pestaña *Listado de bloqueos* | 1 bloqueo activo | **Desbloquear** |
| 53 | `53-parametros-alertas.png` | *Parámetros de alertas* | Umbrales visibles | **Guardar configuración** |
| 54 | `54-centro-alertas.png` | `/admin/centro-alertas` | Alertas de varios módulos | Filtro **Módulo** |
| 55 | `55-usuarios-backoffice.png` | `/admin/administracion/usuarios` | 3 usuarios | **Invitar usuario** |
| 56 | `56-invitar-usuario.png` | Modal *Invitar usuario* | Datos de ejemplo | Selector de **Rol** |
| 57 | `57-roles-permisos.png` | `/admin/administracion/usuarios/roles` | Un rol expandido | **Guardar** |
| 58 | `58-actividad.png` | `/admin/administracion/usuarios/actividad` | Con eventos | Filtros **Desde** / **Hasta** |
| 59 | `59-registros-fondos.png` | `/admin/administracion/registros` | Saldo del banco cargado | Control de cuadre |
| 60 | `60-soporte.png` | `/admin/administracion/soporte` | Búsqueda por ID de Coelsa con resultado | Campo **ID de Coelsa** |
| 61 | `61-salud-modulos.png` | `/admin/modulos` | — | KPIs |
| 62 | `62-comunicacion.png` | `/admin/incidentes` | Historial con 1 mensaje | **Registrar mensaje** |

## 6. 🔁 Orden recomendado

1. **Sin sesión:** 01 y 02.
2. **Como Admin, con datos:** 00, 03–07 (dashboards) → 08–14 (clientes) → 15–17 (movimientos).
3. **Comercios y acreditaciones, en este orden** (cada paso prepara el siguiente): 18–21 → 22–25 (liquidación) → 26–31 (conciliar y acreditar) → 32–36 (contracargos) → 37–38 (adelantos).
4. **Configuración:** 39–46 (APIs e impuestos), 47–49 (reportes), 50–54 (alertas).
5. **Administración y sistema:** 55–62.

## 7. 🧾 Control de calidad

- [ ] Nombre exacto y formato PNG.
- [ ] Sin datos reales ni credenciales.
- [ ] Pantalla cargada, sin toasts a medias.
- [ ] Elemento del paso resaltado y legible.
- [ ] Misma resolución y tema que el resto.

## 8. 📄 Generar el PDF

```bash
node docs/manual-tools/build-manual.mjs molipay-admin/docs/manual/MANUAL_OPERADOR.md --pdf
```

Detalles en [`../../../docs/manual-tools/README.md`](../../../docs/manual-tools/README.md).
