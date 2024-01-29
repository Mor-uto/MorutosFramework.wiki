in your main class make the class extend MorutosPlugin and implement the methods

code example...
```java
public final class TestPlugin extends MorutosPlugin {
    @Override
    public void enable() {

    }

    @Override
    public void disable() {

    }

    @Override
    public String getPrefix() {
        return "&7[&2Test&aPlugin&7]&r";
    }
}
```
## Super methods
- `registerCommand(MCommand)` - used to register a command
- `registerListener(MListener)` - used to reigster a listener
- `getInstance()` - static method to obtain the plugin instance
- `getListenersManager()` - get the listeners manager
- `getMenusManager()` - get the menus manager
- `getCommandsManager()` - get the commands manager