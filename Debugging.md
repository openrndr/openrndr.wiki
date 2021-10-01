Sometimes a program can crash giving error messages that do not reveal the exact cause. There are two VM options that can help.

If you can't figure out where exactly an _exception_ is happening, try:

```
-Dorg.openrndr.exceptions=JVM
```

For graphics related crashes, this will make _OPENGL_ much more verbose, which can reveal the actual cause:

```
-Dorg.openrndr.gl3.debug=true
```

They can be both set, separated by a space, in the `VM Options` field under `Run/Debug configurations` in IntelliJ Idea.