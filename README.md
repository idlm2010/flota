# FlotaControl — Guía del proyecto

Actualizada el 28/12/2026, tras pasar a cuentas de Firebase y datos por usuario.

## Qué es
Aplicación web para gestionar una flota privada de vehículos. Un único `flota.html` (HTML + JS sin frameworks) en GitHub Pages, con Firebase Authentication y Realtime Database (plan Spark, gratuito). Funciona en PC y móvil.

- App: https://idlm2010.github.io/flota/flota.html
- Repositorio: https://github.com/idlm2010/flota (rama `main`)
- Consola: https://console.firebase.google.com/project/flotacontrol-20fd9
- Base de datos: https://flotacontrol-20fd9-default-rtdb.europe-west1.firebasedatabase.app

**Antes de cambiar nada, partir siempre del `flota.html` de GitHub**, no de una copia guardada en el proyecto. Una copia atrasada ya provocó que desaparecieran "Documentos" y el historial de seguros.

## Acceso y seguridad
- Entrada con **email y contraseña** (Firebase Authentication, mínimo 6 caracteres). El acceso anónimo ya no se usa y debe estar deshabilitado.
- Recuperación de contraseña por correo (pestaña "Recuperar"; puede caer en spam).
- Alta de usuarios solo con código de invitación (6 caracteres, 7 días). Una cuenta de Authentication sin ficha en `v2/users` no puede ver nada.
- Administrador: `role: "admin"` en su ficha (usuario idlm2010).
- La configuración de Firebase (`FIREBASE_CONFIG`) va en el HTML y es pública; la protección son las reglas.
- Reglas: ver `claude/reglas.json` en el proyecto. Si se cambian en la consola, actualizar también esa copia.

| Quién | Puede |
|---|---|
| Propietario | Todo sobre su vehículo, incluido compartir y eliminar |
| Compartido "editar" | Datos del vehículo, registros, venta y documentos. No elimina ni comparte |
| Compartido "ver" | Solo consultar |
| Administrador | Usuarios, invitaciones y accesos. No ve vehículos ajenos en la app |

## Estructura de datos (`/v2`)
```
users/{uidFirebase}     id, username, nombre, email, role, fechaAlta, invite?
directory/{idApp}       id, username, nombre   (para compartir)
vehicles/{vid}          datos del vehículo (sin la lista de compartidos)
acl/{vid}               owner: idApp, users: { idApp: {username, modo: ver|editar} }
access/{idApp}/{vid}    true   (índice de vehículos de cada usuario)
invitations/{code}      code, createdBy, createdAt, expiresAt, expiresMs, usedBy, usedAt
logs/{clave}            userId, username, ts, action
docsMeta/{vid}/{doc}    id, descripcion, username, ts, size, type
docsData/{vid}/{doc}    c0, c1…  contenido en base64 troceado
```
`idApp` es el identificador propio de la app; en usuarios antiguos no coincide con el UID de Firebase.

En memoria la app usa `DB.users`, `DB.vehicles` (con `shares`), `DB.invitations` y `DB.logs`. `aRutas()` lo traduce a las rutas de arriba y `saveDB()` envía con `PATCH` solo lo que cambia. Si falla, deshace el cambio y avisa.

### Vehículo
- Datos: `id, userId, tipo, marca, modelo, matricula, motor, potencia, revisionKm, presionDel, presionTras`
- Compra y venta: `fechaCompra, kmCompra, importeCompra, vendedor, notasCompra, vendido, fechaVenta, kmVenta, comprador, notasVenta`
- `seguro` (vigente) y `seguros[]`: `id, compania, poliza, vencimiento, importe, descripcion`
- `neumaticos[]`: `id, pos, fecha, lugar, km, descripcion, kmEsperados, importe`
  - `pos`: `del2, delD, delI, tras2, trasI, trasD, rep`
  - Los campos `neuDel*` y `neuTras*` son antiguos; solo se leen si no hay historial
