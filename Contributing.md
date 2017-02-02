For those interested in contributing, this section will explain the internal design of PCBridge. A basic understanding of Java is assumed.

---
PCBridge is split up into several packages:

* **Commands** - logic that reacts to in-game text commands (eg. /ban)
* **Listeners** - logic that reacts to in-game events (eg. when a player connects to the server)
* **Tasks** - re-usable pieces of logic that can be used in asynchronous chains
* **Schema** - class representations of database tables
* **Models** - data-objects (eg. a single player ban)
* **Utilities** - PCBridge framework logic and helpers