## ItemStack utils
Methods:

- note: all materials here translates the color codes
- `createBasic(Material mat, String name)` - returns an ItemStack with color
- `createBasicWithLore(Material mat, String name, List<String> lore)` - returns an ItemStack with custom lore

## Console utils
Methods:

- `sendMessage(String message, boolean useColor)` - sends a message to the console & colors will be translated if the boolean is true
- `runCommand(String command)` - runs a command

## Color utils
Methods:

- `trans(String str)` - returns a string that converts the color codes to color

## Reflection utils
Methods:

- note: these methods are pretty simple they are just to make using reflection shorter
- `getPrivateMethod(Class<?> clazz, String methodName, Class<?>... parameters)`
- `getPrivateField(Class<?> clazz, String fieldName)`