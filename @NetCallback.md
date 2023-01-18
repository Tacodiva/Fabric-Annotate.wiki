## Basics

The `@NetCallback` annotation can be used to easily send events and data between the client and server. The Annotation itself is put on a method which can be invoked on the other side of the network using `NetworkCallbacks.execute`. Net callbacks are either 'serverbound', meaning they are executed on the server, or 'clientbound' meaning they are executed on the client. This is specified through the `value` parameter of `@NetCallback`.

A simple example:
```java
public class MyCallbacks {
    @NetCallback(NetworkSide.SERVERBOUND)
    public static void serverCallback(ServerboundCallbackContext ctx, PacketByteBuf message) {
        LOG.info("Received '" + message.readString() + "' from " + ctx.getPlayer().getGameProfile().getName());
    }
}
```
This callback can be executed from anywhere on the client using `NetworkCallbacks.execute`:
```java
// Create a PacketByteBuf
PacketByteBuf buf = new PacketByteBuf(Unpooled.buffer());
buf.writeString("<3");
// Send the contents of buf to the server!
NetworkCallbacks.execute(MyCallbacks::serverCallback, buf);
// ... the server will then print "Received '<3' from Tacodiva" (or obviously whatever your username is)
```
Having to create a new buffer every time is a bit verbose, which is why the last parameter of the callback doesn't have to be a `PacketByteBuf`, instead it can be any serializable type. Basically anything you can directly write to a `PacketByteBuf` is serializable by default, this includes all the primitives, `NbtCompound`, `Identifier` and of course `String`.

The example above can be simplified like so:
```java
@NetCallback(NetworkSide.SERVERBOUND)
public static void serverCallback(ServerboundCallbackContext ctx, String message) {
    LOG.info("Received '" + message + "' from " + ctx.getPlayer().getGameProfile().getName());
}
```
And on the client...
```java
// Send the string directly to the server. Annotate will handle the serialization for us.
NetworkCallbacks.execute(MyCallbacks::serverCallback, "<3");
```
It's worth noting that although the second parameter can be any serializable type, you cannot add any more parameters. To send multiple pieces of data you'll have to either serialize them into a `PacketByteBuf` or `NbtCompound` or create a type which implements `INetSerializeable`. For more information on what types count as serializable and ways to make custom types serializable see 'Network Serialization'. 

## Clientbound Handlers

Almost the same as serverbound handlers, except a `ClientboundCallbackContext` must be the first parameter of the callback and a player needs to be passed to `NetworkCallbacks.execute` to indicate who to send the message to.
```java
@NetCallback(NetworkSide.CLIENTBOUND)
public static void clientCallback(ClientboundCallbackContext ctx, String message) {
    LOG.info("Received '" + message + "' from the server");
}
```
And on the server...
```java
// Executes clientCallback on serverPlayerEntity's client
NetworkCallbacks.execute(serverPlayerEntity, MyCallbacks::clientCallback, "ily2");
```
## Nothing
The `Nothing` type is a type which, when serialized, uses 0 bytes. Because all net callbacks need two parameters, if you don't need to send any data to your net callback you can use `Nothing` as it's second parameter.

```java
@NetCallback(NetworkSide.SERVERBOUND)
public static void serverCallback(ServerboundCallbackContext ctx, Nothing nothing) {
    // ...
}
```
```java
// Note that there's no need to pass anything for the parameter when it's Nothing.
NetworkCallbacks.execute(MyCallbacks::serverCallback);
```

## Execute Async

Unlike in Fabric API, network callbacks are executed synchronously on the main thread by default. This means that the normal `client.execute(() -> {})` call is not necessary when using net callbacks. If you don't want your packet to be executed synchronously, you can set the `@NetCallback` parameter `executeAsync` to true. The callback will then be executed on a Netty thread, just like in Fabric API. 
