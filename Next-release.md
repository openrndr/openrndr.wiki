Next release will be [`0.3.29`](https://github.com/openrndr/openrndr/tree/release-0.3.29)

`0.3.29-rc2` artefacts are on Bintray

## Features
This release will feature:
 - [`Drawer` improvements](https://github.com/openrndr/openrndr/tree/feature-drawer-improvements); notably 3d line rendering has been improved.
 - [functional interface for `Application`](https://github.com/openrndr/openrndr/tree/feature-functional-application); low-overhead API for quick sketches.
 - [`Triangulator` improvements](https://github.com/openrndr/openrndr/tree/feature-triangulator-improvements); replaced implementation with _earcut4j_, which provides support for polygons with holes
 - [Bugfixes for `ColorBufferShadow.read()` when using R/RG buffers](https://github.com/openrndr/openrndr/tree/bugfix-colorbuffer-shadow-read)
 - [Bugfix for normal matrices that weren't stored in the `ContextBlock` UBO](https://github.com/openrndr/openrndr/tree/bugfix-ubo-normal-matrices) 
 - [`CompoundBuilder` improvements](https://github.com/openrndr/openrndr/tree/feature-compound-improvements); unions / differences / intersections can now use more than 2 operands
 - Added `Program.clock` interface which can be used to override the time provided by `seconds`
 - `ScreenRecorder` uses `Program.clock` to provide time based on the frame index
 - `ScreenRecorder` now has `maximumFrames`, `maximumDuration`, `quitAfterMaximum`, `multisample` and `frameClock` configuration options
 - Subtractive blending, contributed by @MinteZ
 - Automated updates to the [online API docs](https://api.openrndr.org)
 - Improved API docs for `openrndr-animatable`, contributed by @CodeCox
 - Multisample support through multisample `ColorBuffer` and `DepthBuffer`

### Functional `Application`

The newly provided application builder function can be used to declare applications as simple as:

```
fun main() = application {
    configure {
        width = 640
        height = 480
    }

    program {
        extend {
            drawer.circle(width / 2.0, height / 2.0, 100.0)
        }
    }
}
```
## Api incompatibility

Several APIs have been changed and OPENRNDR 0.3.29 will be binary incompatible with version 0.3.28. Add-on libraries will have to be recompiled for the 0.3.29 API.
