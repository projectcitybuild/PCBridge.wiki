For those interested in contributing, this section will explain the internal design of PCBridge. A basic understanding of Java is assumed.

---
PCBridge is split up into several packages:

* **Commands** - logic that reacts to in-game text commands (eg. /ban)
* **Listeners** - logic that reacts to in-game events (eg. when a player connects to the server)
* **Tasks** - re-usable pieces of logic that can be used in asynchronous chains
* **Schema** - class representations of database tables
* **Models** - data-objects (eg. a single player ban)
* **Utilities** - PCBridge framework logic and helpers

Creating commands
---
Each command is its own self-contained class that defines its properties and the logic to run when invoked.
Here's an example command that will print out "Hello World!" to the user when they type /hello.

commands/**CommandHello.java**

    public class CommandHello extends AbstractCommand {

        @Override
        public String GetName() 
        {
            return "hello";
        }
	
        @Override
        public String GetDescription() 
        {
            return "Says hello to the player";
        }

        @Override
        public String GetPermission() 
        {
            return "pcbridge.ban.mute";
        }

        @Override
        public String GetUsage()
        {
            return "/hello";
        }

        @Override
        public boolean OnExecute(CommandArgs args) 
        {
            args.GetSender().sendMessage("Hello!");
            return true;
        }
    }

The command must also be registered during boot in _PCBridge.java_.
    _commandManager = new CommandManager(..., ..., new AbstractCommand[] {
        new CommandHello(),
    });

All commands are handled by _CommandManager_ (utls/commands/CommandManager.java).

### Breaking down a command
* GetName() - the text used to invoke this command in text (without the forward slash)
* GetDescription() - the description shown about the command in /help
* GetPermission() - the permission node the player must have to invoke the command
* GetUsage() - the text shown to the player if they use the command incorrectly
* OnExecute() - the logic that executes when the command is invoked

OnExecute() must either return TRUE or FALSE. If you return FALSE, the player will be shown the text in GetUsage(). In other words, the boolean returned represents whether the command was correctly used.