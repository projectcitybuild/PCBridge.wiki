<!--

For those interested in contributing, this section will explain the internal design of PCBridge. A basic understanding of Java is assumed.

---
PCBridge is split up into several packages:

* [Commands](#creating-commands) - logic that reacts to in-game text commands (eg. /ban)
* [Listeners](#creating-listeners) - logic that reacts to in-game events (eg. when a player connects to the server)
* **Tasks** - re-usable pieces of logic that can be used in asynchronous chains (eg. looking up a player name's UUID)
* **Schema** - class representations of database tables
* **Models** - data-objects - in other words, classes that just hold data or mutate that data (eg. a single player ban)
* **Utilities** - PCBridge framework logic and helpers

# Creating commands
Each command is its own self-contained class that holds properties about it and the logic that runs when invoked.
Here's an example command that will print out "Hello!" to the user when they type /hello.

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
            return "pcbridge.hello";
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

The command must also be registered during boot in _PCBridge.java_'s onEnable().

    _commandManager = new CommandManager(..., ..., new AbstractCommand[] {
        new CommandHello(),
    });

### Breaking down a command
* GetName() - the text used to invoke this command in-game (without the forward slash)
* GetDescription() - the description shown about the command in /help
* GetPermission() - the permission node the player must have to invoke the command
* GetUsage() - the help text shown to the player if they use the command incorrectly
* OnExecute() - the logic that executes when the command is invoked

OnExecute() must either return TRUE or FALSE. If you return FALSE, the player will be shown the text in GetUsage(). In other words, the boolean returned represents whether the command was correctly used.

### Tab completion
Commands also support tab completion. You can specify the logic inside the OnTabComplete() method like so:

    @Override
    public List<String> OnTabComplete(CommandArgs args)
    {
        return "Test!";
    }
The above will return the word Test! when the player presses [Tab] after /hello.

### Registration caveat
PCBridge uses reflection to automatically register commands without having to type it again in resources/plugin.yml. However, **if another plugin registers the same command name, you will need to write it in resources/plugin.yml** to ensure PCBridge takes priority. An example of this can be seen where we override Essential's /ban, /unban and /mute by typing it in resources/plugin.yml.

### Under the hood
All commands are handled by utils/**CommandManager.java**. Every command registered @ boot time is stored in a dictionary, where the command name is the key. When Bukkit informs PCBridge that one of our commands has been invoked, we search the dictionary for the corresponding command and then invoke it.

## Command prompts
Command prompts are messages that prompt the user for a response (via command), within a time period. For example:
_Type /next to view the next page_

The prompt stores data which the /next command can then retrieve. If the user does not type /next within a certain time period, the prompt will automatically delete itself.

### Creating a prompt
Every command class that extends _AbstractCommand_ has access to the GetPromptManager() method. This will return an instance of _CommandPromptManager_ which can be used to either create a new prompt, or find an existing prompt.

Here is an example from CommandCheckBans.java

    // create a prompt so the user can use /showbans
    GetPromptManager().Register("CHECKBAN", args.GetSender())
                      .SetData("BANS", bans);

And then here is CommandShowBans.java retrieving the prompt.

    CommandPrompt prompt = GetPromptManager().GetPrompt("CHECKBAN", args.GetSender());
    if(prompt != null)
    {
        List<PlayerBan> bans = (List<PlayerBan>) prompt.GetData("BANS");
        DisplayBans(bans, args);
				
        GetPromptManager().DestroyPrompt("CHECKBAN", args.GetSender());
        return true;
    }

# Creating listeners
Creating a listener is similar to creating a command. Each event is a self-contained class (however, multiple classes can listen to the same event if you desire).

Here's a listener that says Hello! to the player when they join the server:

listeners/**OnPlayerJoinEvent.java**

    public final class OnPlayerJoinEvent extends AbstractListener
    {
        @EventHandler(priority = EventPriority.MONITOR)
        public void OnPlayerJoin(PlayerJoinEvent event)
        {
            event.getPlayer().sendMessage("Hello!");
        }
    }

Register the listener in PCBridge, but under the listener manager this time:

    _listenerManager = new ListenerManager(..., new AbstractListener[] {
        new OnPlayerJoinEvent(),
    });

-->