# Local Environment

Although we strive to cover as much as we can with unit and integration tests alone, the nature of the Bungeecord/Spigot API (and Minecraft plugin dev in general) requires manual testing. For those situations, the recommended set up is:

1. A Bungeecord proxy server
2. A Spigot/Paper node server (or two if you wish to test cross-server functionality like chat and teleporting)

Please check [this page](https://www.spigotmc.org/wiki/bungeecord-installation/) on how to set up the above.

## Required Dependencies

Currently, the only required dependency is a MySQL database set up. We use it for data persistence (eg. player data) across all servers. In the future we may add support to switch it out for an SQLite file database.

## Config file

To install the plugin, either grab the [latest release](https://github.com/projectcitybuild/PCBridge/releases) JAR file, or build from source with your IDE of choice (we recommend IntelliJ).

* Put the JAR file in the `plugins` folder of the Bungeecord server and each Spigot server and run the server. 
  * It will fail the first time - but ignore this as it's due to the plugin not being able to run with the default generated `config.yml` file
* Open `config.yml` and change the MySQL database connection settings to point at your database (host, port, username and password).
