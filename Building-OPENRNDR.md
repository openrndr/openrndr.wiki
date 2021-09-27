# Building OPENRNDR

These are instructions for building OPENRNDR from the master branch. 

## Simple OPENRNDR build
```
git clone https://github.com/openrndr/openrndr
cd openrndr
./gradlew publishToMavenLocal -Prelease.version=0.5.1-SNAPSHOT
```

## Compound OPENRNDR build 