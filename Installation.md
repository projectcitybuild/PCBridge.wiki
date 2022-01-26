## Prerequisites
* Minecraft server running Spigot (Or a fork of Spigot, Paper is recommended). Bungeecord is also supported.
* MySQL/MariaDB server
* Luckperms (installed on all backend nodes and on the bungeecord proxy if in use)

## Install the plugin
1. Put `pcbridge-VERSION.jar` in the servers' `plugins` folder and restart your server (This will generate a folder labelled `PCBridge` with a config.yml files)
2. Edit the config with your preferred text editor.
3. Update the `config.yml` with the required values (API key, base URL, MySQL connection details, groups and server name (if using Bungeecord)) and then restart your server.