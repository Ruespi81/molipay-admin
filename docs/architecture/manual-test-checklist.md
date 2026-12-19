# Checklist de prueba manual

Recorrer después de cada fase las pantallas que tocó. Marcar lo que se probó.

## Sesión (todas las fases)
- [ ] Iniciar sesión, navegar, cerrar sesión: vuelve al login.
- [ ] Usuario A inicia sesión y ve sus datos → cierra sesión → usuario B inicia sesión: no aparece nada de A.
- [ ] Con un rol sin permisos para una sección: el menú la oculta y la URL muestra "sin permiso".

## Fase 1 (molipay-admin)
- [ ] Listas con estado vacío / error / sin permiso: Comercios, Impuestos, Asignaciones de impuestos,
      APIs (credenciales, endpoints, resolvers), Usuarios, Personas jurídicas, Comisiones, Categorías de comercio.
- [ ] Montos con formato `$ 1.234,56`: Link de pago (lotes, lotes de venta, adelantos, contracargos, resumen),
      Alertas (tablas, bloqueos, monitoreo, perfiles), ficha de usuario (subcuentas), Dashboard, Comisiones,
      Movimientos, Reportes BCRA.
- [ ] Fechas: Alertas (listado y gestión), Reportes BCRA, Acreditaciones (lote, ejecución, liquidaciones,
      parámetros, calendario), modales de carga CSV y confirmación de acreditación, Actividad (con segundos).
- [ ] Descargas: Reportes (Excel, CSV, TXT/XML), Registros (Excel), Calendario de acreditaciones (Excel),
      Detalle de lote (Excel), Actividad (Excel), Reglas de alertas (CSV), Padrón IIBB (CSV de errores),
      CSV de contracargos, CSV de la ficha de usuario.
- [ ] Búsquedas con `%` o `_` en listas paginadas (APIs, notificaciones, categorías, códigos de error,
      comercios, integraciones, resolvers).

## Fase 2 (molipay-admin)
- [ ] Permisos: al recargar, el menú aparece al instante (caché) y se revalida; con otro usuario no se ven los del anterior.
- [ ] Modo desarrollador y rol demo: se guardan al recargar (la primera vez arrancan apagados por el cambio de formato).
- [ ] Realtime: con dos pestañas, crear/editar en una y ver que se actualiza en la otra: Usuarios (clientes),
      Movimientos, Líneas de movimiento, Contracargos, Enlaces de pago, QR / puntos de venta.
- [ ] Archivos: adjuntar y abrir adjunto de una alerta; subir y ver certificado de exención; subir, ver y borrar
      adjunto de contracargo; subir archivo de conciliación y luego "cruzar" desde Reportes; ver documentos KYC
      en la ficha del usuario (miniaturas y original).
- [ ] Ejecución masiva de acreditaciones: la selección del listado llega al paso 1.
- [ ] Login con credenciales incorrectas: mensaje en español.

## Fase 3 (molipay-admin: piloto rbac + activity)
- [ ] Roles: ver la matriz, marcar/desmarcar, guardar, crear rol (vacío y desde otro), clonar, editar nombre,
      eliminar con reasignación. Los errores de la base (p. ej. "último Admin") se muestran en español.
- [ ] Usuarios backoffice: el selector de roles carga; después de invitar, el contador de usuarios por rol se actualiza.
- [ ] Menú y permisos: con un rol limitado solo aparecen sus secciones; una URL sin permiso muestra "sin permiso".
- [ ] Actividad: pestañas Eventos de seguridad y Roles y permisos, filtros, "Cargar más", detalle y Excel.
- [ ] Cerrar sesión y entrar con otro usuario: no se ven roles, permisos ni actividad del anterior.

## Fase 5a (molipay-admin)
- [ ] El layout (menú, encabezado con nombre y rol, Salir) se ve y funciona igual.
- [ ] Formularios en modal (p. ej. crear rol, invitar usuario): Escape cierra, el foco no salta al escribir, el pie con
      los botones queda fijo si el contenido es largo, mientras guarda no se puede cerrar.
- [ ] Confirmaciones (p. ej. eliminar rol, acciones de alertas): al confirmar se cierra sola; si falla queda abierta.
- [ ] Roles: cambiar de rol con cambios sin guardar pide confirmación con el diálogo de la app (no el del navegador).
- [ ] Modal sobre modal (confirmar desde un formulario): el de confirmación queda arriba.

## Admin ola 1 (auth, usuarios backoffice, sistema, notificaciones)
- [ ] Login: email inválido / contraseña vacía muestran el error en el campo; credenciales incorrectas muestran
      "Usuario o contraseña incorrectos."; con datos correctos entra a /admin.
- [ ] Definí tu contraseña (link de invitación o reseteo): reglas en vivo, error si no coinciden, guarda y entra.
- [ ] Usuarios backoffice: listar, buscar, filtrar por rol y estado, paginar.
- [ ] Invitar: validaciones por campo; email ya registrado muestra el mensaje de la Edge Function; invitación ok.
- [ ] Editar nombre y rol (no tu propio rol; un no-Admin no toca a un Admin).
- [ ] Reenviar invitación / resetear clave / desactivar / activar: confirmación, mensaje de éxito; si falla, error y el
      diálogo queda abierto.
- [ ] Comercios: el selector de ejecutivo responsable carga.
- [ ] Configuración (integraciones y logins), Módulos, Incidentes, Notificaciones: se ven igual que antes.

## Admin ola 2 (APIs externas)
- [ ] Credenciales: listado, búsqueda, filtro por estado, aviso de pases pendientes y "Ver solicitudes".
- [ ] Aprobar pase / reactivar: piden confirmación y actualizan la lista.
- [ ] Rechazar / suspender / revocar: motivo obligatorio; si la RPC falla, el error queda en el diálogo.
- [ ] Detalle: información, llaves (revocar con motivo), webhooks y entregas (reintentar fallidas), logs, historial.
- [ ] Permisos: elegir comercio (también desde "Permisos y límites"), cambiar Sandbox/Producción sin perder lo
      marcado, guardar (mensaje de éxito), descartar, límites e IPs.
- [ ] Endpoints: filtros + paginación, alta/edición (path duplicado marca el campo), habilitar/deshabilitar,
      eliminar con confirmación.
- [ ] Rutas de QR borradas: `/app/qr/*` (Enterprises) y `/admin/comercios/transferencia` ya no existen.
