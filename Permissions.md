## Parent Permissions
These are bundled permissions that grant a bunch of standard permissions for most use cases. Generally, these three parent permissions are the main ones needed.

| Permission | Description | Permissions granted  |
|------------|-------------|----------------------|
| `pcbridge.player` | Basic player permissions | `pcbridge.sync.login`<br>`pcbridge.chat`<br>`pcbridge.hub.use`<br>`pcbridge.warp.use`<br>`pcbridge.tpa`<br>`pcbridge.chat.ignore` |
| `pcbridge.staff` | Staff permissions, moderation access | `pcbridge.ban.*`<br>`pcbridge.warp.create` |
| `pcbridge.admin` | Admin permissions, grants all permissions | `pcbridge.*`  |

## Permissions
These are individual permissions that can be given to fine tune what players are able to do.

| Permission | Description |
|------------|-------------|
| `pcbridge.*` |  |
| `pcbridge.ban.*` |  |
| `pcbridge.sync.login` | Allows use of the /sync command to facilitate linking a PCB and Minecraft account |
| `pcbridge.chat.ignore` |  |
| `pcbridge.chat.reply` |  |
| `pcbridge.chat.whisper` |  |
| `pcbridge.hub` |  |
| `pcbridge.hub.use` |  |
| `pcbridge.hub.set` |  |
| `pcbridge.tp.back` |  |
| `pcbridge.tp.toggle` |  |
| `pcbridge.tp.use` |  |
| `pcbridge.tp.here` |  |
| `pcbridge.tpo.use` |  |
| `pcbridge.tpo.here` |  |
| `pcbridge.warp` |  |
| `pcbridge.warp.use` |  |
| `pcbridge.warp.create` |  |


## Deprecated Permissions
These permissions are no longer in use.

| Permission | Description |
|------------|-------------|
| `pcbridge.maintenance` | Enabled maintenance mode for the server, blocks access for non-staff to join the server. |
| `pcbridge.chat.swearblock` |  |