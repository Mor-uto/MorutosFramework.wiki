make a class extending MCommand, note: this registers automatically without the need to put it in plugin.yml
```java
package net.moruto.testplugin;

import net.moruto.morutosframework.command.MCommand;
import org.bukkit.command.CommandSender;

public class testCommand extends MCommand {
    public testCommand() {
        super("testCommand");
    }

    @Override
    public void execute(CommandSender commandSender, String[] strings) {
        //code here :)
    }
}

```
to register use `registerCommand(MCommand);` in the main class

### Additionally
theres a few extra methods to use
```
setDescription(String);
setPermission(Permission);
setUsage(String);
```
etc...