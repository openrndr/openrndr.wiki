Next release will be [`0.3.30`](https://github.com/openrndr/openrndr/tree/release-0.3.30)

[ ![Download](https://api.bintray.com/packages/openrndr/openrndr/openrndr/images/download.svg?version=0.3.30-rc2) ](https://bintray.com/openrndr/openrndr/openrndr/0.3.30-rc2/link)

## Features
This release will feature:
- Bugfix for performance bug in BufferTexture
- Bugfix for degenerate triangle generation in mesh lines
- Bugfix for Drawer.LineSegment(Vector3, Vector3) that would always dispatch to FastLineDrawer
- Bugfix for Matrix44's column accessor
- Improved CubeMapSide enumeration
- Added support for DepthBuffer as ShadeStyle parameters
- Added DEPTH16 DepthFormat
- Added Mouse.position writability, and can now be used to set the cursor position
- Added Mouse.cursorVisible 
- Added suppression of writing to default output in shader generator
- Added safety checks to ColorBuffer.resolveTo

## Api incompatibility

Several APIs have been changed and OPENRNDR 0.3.30 will be binary incompatible with version 0.3.29. Additionally this version introduces source incompatibilities in the Mouse and Keyboard APIs. Add-on libraries will have to be recompiled for the 0.3.30 API.
