## Overview
Though the engine is not released yet, we do want to give a sample of what it’s like to code with Arete! We’ll show first how to spawn a simple static mesh, and then how to manipulate it.

## Example
Note: **Any language with C ABI compatibility is supported (C/C++/Swift/etc, and C# support on the way)**, but here we will use Rust.

Arete uses [ECS](https://create.editorx.com/html/editor/web/renderer/render/document/af371229-c015-4b59-b758-61a1bae8b3c2/ecs) for its game programming API. To get started, we’ll create a system that will run just once, at startup.

```
#[system_once]
fn init_world() {}
```
