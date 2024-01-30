to create a listener make a class that implements MListener, a registrationMethod is required you have LOAD & REQUEST. load auto registers it and request doesnt register it till its manually registered
```java
public class testListener implements MListener {
    @Override
    public RegistrationMethod registrationMethod() {
        return RegistrationMethod.LOAD;
    }

    @EventHandler
    private void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("hi");
    }
}
```
and to register it use `registerListener(MListener);` in the main class / enable method