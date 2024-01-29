to make a custom menu/gui make a class extending Menu
developer note: a listener for the menus is only registered if theres any menus
```java
public class menuTest extends Menu {
    MenuHolder holder = new MenuHolder(somePlayerHere);

    public menuTest() {
        super(holder, "Name here", 27);
    }

    @Override
    public void handleMenu(InventoryClickEvent event) {
        
    }

    @Override
    public void setMenuItems() {

    }
}
```
credit to @KodySimpsions on youtube cuz i took a bit of code

## Super methods
- `open()` - opens the menu
- `close()` - closes the menu
- `getInventory()` - get the inventory instance
- `setFillerGlass()` - set all of the empty slots to gray stained glass pane
- `getName()` - get the inventory name
- `getSize()` - get the inventory size