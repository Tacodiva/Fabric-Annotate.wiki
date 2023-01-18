## Prologue

Welcome to the Fabric-Annotate wiki!

As you may have gathered from the name, Java annotations are at the heart of this library and it makes liberal use of them. Rather than registering everything in an entry-point as you may be used to, annotations on types and methods are used to register things. Of course, you can still register things using code but for most things that won't be necessary.

Eventually, I want to allow adding everything you would want to add in a normal mod (entities, items, blocks, etc.) all possible through annotations. As this project is getting kinda large, this wiki is mainly just for me to remember what everything does right now. 

A good starting point is [`@Entrypoint`](https://github.com/Tacodiva/Fabric-Annotate/wiki/@Entrypoint) (makes sense, right?) which explains some core concepts of Annotate.

## Setup

1. Get the source into your project somehow (TODO: Make a maven repo lmao)
2. Inside the root object of your `fabric.mod.json` file, add the following:
```json
"custom": {
  "annotate": {
    "packages": [
      "your.package.here"
    ]
  }
}
```
Replace `your.package.here` with one or more packages. Annotate will only search for annotations inside all the specified packages and all their subpackages (if `com.yourmod` is listed in packages, `com.yourmod.items` will be searched too). 