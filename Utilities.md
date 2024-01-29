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

- note: these are just to make using reflection much shorter, they also work with private stuff
- `getMethod(Class<?> clazz, String methodName, Class<?>... parameters)`
- `getConstructor(Class<?> clazz, Class<?>... parameters)`
- `getField(Class<?> clazz, String fieldName)`
- `getAnnotation(Class<?> clazz, Class<? extends Annotation> annotationClass)`