- `talleres[]`: `id, fecha, taller, km, importe, descripcion, items[{id, concepto, cantidad, importe}]`
- `itvs[]`: `id, fecha, vencimiento, km, importe, lugar, observaciones`
- `historial[]`: `id, fecha, km, nota`
- `viajes[]`: `id, fecha, destino, descripcion, kmSalida, km, notas, urls[]`

## Criterio de diseño
Es para consultar de forma sencilla: se ve solo lo vigente o lo último, y el historial se abre si se quiere. Evitar listas generales largas.

## Funcionalidades
- **Panel:** una tarjeta por vehículo con lo más urgente o "Todo al día". "Vendidos" solo aparece si hay alguno.
- **Ficha:** resumen de estado y secciones plegadas (Taller, ITV, Seguro, Neumáticos, Anotaciones, Viajes, Documentos, Datos, Compartido).
- **Móvil:** cada registro de un historial es una tarjeta con "Ver detalle". El botón "atrás" navega dentro de la app.
- **Neumáticos:** montados y anteriores, con km que duraron. Al crear uno se puede copiar a Taller. Solo suma el gasto de Taller. La presión es un dato del vehículo.
- **Documentos:** fotos (reducidas a 2000 px) y PDF, máximo 20 MB.
- **Buscar en taller:** por concepto en el detalle de las facturas, en todos los vehículos visibles o solo en los marcados.

### Cálculos
- Últimos km: el registro más reciente (ITV, taller, anotaciones, viajes, neumáticos).
- Km/año: media ponderada por tramos, con más peso los recientes, desde la compra.
- Próximo taller: `max(kmCompra, km del último taller) + revisionKm`.
- ITV y seguro: según vencimiento (rojo menos de 30 días, naranja menos de 90).
- Neumáticos: porcentaje sobre los km del fabricante; el más gastado, sin contar el repuesto.

## Publicar cambios
1. Subir `flota.html` a `main`; GitHub Pages tarda 1-2 minutos.
2. Recargar la app en todos los dispositivos.

## Copias de seguridad
No hay copias automáticas en el plan gratuito. Exportar a mano: Realtime Database → Datos → ⋮ → Exportar JSON (por ejemplo, una vez al mes). Guardar en privado; nunca en el repositorio.

## Pendiente de la migración
- [ ] Confirmar que el acceso Anónimo está deshabilitado.
- [ ] Confirmar que los otros dos usuarios han puesto contraseña y ven sus vehículos.
- [ ] Pasados unos días, borrar `db`, `docsData`, `docsMeta`, `users` y `vehicles` de la raíz (dejar `v2`). Contienen contraseñas cifradas antiguas.

## Deuda técnica

### Prioridad alta
1. **Texto de usuario sin escapar en el HTML.** Muchos campos (marca, modelo, notas, conceptos, formularios, nombres de usuario) se insertan tal cual. Alguien con acceso de edición, o un invitado registrado, podría colar código que se ejecute en la sesión de otro, incluido el administrador.
2. **Sin copias automáticas.**

### Prioridad media
3. Dos personas editando el mismo vehículo a la vez: gana el último que guarda.
4. Los datos no se refrescan solos; hay que recargar.
5. Las reglas y la migración se probaron con un simulador (`targaryen`), no con el emulador oficial. No hay pruebas en el repositorio ni copia de las reglas en él.
6. Documentos en base64 dentro de la base de datos: consumen la cuota gratuita (1 GB almacenado, 10 GB de descarga al mes). Revisar "Uso" de vez en cuando.
7. No se puede eliminar un usuario ni cambiar su email desde la app.

### Prioridad baja
8. El registro de accesos crece sin límite en la base (antes se recortaba a 500).
9. La copia de un neumático en Taller no se actualiza ni se borra con el original.
10. Los nombres de usuario pueden repetirse.
11. Si falla el borrado de documentos al eliminar un vehículo, quedan huérfanos. Las reglas dejan que cualquier usuario dado de alta borre documentos huérfanos.
12. Todo en un solo archivo de unas 2.200 líneas.
