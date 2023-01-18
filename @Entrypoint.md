## Basics

The `@Entrypoint` annotation can be put on methods and will run those methods as if they where an entrypoint to your mod. Methods annotated with `@Entrypoint` must be `public`, `static` and must return `void`.

```java
public class MyEntrypoint {
    @Entrypoint
    public static void onInitialize() {
        System.out.println("Hello, Annotate World!");
    }
}
```

## @Environment

The `@Entrypoint` annotation can be used alongside the `@Environment` annotation you already know and love to give you server and client only entrypoints. The environment annotation can be either on the method itself or the containing class.
```java
public class MyEntrypoint {
    @Entrypoint
    @Environment(EnvType.CLIENT)
    public static void onInitialize() {
        // ...
    }
}
```
Note that the method can be in any class and named anything, as long as that class is a part of one of the packages specified in your `fabric.mod.json` file. You can also have as many entrypoints as you like, they will all run. You can control the order they run using `AnnotateLoadStage` and `priority`.

## AnnotateLoadStage

What about preLaunch entrypoints? Well, the `@Entrypoint` annotation has a `stage` parameter which allows you to change when your entrypoint executes. By default `stage` is set to `AnnotateLoadStage.INIT`.

```java
@Entrypoint(stage = AnnotateLoadStage.PRELAUNCH)
public static void onPreLaunch() {
    // ...
}
```

In addition to the two entrypoints normally available in fabric ('main' is `INIT` and 'preLaunch' is `PRELAUNCH`), Annotate provides two more additional entrypoints `PREINIT` and `POSTINIT`. Preinit runs just before all other mods init methods, this include the fabric loaders 'main' entrypoint, even if those other mods doesn't use Annotate. Likewise, postinit runs after all the init methods have already been called. These additional entrypoints are specified in the same way as the prelaunch entrypoint above.

## Priority

The `@Entrypoint` has another parameter `priority`. Priority controls when an entrypoint runs relative to other entrypoints in the same load stage. **Entrypoints with a higher priority run first**.