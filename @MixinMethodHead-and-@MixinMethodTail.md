## Basics

`@MixinMethodHead` and `@MixinMethodTail` are two annotations made for making simple mixins easy. 

Imagine a class you want to mixin to looks like this:
```java
public class MyThing {
    public double calculateStuff(double number, Entity stuff) {
        // ...
    }
}
```
To simply intercept the second method, instead of creating a class in your mixins package then working out the method descriptor if needed then adding it to your mod's json, you can inject into its head like this:
```java
@MixinMethodHead(MyThing.class)
public static void calculateStuff(double a, Entity b) {
    LOG.info("Calculate stuff called!");
}
```
Notice that the target method is found based on the name and signature of your mixin method. The arguments of the mixin must match the target method, but if you want to name it something else simply pass the `name` parameter to `@MixinMethodHead` or `@MixinMethodTail` and the resolver will look for a method with that name instead of the name of your method. The names of the parameters do not matter. Additionally, this method doesn't have to be in any specific package or any specific type, you can put it wherever it makes most sense.

As you may have guessed, `@MixinMethodTail` injects the method at the tail of the target and `@MixinMethodHead` injects the method at the head of the target. 

## This
To get `this`, simply add it as the first parameter:
```java
@MixinMethodHead(MyThing.class)
public static void calculateStuff(MyThing _this, double number, Entity stuff) {
    LOG.info("Calculate stuff called on " + _this);
}
```

## Canceling
To cancel the underlying method from being called there are two options. Firstly, you can add `CallbackInfo` as the last parameter of the mixin and cancel it how you would without Annotate:
```java
@MixinMethodHead(MyThing.class)
public static void calculateStuff(double number, Entity stuff, CallbackInfoReturnable<Double> cbi) {
    cbi.setReturnValue(420.69);
}
```
Alternatively, if you cancel every call your mixin intercepts, you can simply make your mixin return the replacement return value. The following example does the exact same thing as the above. 
```java
@MixinMethodHead(MyThing.class)
public static double calculateStuff(double number, Entity stuff) {
    return 420.69;
}
```
## Getting the returned value
When using `@MixinMethodTail`, the target is already trying to return something. To get the value it was going to return, you could use `CallbackInfoReturnable<T>.getReturnValue()` or you could simple add it as a parameter after the callback info parameter, like so:
```java
@MixinMethodHead(MyThing.class)
public static void calculateStuff(double number, Entity stuff, CallbackInfo info, double oldReturnValue) {
    LOG.info("calculateStuff was going to return " + oldReturnValue);
}
```
## but how tho?

If you understand how the Fabric Loader works, you may be asking yourself how Annotate can create mixins that aren't in the correct format, haven't been remapped and aren't even in their own package at runtime. To you, curious reader, I would say that unless you've cleansed your mind of social constructs like so-called "safe" and "good" code, some questions are better left unanswered.
