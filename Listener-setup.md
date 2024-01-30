to create a listener make a class that implements MListener
```java
public class testListener implements MListener {
    @EventHandler
    private void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("hi");
    }
}
```
and to register it use `registerListener(MListener);` in the main class / enable method