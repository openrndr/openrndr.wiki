# WASM support

The openrndr repository has a development branch for WASM support. It can be found at https://github.com/openrndr/openrndr/tree/feature-wasm-support

# How to try it out

- Make sure you have IntelliJ IDEA installed 
- Clone and build openrndr:

```
git clone https://github.com/openrndr/openrndr.git
cd openrndr/
git checkout feature-wasmjs-support
./gradlew publishToMavenLocal -Prelease.version=0.5.0-WASM-SNAPSHOT
```

... to be continued ...