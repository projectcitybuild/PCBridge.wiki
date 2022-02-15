# Local Environment

Although we strive to cover as much as we can with unit and integration tests alone, the nature of the Bungeecord/Spigot API (and Minecraft plugin dev in general) requires manual testing. For those situations, the recommended set up is:

1. A Bungeecord proxy server
2. A Spigot/Paper node server (or two if you wish to test cross-server functionality like chat and teleporting)

Please check [this page](https://www.spigotmc.org/wiki/bungeecord-installation/) on how to set up the above.

## Required Dependencies

### Database

A MySQL database must be set up. We use it for data persistence (eg. player data) across all servers. 
_However, in the future we may add support to switch it out for an SQLite file database_

### Permissions plugin

Currently, we require the [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) plugin to be installed on the server. Place its JAR file inside the `plugin` folder of the Bungeecord server and each Spigot server.

## Config file

To install the plugin, either grab the [latest release](https://github.com/projectcitybuild/PCBridge/releases) JAR file, or build from source with your IDE of choice (we recommend IntelliJ).

* Put the JAR file in the `plugins` folder of the Bungeecord server and each Spigot server and run the server. 
  * It will fail the first time - but ignore this as it's due to the plugin not being able to run with the default generated `config.yml` file
* Open `config.yml` and change the MySQL database connection settings to point at your database (host, port, username and password).
* Each Spigot/Paper server must have a unique identifier, so be sure to update `spigot.server_name` on each (non proxy) server
* If you do not wish to set up Redis for caching, see the next below section

## Optional Dependencies

### Cache

In production we use [Redis](https://redis.io/) for sharing cached data between all servers due to its blazing fast performance. 
It does require some set up however, so for local dev we can use flat files instead. It's much less efficient, but adequate if you don't want to go through the hassle of installing Redis.

By default the plugin will use flat files. Make sure that the value of `shared_cache.flatfile.relative_path` in `config.yml` points to the same location in every Spigot/Paper server, or else data will not be synchronised.

If you wish to use Redis, add your Redis connection details to the `redis` section inside `config.yml`

### PCB API

PCBridge uses the [Project City Build](https://projectcitybuild.com/) public API to fetch/send player ban data and synchronise ranks, but unfortunately it requires an access token to use.

If you don't have this token (which you unlikely will outside of the production environment), you can disable the API via `config.yml`. By default it's disabled.

```
api:
   enabled: false
   ...
```

### Dynmap integration

If PCBridge detects [dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/) in the Spigot/Paper server's plugin folder, it will attempt to enable support for drawing warp markers on the map. It's 100% optional and will simply disable the integration if it cannot successfully connect.