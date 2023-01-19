## Basics

Alloy is a module of Annotate which makes creating mixins easier.

Imagine a class you want to mixin to looks like this:
```java
public class MyThing {
    public String calculateStuff(double number, Entity stuff) {
        // ...
    }
}
```
To simply intercept the second method, instead of creating a class in your mixins package then working out the method descriptor if needed then adding it to your mod's json, you can inject into its head like this:
```java
@AlloyHead(MyThing.class)
public static void calculateStuff(double a, Entity b) {
    LOG.info("Calculate stuff called!");
}
```
Notice that the target method is found based on the name and signature of your mixin method. The arguments of the mixin must match the target method, but if you want to name it something else simply pass the `name` parameter of `@AlloyHead` and the resolver will look for a method with that name instead of the name of your method. The names of the parameters do not matter. Additionally, this method doesn't have to be in any specific package or any specific type, you can put it wherever it makes most sense.

As you may have guessed, `@AlloyHead` injects the method at the head of the target and `@AlloyTail` injects the method at the tail of the target. 

## Parameters

Whilst the parameters of the method are used to find the target, special Alloy annotated parameters can be used to get additional information into your mixin. The position and name of the annotated parameters does not matter.

### @AlloyThis
Any parameter annotated with `@AlloyThis` will take on the value of 'this', like so:
```java
@AlloyHead(MyThing.class)
public static void calculateStuff(@AlloyThis MyThing _this, double number, Entity stuff) {
    LOG.info("Calculate stuff called on " + _this);
}
```

### @AlloyReturned
Instead of using `CallbackInfoReturnable<T>.getReturnValue()` to access the value which would have been returned by the target you can use a parameter annotated with `@AlloyReturned`.
```java
@AlloyTail(MyThing.class)
public static void calculateStuff(double number, Entity stuff, @AlloyReturned String oldReturnValue) {
    LOG.info("calculateStuff was going to return " + oldReturnValue);
}
```
### @AlloyLocal
Allows capturing local variables from the target method. The arguments of this annotation work the same way as mixin's [`@ModifyVariable`](https://jenkins.liteloader.com/view/Other/job/Mixin/javadoc/org/spongepowered/asm/mixin/injection/ModifyVariable.html) or MixinExtras' [`@local`](https://github.com/LlamaLad7/MixinExtras/wiki/Sugar#local), but in short;
```java
// No arguments captures the only local variable with the same type as the parameter
// Throws an exception if there's more than one local variable with that type
public static void mixin(@AlloyLocal String name) 
```
```java
// The ordinal argument will capture the nth local variable of that type.
// This method would capture the second local variable of type String
public static void mixin(@AlloyLocal(ordinal = 1) String name) 
```
```java
// The index argument will capture the local variable with that local variable table
// index.
public static void mixin(@AlloyLocal(index = 3) String name) 
```

## Canceling
To cancel the underlying method from being called there are two options. 

If your mixin cancels its target every time it's called you can make your mixin return the new value, like so:
```java
@AlloyHead(MyThing.class)
public static String calculateStuff(double number, Entity stuff) {
    return "<3";
}
```

If you only want to cancel the call some of the time, wrap the return value in the `Return<T>` object. You can then return `Return.cancel(T)` to cancel the method, or `Return.resume()` to continue execution.
```java
@AlloyHead(MyThing.class)
public static Return<String> calculateStuff(double number, Entity stuff) {
    if (number > 10) {
        return Return.cancel("<3");
    } else {
        return Return.resume();
    }
}
```
For targets which return void, replace `Return<T>` with `ReturnVoid`.

***

**but how tho?**

If you understand how the Fabric Loader works, you may be asking yourself how Annotate can create mixins that aren't in the correct format, haven't been remapped and aren't even in their own package at runtime. To you, curious reader, I would say that unless you've cleansed your mind of social constructs like so-called "safe" and "good" code, some questions are better left unanswered.

