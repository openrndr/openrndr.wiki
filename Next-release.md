Next release will be [`0.3.30`](https://github.com/openrndr/openrndr/tree/release-0.3.30)

## Features
This release will feature:
- Bugfix for performance bug in BufferTexture
- Bugfix for degenerate triangle generation in mesh lines
- Added Mouse.position writability, and can now be used to set the cursor position
- Added Mouse.cursorVisible 
- Added suppression of writing to default output in shader generator
- Added safety checks to ColorBuffer.resolveTo

## Api incompatibility

Several APIs have been changed and OPENRNDR 0.3.30 will be binary incompatible with version 0.3.29. Additionally this version introduces source incompatibilities in the Mouse and Keyboard APIs. Add-on libraries will have to be recompiled for the 0.3.30 API.
