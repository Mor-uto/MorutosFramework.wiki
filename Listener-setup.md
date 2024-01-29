to create a listener make a class that implements MListener
```java
package net.moruto.testplugin;

import net.moruto.morutosframework.listener.MListener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerJoinEvent;

public class testListener implements MListener {
    @EventHandler
    private void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("hi");
    }
}
```
and to register it use `registerListener(MListener);` in the main class / enable method