# BCT | AutoMod

Bot de moderación y seguridad avanzada para Discord. Todos los comandos son **slash commands** (`/`). Archivo único: `bot.py` · Requiere `pip install discord.py`.

## Requisitos y arranque

```bash
pip install discord.py
export DISCORD_TOKEN="tu_token_aqui"
python bot.py
```

Variables de entorno opcionales: `BCT_DB_PATH` (ruta del archivo SQLite, por defecto `bct_automod.db`).

## Permisos

- **Owner/Admin**: dueño del servidor, administradores, o el rol admin configurado en `/config panel`.
- **Permiso nativo** (ej. `ban_members`, `moderate_members`): ese permiso de Discord *o* el rol de mod/admin configurado habilitan el comando — cualquiera de los dos alcanza.

## Comandos — resumen rápido

| Comando | Permiso | Qué hace |
|---|---|---|
| `/ban usuario razon?` | ban_members (o rol de mod/admin) | Cuando un usuario cometió una falta grave y no debe volver a entrar sin ser desbaneado manualmente. |
| `/kick usuario razon?` | kick_members (o rol de mod/admin) | Para expulsar a alguien del servidor sin banearlo — puede volver a unirse con una invitación nueva. |
| `/mute usuario minutos razon?` | moderate_members (o rol de mod/admin) | Para silenciar temporalmente a alguien (timeout nativo de Discord) sin sacarlo del servidor. |
| `/unmute usuario` | moderate_members (o rol de mod/admin) | Para levantar un timeout antes de que expire. |
| `/purge cantidad` | manage_messages (o rol de mod/admin) | Para limpiar mensajes recientes de un canal (spam, flood, contenido no deseado). |
| `/warn usuario razon?` | moderate_members (o rol de mod/admin) | Para registrar una advertencia formal sin aplicar ninguna sanción automática. |
| `/warns usuario` | moderate_members (o rol de mod/admin) | Para revisar el historial de advertencias de un usuario antes de decidir una sanción mayor. |
| `/clearwarns usuario` | moderate_members (o rol de mod/admin) | Para limpiar el historial de advertencias de un usuario (por ejemplo, tras un período sin inciden… |
| `/record usuarios canal total_mensajes razon` | Owner/Admin (admin_check) | Cuando el staff necesita evidencia de lo que escribe un usuario en un canal específico, por ejemp… |
| `/stoprecord usuario` | Owner/Admin (admin_check) | Para terminar antes de tiempo una grabación activa y generar el reporte con lo capturado hasta es… |
| `/verificacion estado` | Owner/Admin (admin_check) | Para activar o desactivar el sistema completo de verificación anti-bot. |
| `/config panel` | Owner/Admin (admin_check) | Punto de entrada principal para configurar el bot: módulos, links, antispam, logs, roles y verifi… |
| `/config resetear seccion` | Owner/Admin (admin_check) | Para volver una sección puntual (o todo) a los valores de fábrica, por ejemplo tras una mala conf… |
| `/whitelist agregar usuario` | Owner/Admin (admin_check) | Cuando un usuario necesita estar exento del automod (por ejemplo, un bot de utilidades o un moder… |
| `/whitelist quitar usuario` | Owner/Admin (admin_check) | Para sacar a alguien de la whitelist y que vuelva a estar sujeto al automod. |
| `/whitelist lista` | Owner/Admin (admin_check) | Para revisar quién está exento actualmente. |
| `/blacklist agregar palabra` | Owner/Admin (admin_check) | Para prohibir una palabra o frase específica en los mensajes del servidor. |
| `/blacklist quitar palabra` | Owner/Admin (admin_check) | Para permitir de nuevo una palabra previamente bloqueada. |
| `/blacklist lista` | Owner/Admin (admin_check) | Para ver todas las palabras bloqueadas actualmente. |
| `/blacklistuser agregar user_id motivo` | Owner/Admin (admin_check) | Cuando alguien debe quedar bloqueado de reingresar al servidor por ID, típicamente tras un intent… |
| `/blacklistuser quitar user_id` | Owner/Admin (admin_check) | Para permitir que un usuario vuelva a entrar al servidor. |
| `/blacklistuser lista` | Owner/Admin (admin_check) | Para revisar todos los IDs bloqueados y sus motivos. |
| `/joinflood activar estado` | Owner/Admin (admin_check) | Para prender o apagar este sistema. |
| `/joinflood configurar limite segundos accion` | Owner/Admin (admin_check) | Para definir el umbral: cuántos usuarios en cuántos segundos disparan la acción, y qué acción apl… |
| `/joinflood estado` | Owner/Admin (admin_check) | Para ver la configuración actual (activo/inactivo, límite, ventana, acción). |
| `/security enable estado` | Owner/Admin (admin_check) | Para activar o desactivar el Security Shield completo (anti-raid por niveles + sistema de riesgo). |
| `/security joinlimit nivel1 nivel2 nivel3 accion_nivel3 segundos?` | Owner/Admin (admin_check) | Para calibrar los 3 niveles de respuesta ante una oleada de ingresos. |
| `/security risk-threshold umbral accion decaimiento?` | Owner/Admin (admin_check) | Para definir a partir de qué puntaje de riesgo se considera a un usuario crítico y qué hacer con él. |
| `/security logs canal` | Owner/Admin (admin_check) | Para elegir a qué canal se mandan los eventos del Security Shield (alertas de raid, cambios de sc… |
| `/security lockdown-off` | manage_guild (o rol de mod/admin) | Para desactivar manualmente el modo lento (slowmode) que el bot activó automáticamente tras un ra… |
| `/security estado` | Owner/Admin (admin_check) | Para ver de un vistazo toda la configuración del Security Shield: si está activo, los 3 niveles d… |
| `/security risk-check usuario` | moderate_members (o rol de mod/admin) | Para revisar el puntaje de riesgo actual de un usuario puntual y su historial reciente antes de t… |
| `/security risk-reset usuario` | Owner/Admin (admin_check) | Para perdonar a un usuario y llevar su score de vuelta a 0 manualmente, por ejemplo tras confirma… |
| `/security risk-list` | moderate_members (o rol de mod/admin) | Para ver de un vistazo todos los usuarios sospechosos o de alto riesgo del servidor (score 31+),… |
| `/cuarentena enable estado` | Owner/Admin (admin_check) | Para activar o desactivar el modo cuarentena. |
| `/cuarentena logs canal` | moderate_members (o rol de mod/admin) | Para elegir a qué canal se mandan los eventos de cuarentena (usuario puesto en cuarentena, usuari… |
| `/cuarentena aprobar usuario` | moderate_members (o rol de mod/admin) | Cuando el staff revisó a un usuario en cuarentena y decide que es legítimo — le devuelve el acces… |
| `/cuarentena lista` | moderate_members (o rol de mod/admin) | Para ver todos los usuarios actualmente en cuarentena, pendientes de revisión. |
| `/notas agregar usuario contenido` | moderate_members (o rol de mod/admin) | Para dejar una observación sobre un usuario que quede visible para el resto del staff. |
| `/notas editar nota_id contenido` | moderate_members (o rol de mod/admin) | Para corregir o actualizar una nota ya existente. |
| `/notas eliminar nota_id` | moderate_members (o rol de mod/admin) | Para borrar una nota que ya no aplica o se cargó por error. |
| `/notas ver usuario` | moderate_members (o rol de mod/admin) | Para ver el historial completo de notas de un usuario antes de tomar una decisión. |
| `/help` | Cualquiera | Para ver la lista completa de comandos disponibles directamente desde Discord. |

## Índice

- [1. Moderación básica](#1-moderación-básica)
- [2. Grabación de mensajes](#2-grabación-de-mensajes)
- [3. Verificación anti-bot](#3-verificación-anti-bot)
- [4. Panel de configuración general](#4-panel-de-configuración-general)
- [5. Whitelist (usuarios ignorados por el automod)](#5-whitelist-usuarios-ignorados-por-el-automod)
- [6. Blacklist de palabras](#6-blacklist-de-palabras)
- [7. Blacklist de usuarios (por ID)](#7-blacklist-de-usuarios-por-id)
- [8. Anti-flood de uniones (sistema clásico)](#8-anti-flood-de-uniones-sistema-clásico)
- [9. Security Shield — configuración general y anti-raid por niveles](#9-security-shield-configuración-general-y-anti-raid-por-niveles)
- [10. Security Shield — sistema de riesgo por usuario](#10-security-shield-sistema-de-riesgo-por-usuario)
- [11. Cuarentena](#11-cuarentena)
- [12. Notas internas del staff](#12-notas-internas-del-staff)
- [13. Ayuda](#13-ayuda)

---

## 1. Moderación básica

Comandos de uso diario para sancionar y gestionar usuarios problemáticos. Requieren el permiso nativo de Discord correspondiente, o el rol de mod/admin configurado con /config panel.

### `/ban usuario razon?`

- **Permiso:** ban_members (o rol de mod/admin)
- **Cuándo usarlo:** Cuando un usuario cometió una falta grave y no debe volver a entrar sin ser desbaneado manualmente.
- **Cómo usarlo:** Elegí al usuario del menú de Discord. La razón es opcional (por defecto "No especificado") pero se recomienda siempre completarla. No podés banear a alguien con un rol igual o superior al tuyo.
- **Nota:** Envía confirmación en el canal y registra el evento en el canal de logs configurado.

### `/kick usuario razon?`

- **Permiso:** kick_members (o rol de mod/admin)
- **Cuándo usarlo:** Para expulsar a alguien del servidor sin banearlo — puede volver a unirse con una invitación nueva.
- **Cómo usarlo:** Igual que /ban: elegí usuario, opcionalmente razón. Respeta la jerarquía de roles.
- **Nota:** Se usa también internamente por el bot en blacklist, anti-raid y verificación anti-bot.

### `/mute usuario minutos razon?`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para silenciar temporalmente a alguien (timeout nativo de Discord) sin sacarlo del servidor.
- **Cómo usarlo:** Elegí usuario y duración en minutos (1 a 40320, es decir hasta 28 días, el máximo de Discord). Razón opcional.

### `/unmute usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para levantar un timeout antes de que expire.
- **Cómo usarlo:** Solo elegí al usuario.
- **Nota:** Si el usuario había sido silenciado por el sistema de verificación con un rol de cuarentena, este comando también le quita ese rol.

### `/purge cantidad`

- **Permiso:** manage_messages (o rol de mod/admin)
- **Cuándo usarlo:** Para limpiar mensajes recientes de un canal (spam, flood, contenido no deseado).
- **Cómo usarlo:** Indicá la cantidad a borrar, entre 1 y 100 mensajes.

### `/warn usuario razon?`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para registrar una advertencia formal sin aplicar ninguna sanción automática.
- **Cómo usarlo:** Elegí usuario y razón. Queda guardado en la base de datos del servidor.
- **Nota:** Es un historial distinto al de /notas: los warns son sanciones formales, las notas son observaciones libres del staff.

### `/warns usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para revisar el historial de advertencias de un usuario antes de decidir una sanción mayor.
- **Cómo usarlo:** Elegí al usuario a consultar.

### `/clearwarns usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para limpiar el historial de advertencias de un usuario (por ejemplo, tras un período sin incidentes).
- **Cómo usarlo:** Elegí al usuario.

[⬆ volver al índice](#índice)

---

## 2. Grabación de mensajes

Sistema para capturar en un reporte los mensajes de uno o más usuarios en un canal, útil para investigaciones de staff.

### `/record usuarios canal total_mensajes razon`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Cuando el staff necesita evidencia de lo que escribe un usuario en un canal específico, por ejemplo durante una investigación.
- **Cómo usarlo:** Elegí uno o más usuarios, el canal a monitorear, cuántos mensajes totales grabar por usuario, y el motivo de la grabación.
- **Nota:** La grabación se corta sola al llegar al límite de mensajes, o se puede parar manualmente con /stoprecord.

### `/stoprecord usuario`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para terminar antes de tiempo una grabación activa y generar el reporte con lo capturado hasta ese momento.
- **Cómo usarlo:** Elegí al usuario cuya grabación querés detener.

[⬆ volver al índice](#índice)

---

## 3. Verificación anti-bot

Sistema que revisa a los usuarios nuevos al unirse (antigüedad de cuenta, avatar, biografía) para detectar cuentas automatizadas.

### `/verificacion estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para activar o desactivar el sistema completo de verificación anti-bot.
- **Cómo usarlo:** Elegí Activar o Desactivar del menú.
- **Nota:** El resto del comportamiento (qué chequeos usar, umbral de antigüedad, acción a aplicar) se ajusta desde /config panel, sección Verificación.

[⬆ volver al índice](#índice)

---

## 4. Panel de configuración general

Panel visual con botones para ajustar todos los módulos del bot sin memorizar comandos, y utilidad para resetear secciones específicas a los valores de fábrica.

### `/config panel`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Punto de entrada principal para configurar el bot: módulos, links, antispam, logs, roles y verificación.
- **Cómo usarlo:** Ejecutalo y usá los botones interactivos que aparecen en el embed.
- **Nota:** Nota: el panel visual no incluye todavía botones para Security Shield / anti-raid / cuarentena — esas secciones se configuran por comandos de texto (ver más abajo).

### `/config resetear seccion`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para volver una sección puntual (o todo) a los valores de fábrica, por ejemplo tras una mala configuración.
- **Cómo usarlo:** Elegí la sección del menú: Módulos, Links, Anti-spam, Anti-flood de uniones, Logs, Roles, Verificación, Security Shield, Anti-raid, Sistema de riesgo, Cuarentena, o Todo.

[⬆ volver al índice](#índice)

---

## 5. Whitelist (usuarios ignorados por el automod)

Usuarios en esta lista quedan exentos de las reglas de automod (links, palabras prohibidas, antispam) — útil para bots propios o staff de confianza.

### `/whitelist agregar usuario`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Cuando un usuario necesita estar exento del automod (por ejemplo, un bot de utilidades o un moderador que comparte links seguido).
- **Cómo usarlo:** Elegí el usuario del servidor.

### `/whitelist quitar usuario`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para sacar a alguien de la whitelist y que vuelva a estar sujeto al automod.
- **Cómo usarlo:** Elegí el usuario.

### `/whitelist lista`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para revisar quién está exento actualmente.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 6. Blacklist de palabras

Lista de palabras prohibidas que el automod borra automáticamente si aparecen en un mensaje (requiere el módulo blacklist_enabled activo, configurable en /config panel).

### `/blacklist agregar palabra`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para prohibir una palabra o frase específica en los mensajes del servidor.
- **Cómo usarlo:** Escribí la palabra a bloquear.
- **Nota:** Distinto de /blacklistuser: esto bloquea palabras, no usuarios.

### `/blacklist quitar palabra`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para permitir de nuevo una palabra previamente bloqueada.
- **Cómo usarlo:** Escribí la palabra a desbloquear.

### `/blacklist lista`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para ver todas las palabras bloqueadas actualmente.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 7. Blacklist de usuarios (por ID)

Usuarios cuyo ID está en esta lista son kickeados automáticamente apenas intentan entrar al servidor, sin importar si crean una cuenta nueva con otro nombre (mientras el ID sea el mismo).

### `/blacklistuser agregar user_id motivo`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Cuando alguien debe quedar bloqueado de reingresar al servidor por ID, típicamente tras un intento de raid, ban evasion, o conducta grave.
- **Cómo usarlo:** Pegá el ID numérico del usuario (Discord: clic derecho sobre el usuario → Copiar ID, con el modo desarrollador activado) y escribí el motivo — es obligatorio, el comando lo rechaza si queda vacío.
- **Nota:** Si el usuario ya está en el servidor en el momento de agregarlo, se lo kickea al instante además de quedar bloqueado para el futuro.

### `/blacklistuser quitar user_id`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para permitir que un usuario vuelva a entrar al servidor.
- **Cómo usarlo:** Pegá el ID numérico del usuario.

### `/blacklistuser lista`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para revisar todos los IDs bloqueados y sus motivos.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 8. Anti-flood de uniones (sistema clásico)

Sistema simple de un solo umbral: si entran más de X usuarios en Y segundos, aplica kick o ban a los que superan el límite. Funciona de forma independiente al Security Shield — podés usar uno, el otro, o ambos.

### `/joinflood activar estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para prender o apagar este sistema.
- **Cómo usarlo:** Elegí Activar o Desactivar.

### `/joinflood configurar limite segundos accion`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para definir el umbral: cuántos usuarios en cuántos segundos disparan la acción, y qué acción aplicar.
- **Cómo usarlo:** Ejemplo: limite=5, segundos=10, accion=Kick → si entran más de 5 personas en 10 segundos, del 6to usuario en adelante se lo kickea automáticamente. Acción también puede ser Ban.

### `/joinflood estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para ver la configuración actual (activo/inactivo, límite, ventana, acción).
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 9. Security Shield — configuración general y anti-raid por niveles

Sistema avanzado de protección: anti-raid con 3 niveles de respuesta escalonada, sistema de puntuación de riesgo por usuario, y logs dedicados. Es un sistema aparte del anti-flood clásico, pensado para servidores más grandes o expuestos a ataques coordinados.

### `/security enable estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para activar o desactivar el Security Shield completo (anti-raid por niveles + sistema de riesgo).
- **Cómo usarlo:** Elegí Activar o Desactivar. Al activarlo, conviene seguir con /security joinlimit y /security risk-threshold para terminar de ajustarlo.
- **Nota:** El sistema de verificación anti-bot (/verificacion) y el anti-flood clásico (/joinflood) son independientes de esto y pueden convivir.

### `/security joinlimit nivel1 nivel2 nivel3 accion_nivel3 segundos?`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para calibrar los 3 niveles de respuesta ante una oleada de ingresos.
- **Cómo usarlo:** Los niveles deben ser crecientes (nivel1 < nivel2 < nivel3). Ejemplo: nivel1=5, nivel2=10, nivel3=20, accion_nivel3=Kick, segundos=10.
  - Nivel 1 (nivel1 usuarios): solo alerta al staff en el canal de logs, sin sanción.
  - Nivel 2 (nivel2 usuarios): activa modo protección — se suman puntos de riesgo a los que siguen entrando.
  - Nivel 3 (nivel3 usuarios): aplica la acción configurada (Kick, Ban temporal o Cuarentena) a todos los usuarios de la oleada, y activa modo lento (slowmode 30s) en todos los canales de texto como contención.
- **Nota:** La ventana de tiempo (segundos) es compartida por los 3 niveles.

### `/security risk-threshold umbral accion decaimiento?`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para definir a partir de qué puntaje de riesgo se considera a un usuario crítico y qué hacer con él.
- **Cómo usarlo:** umbral recomendado: 100. accion: Kick, Ban o Cuarentena. decaimiento: puntos que se restan por día sin incidentes nuevos (por defecto 5/día, para que el riesgo no quede pegado para siempre).
- **Nota:** Ver la sección de Sistema de riesgo más abajo para el detalle de cómo se acumulan los puntos.

### `/security logs canal`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para elegir a qué canal se mandan los eventos del Security Shield (alertas de raid, cambios de score de riesgo, acciones automáticas).
- **Cómo usarlo:** Elegí el canal de texto.
- **Nota:** Si no se configura, los logs caen al canal de logs general (/config panel).

### `/security lockdown-off`

- **Permiso:** manage_guild (o rol de mod/admin)
- **Cuándo usarlo:** Para desactivar manualmente el modo lento (slowmode) que el bot activó automáticamente tras un raid de Nivel 3, una vez que la situación está controlada.
- **Cómo usarlo:** Ejecutalo sin parámetros; recorre todos los canales de texto y quita el slowmode.

### `/security estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para ver de un vistazo toda la configuración del Security Shield: si está activo, los 3 niveles de raid, el umbral de riesgo, el estado de la cuarentena, y los últimos eventos de raid registrados.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 10. Security Shield — sistema de riesgo por usuario

Cada usuario acumula un puntaje interno según comportamientos sospechosos. 0-30: normal. 31-70: sospechoso. 71-99: alto riesgo. 100+ (configurable): dispara la acción automática. Los puntos decaen solos con el tiempo si no hay incidentes nuevos.

### `/security risk-check usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para revisar el puntaje de riesgo actual de un usuario puntual y su historial reciente antes de tomar una decisión.
- **Cómo usarlo:** Elegí al usuario. Muestra el score, el nivel (normal/sospechoso/alto riesgo/crítico), si está en cuarentena, y los últimos 5 eventos que sumaron puntos.
- **Nota:** Puntos típicos: cuenta muy reciente +20, entrar y salir repetidamente +30, quedar atrapado en un join-flood +50, estar en la blacklist de usuarios +999 (riesgo máximo directo).

### `/security risk-reset usuario`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para perdonar a un usuario y llevar su score de vuelta a 0 manualmente, por ejemplo tras confirmar que no era una amenaza real.
- **Cómo usarlo:** Elegí al usuario.

### `/security risk-list`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para ver de un vistazo todos los usuarios sospechosos o de alto riesgo del servidor (score 31+), ordenados de mayor a menor.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 11. Cuarentena

Modo de aislamiento para usuarios sospechosos: se les asigna un rol que les impide escribir en los canales normales, reciben un mensaje privado explicando la situación, y quedan a la espera de que el staff los revise y apruebe.

### `/cuarentena enable estado`

- **Permiso:** Owner/Admin (admin_check)
- **Cuándo usarlo:** Para activar o desactivar el modo cuarentena.
- **Cómo usarlo:** Elegí Activar o Desactivar. La primera vez que se activa, el bot crea automáticamente el rol "🟡 En revisión" y le quita el permiso de enviar mensajes en todos los canales de texto donde pueda editar permisos.
- **Nota:** Si se activa el Security Shield con cuarentena activa, los usuarios que lleguen a score 31+ pueden quedar en cuarentena preventiva antes de llegar al umbral crítico, según la configuración de riesgo.

### `/cuarentena logs canal`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para elegir a qué canal se mandan los eventos de cuarentena (usuario puesto en cuarentena, usuario aprobado).
- **Cómo usarlo:** Elegí el canal de texto.
- **Nota:** Si no se configura, cae al canal de logs de seguridad, y si tampoco hay uno, al canal de logs general.

### `/cuarentena aprobar usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Cuando el staff revisó a un usuario en cuarentena y decide que es legítimo — le devuelve el acceso normal.
- **Cómo usarlo:** Elegí al usuario. Se le quita el rol de cuarentena, se reinicia su score de riesgo a 0, y recibe un DM de aprobación.

### `/cuarentena lista`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para ver todos los usuarios actualmente en cuarentena, pendientes de revisión.
- **Cómo usarlo:** Ejecutalo sin parámetros.

[⬆ volver al índice](#índice)

---

## 12. Notas internas del staff

Historial de observaciones libres sobre un usuario, escritas por el staff — distinto de los warns formales. Útil para dejar contexto tipo "advertido por spam", "revisado por staff", etc.

### `/notas agregar usuario contenido`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para dejar una observación sobre un usuario que quede visible para el resto del staff.
- **Cómo usarlo:** Elegí al usuario y escribí el contenido de la nota.
- **Nota:** Cada nota queda con un ID numérico único, autor y fecha.

### `/notas editar nota_id contenido`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para corregir o actualizar una nota ya existente.
- **Cómo usarlo:** Necesitás el ID de la nota (se ve con /notas ver) y el nuevo contenido.

### `/notas eliminar nota_id`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para borrar una nota que ya no aplica o se cargó por error.
- **Cómo usarlo:** Necesitás el ID de la nota.

### `/notas ver usuario`

- **Permiso:** moderate_members (o rol de mod/admin)
- **Cuándo usarlo:** Para ver el historial completo de notas de un usuario antes de tomar una decisión.
- **Cómo usarlo:** Elegí al usuario.

[⬆ volver al índice](#índice)

---

## 13. Ayuda

### `/help`

- **Permiso:** Cualquiera
- **Cuándo usarlo:** Para ver la lista completa de comandos disponibles directamente desde Discord.
- **Cómo usarlo:** Ejecutalo sin parámetros. Se genera dinámicamente a partir de los comandos realmente registrados en el bot.

[⬆ volver al índice](#índice)

---

