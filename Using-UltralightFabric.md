# Using UltralightFabric
## Creating Guis
Simply create a folder in your mod's resources folder called `ultralight`. Inside is your root webpage directory. Just like a normal webpage, ULF looks for an index.html.

## Displaying Guis
Your root directory can be accessed with a Page with the name of your mod id.
```java
MinecraftClient.getInstance().setScreen(new UltralightScreen(Page.of("modid")));
```

## Adding JS context
It's obvious that you may want to access properties from your mod inside your GUIs and that is easy!
```java
UltralightJsContext.SetupContextCallback.EVENT.register((context, globalObject, databind) -> {
    globalObject.setProperty(
        "jsvariablename",
        databind.getConversionUtils().toJavascript(new MyJsBinding()),
        0
    )
});
```
