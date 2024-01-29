make a class extending MCommand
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

    }
}

```