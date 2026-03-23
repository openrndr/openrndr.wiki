# Android support

The openrndr repository has a development branch for Android support. It can be found at https://github.com/openrndr/openrndr/tree/feature-android-support

# How to try it out

- Install https://developer.android.com/studio 
- Clone and build openrndr:

```
git clone https://github.com/openrndr/openrndr.git
cd openrndr/
git checkout feature-wasmjs-support
./gradlew publishToMavenLocal -Prelease.version=0.5.0-WASM-SNAPSHOT
```

... to be continued ...