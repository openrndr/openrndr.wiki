Next release will be 0.3.29

This release will feature:
 - [`Drawer` improvements](https://github.com/openrndr/openrndr/tree/feature-drawer-improvements); notably 3d line rendering has been improved.
 - [functional interface for `Application`](https://github.com/openrndr/openrndr/tree/feature-functional-application); low-overhead API for quick sketches.
 - [`Triangulator` improvements](https://github.com/openrndr/openrndr/tree/feature-triangulator-improvements); replaced implementation with _earcut4j_, which provides support for polygons with holes
 - [Bugfixes for `ColorBufferShadow.read()` when using R/RG buffers](https://github.com/openrndr/openrndr/tree/bugfix-colorbuffer-shadow-read)
 - [Bugfix for normal matrices that weren't stored in the `ContextBlock` UBO](https://github.com/openrndr/openrndr/tree/bugfix-ubo-normal-matrices) 
 - [`CompoundBuilder` improvements](https://github.com/openrndr/openrndr/tree/feature-compound-improvements); unions / differences / intersections can now use more than 2 operands
 - Subtractive blending, contributed by @MinteZ
 - Automated updates to the [online API docs](https://api.openrndr.org)
 - Improved API docs for `openrndr-animatable`, contributed by @CodeCox