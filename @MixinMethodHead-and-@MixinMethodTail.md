## Basics

`@MixinMethodHead` and `@MixinMethodTail` are two annotations made for making simple mixins easy. 

Imagine a class you want to mixin to looks like this:
```java
public class MyThing {
    public String calculateStuff(double number, Entity stuff) {
        // ...
    }

}
```
To simply intercept this method, instead of creating a class in your mixins package then adding it to your mod json then fiddling with the method descriptor until you get it right, 

