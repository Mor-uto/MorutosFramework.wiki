in your main class make the class extend MorutosPlugin and implement the methods

code example...
```java
package net.moruto.testplugin;

import net.moruto.morutosframework.plugin.MorutosPlugin;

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