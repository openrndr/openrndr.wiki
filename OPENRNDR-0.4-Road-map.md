OPENRNDR 0.4 is a future version of OPENRNDR. Version 0.4 is a continuation of 0.3.x and is made with the intention to preserve the 0.3.x API.

Branch: https://github.com/openrndr/openrndr/tree/openrndr-0.4

To try out the Kotlin/JS mode use the [`openrndr-js-template`](https://github.com/openrndr/openrndr-js-template)

# Features

* Module re-organization to avoid some circular dependencies
* Kotlin/JS support with WebGL back-end

## Kotlin/JS support
 - [x] openrndr-animatable
 - [x] openrndr-binpack
 - [x] openrndr-color
 - [x] openrndr-draw
 - [x] openrndr-dds
 - [x] openrndr-event
 - [x] openrndr-extensions
 - [x] openrndr-filter
 - [x] openrndr-math
 - [x] openrndr-shape
 - [ ] openrndr-svg
 - [x] openrndr-utils
 
Artifex should be converted to Kotlin MPP, but since Artifex is written in Java this is a bit of work.
 
### WebGL back-end
 - [x] context creation
 - [x] drawing circles
 - [x] drawing rectangles
 - [x] drawing shapes/shape contours
 - [x] drawing images
 - [x] render targets
 - [ ] multiple render targets
 - [x] shade styles
 - [ ] touch events
 - [x] support for WebGL1 extensions
 - [ ] support for WebGL2
 - [ ] font maps

### Code base
 - [ ] Move away from Spek test framework
 - [ ] Fix openrndr-gl3 tests and run them using `setup-opengl` in Github Actions
 - [ ] Publishing multi platform projects to Maven Central

### Release
 - [ ] Extensively test JVM target