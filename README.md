# KittyMod

Bot de moderación avanzado para Discord, contenido en un único archivo (`bot.py`). Multi-servidor, con configuración independiente por guild guardada en SQLite.

## Requisitos

- Python 3.10 o superior
- Una aplicación de Discord con bot creada en el [Developer Portal](https://discord.com/developers/applications)

## Instalación

```bash
pip install -r requirements.txt
```

## Configuración del bot en el Developer Portal

Antes de correrlo, en la sección **Bot** de tu aplicación activá estos **Privileged Gateway Intents**:

- `SERVER MEMBERS INTENT`
- `MESSAGE CONTENT INTENT`

Sin `MESSAGE CONTENT INTENT` el automod (links, blacklist, spam) no puede leer el contenido de los mensajes.

## Token

Definí el token como variable de entorno antes de ejecutar:

```bash
export DISCORD_TOKEN="tu_token_aquí"      # Linux / macOS
set DISCORD_TOKEN=tu_token_aquí           # Windows (cmd)
$env:DISCORD_TOKEN="tu_token_aquí"        # Windows (PowerShell)
```

Alternativa: reemplazar directamente `PON_TU_TOKEN_AQUI` en la constante `TOKEN` dentro de `bot.py` (no recomendado si vas a subir el código a un repo público).

## Ejecutar

```bash
python bot.py
```

La base de datos SQLite (`bct_automod.db`) se crea automáticamente en el mismo directorio la primera vez que corre. La ruta se puede cambiar con la variable de entorno `BCT_DB_PATH`.

## Permisos del bot en Discord

Al invitarlo (el link se envía automáticamente al entrar a un servidor), asegurate de que tenga al menos:

- Ban members
- Kick members
- Moderate members (para timeout/mute)
- Manage messages (para purge y borrado de automod)
- Send messages / Embed links
- Read message history

## Comandos

### Moderación
| Comando | Descripción |
|---|---|
| `/ban` | Banea a un usuario |
| `/kick` | Expulsa a un usuario |
| `/mute` | Silencia (timeout nativo) por X minutos |
| `/unmute` | Quita el timeout |
| `/purge` | Elimina hasta 100 mensajes del canal |
| `/warn` | Aplica una advertencia acumulativa |
| `/warns` | Muestra las advertencias de un usuario |
| `/clearwarns` | Limpia las advertencias de un usuario |

### Configuración (owner / administradores)
| Comando | Descripción |
|---|---|
| `/config panel` | Abre el panel visual de configuración (botones y selects) |
| `/config resetear` | Restablece una sección puntual (o todo) a valores de fábrica |
| `/whitelist agregar\|quitar\|lista` | Usuarios ignorados por el automod |
| `/blacklist agregar\|quitar\|lista` | Palabras prohibidas |
| `/help` | Lista dinámica de todos los comandos disponibles |

#### Panel visual (`/config panel`)

Un solo embed con botones de navegación:

- 🧩 **Módulos** — botones on/off para Automod, Links, Antispam y Blacklist
- 🔗 **Links** — select para elegir la acción ante un enlace (`delete`/`mute`/`kick`/`ban`)
- 🌊 **Antispam** — selects de límite de mensajes, ventana de tiempo y acción
- 📋 **Logs** — selector nativo de canal (o botón para quitarlo)
- 👑 **Roles** — selectores nativos de rol para Moderador y Administrador
- ♻️ **Restablecer** — reset rápido por sección o reset total (con confirmación)
- ✖️ **Cerrar** — cierra el panel

Cada sección tiene su propio botón "♻️ Restablecer sección" para volver esa parte a los valores de fábrica sin afectar el resto. El panel es ephemeral (solo lo ve quien lo abrió) y requiere permisos de administrador para interactuar con cualquier botón o select.

## Permisos por rol

Los comandos de moderación aceptan **cualquiera** de estos criterios:
- Permiso nativo de Discord correspondiente (ej. `Ban Members` para `/ban`)
- Ser administrador del servidor
- Tener el rol configurado con `/config roles` (moderador o administrador)

Los comandos de `/config`, `/whitelist` y `/blacklist` requieren ser **owner del servidor**, **administrador**, o tener el **rol de administrador** configurado.

## Estructura interna del archivo

`bot.py` está organizado en secciones comentadas:

1. Configuración inicial
2. Base de datos (SQLite)
3. Utilidades (embeds, checks de permisos, tracker de spam)
4. Clase del bot
5. Eventos (`on_ready`, `on_guild_join`, `on_message`, manejo de errores)
6. Comandos de moderación
7. Comandos de configuración
8. Automoderación
9. Punto de entrada

## Notas

- El `mute` usa el timeout nativo de Discord, con un máximo de 28 días (40320 minutos).
- El anti-spam se rastrea en memoria (no persiste si el bot se reinicia), por eso conviene mantener el proceso corriendo con un gestor como `pm2`, `systemd` o `screen`/`tmux`.
- La configuración de cada servidor es independiente y se guarda en la base SQLite; no hace falta reiniciar el bot para que los cambios de `/config` tomen efecto.
