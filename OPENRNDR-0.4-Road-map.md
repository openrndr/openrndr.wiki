OPENRNDR 0.4 is a future version of OPENRNDR. Version 0.4 is a continuation of 0.3.x and is made with the intention to preserve the 0.3.x API.

Branch: https://github.com/openrndr/openrndr/tree/openrndr-0.4

To try out the Kotlin/JS mode use the [`openrndr-js-template`](https://github.com/openrndr/openrndr-js-template)

# Features

* Module re-organization to avoid some circular dependencies
* Kotlin/JS support with WebGL back-end

## OPENRNDR Kotlin/JS support
 - [x] openrndr-animatable
 - [x] openrndr-binpack
 - [x] openrndr-color
 - [x] openrndr-draw
 - [x] openrndr-dds
 - [x] openrndr-event
 - [x] openrndr-extensions
 - [x] openrndr-filter
 - [x] openrndr-kartifex
 - [x] openrndr-math
 - [x] openrndr-shape
 - [ ] openrndr-svg
 - [x] openrndr-utils

## ORX Kotlin/JS support
 - [x] orx-camera
 - [x] orx-color
 - [x] orx-compositor
 - [x] orx-easing
 - [ ] orx-fx, partial conversion, shaders need to be converted to be compatible with WebGL
 - [ ] orx-glslify
 - [x] orx-gradient-descent
 - [x] orx-image-fit
 - [ ] orx-integral-image
 - [ ] orx-interval-tree
 - [ ] orx-jump-flood
 - [ ] orx-kdtree
 - [ ] orx-mesh-generators
 - [x] orx-no-clear
 - [x] orx-noise
 - [ ] orx-obj-loader
 - [ ] orx-palette
 - [x] orx-quadtree
 - [x] orx-shade-styles
 - [x] orx-shader-phrases
 - [x] orx-shapes
 - [ ] orx-temporal-blur
 - [ ] orx-time-operators
 - [ ] orx-timer

## ORX modules that will not receive Kotlin/JS support.
The modules' build scripts need to be converted to Gradle Kotlin DSL. Modules with 📷 have demos that should be used with the collectScreenshots task.

 - [x] orx-boofcv 📷
 - [ ] orx-chataigne
 - [ ] orx-dnk3 📷
 - [ ] orx-file-watcher
 - [ ] orx-git-archiver
 - [ ] orx-gui 📷
 - [ ] orx-keyframer 📷 (maybe in the future, gson and antlr dependencies make this difficult)
 - [ ] orx-kinect-v1 (native libraries)
 - [ ] orx-kotlin-parser (antlr dependencies)
 - [ ] orx-olive 📷 (native libraries)
 - [ ] orx-midi (java libraries)
 - [ ] orx-osc (java libraries)
 - [ ] orx-panel (better alternatives)
 - [ ] orx-poisson-fill 📷 (poor fp32 render target support on WebGL)
 - [ ] orx-rabbit-control
 - [ ] orx-realsense2 (native libraries)
 - [ ] orx-runway (gson dependencies)
 - [ ] orx-syphon (native libraries)
 - [ ] orx-tensorflow (native libraries)
 - [ ] orx-triangulation 📷 (kotlin/jvm libraries)
 - [ ] orx-video-profiles (contains ffmpeg specific code)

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

### OPENRNDR Code base
 - [ ] Move away from Spek test framework
 - [ ] Fix openrndr-gl3 tests and run them using `setup-opengl` in Github Actions
 - [x] Publishing multi platform projects to Maven Central
 - [x] Create `openrndr-0.4` branch on `openrndr-template`, work with SNAPSHOT artifacts until release artifacts are published on Maven Central
 - [x] Switch from `openrndr-adopted-artifex` to `openrndr-kartifex`
 - [ ] Remove `openrndr-adopted-artifex` from repository

### ORX Code base
 - [ ] Use the same documentation system that is used for ORML
 - [ ] Reimplement screenshotting task and GitHub workflow
   - [x] Gradle tasks in buildSrc
   - [ ] GitHhub workflow
### ORML Code base
 - [ ] Merge documentation in 0.3 branch in master
 - [ ] Move all models out of the repository

### Documentation
 - [ ] Upgrade openrndr-guide to OPENRNDR 0.4

### Release
 - [ ] Extensively test JVM target
 - [ ] Document changes
 - [ ] Document migration

### Research
 - [ ] See how the Kotlin/JS OPENRNDR can integrate with other web frameworks. 
