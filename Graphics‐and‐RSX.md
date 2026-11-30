
# Graphics and RSX

## Overview

PPSX33 is developing a host graphics pipeline that translates PS3 graphics operations into host-side rendering and presentation.

The PS3 uses its own graphics architecture, RSX, together with the GCM command interface.

PPSX33 must reproduce the behaviour required by games rather than simply display a window.

## Supported Host Backends

| Backend | Version | Status |
|---|---|---|
| Vulkan | 1.1 | Default |
| OpenGL | 4.5 | Secondary |
| Direct3D 11 | - | Not supported |

## Graphics Pipeline

```mermaid
flowchart TD
    A[Guest GCM] --> B[FIFO]
    B --> C[Method Decoder]
    C --> D[Command Processing]
    D --> E[Draw / Clear]
    E --> F[Guest Color Surface]
    F --> G[Vulkan / OpenGL]
    G --> H[Windows Presentation]
```

## GCM

GCM provides the guest-facing graphics command interface.

PPSX33 processes relevant control state, FIFO data and display-buffer operations.

Important control values include:

- PUT
- REF
- GET

The current implementation includes FIFO processing and method classification.

## RSX

The RSX subsystem is responsible for graphics operations.

Current engineering areas include:

- FIFO processing
- Method classification
- Surface management
- Draw and clear operations
- Vertex attribute processing
- Texture sampling
- Shader binding
- Frame presentation

Full RSX functionality is not yet established.

## Vulkan 1.1

Vulkan 1.1 is the default rendering backend.

The runtime initializes a host Vulkan instance and manages presentation through a swapchain.

The current implementation includes a baseline presentation path and guest RGBA staging.

## OpenGL 4.5

OpenGL 4.5 is the secondary backend.

It uses a WGL context and GLSL-based presentation of guest color data.

## Software Rasterization

The project contains a software raster path under:

```text
src/RSX/sw/
```

Its documented functionality includes guest triangle processing, position attributes and texture sampling.

## Shader Processing

Shader binding is implemented as a tracking path.

The full guest microcode to SPIR-V compiler path remains planned.

## Current Limitations

- Full RSX command coverage is incomplete.
- Guest shader translation is incomplete.
- Complex texture formats require additional work.
- Indexed and multi-attribute geometry requires further validation.
- Successful presentation does not guarantee correct game rendering.

See [[Roadmap]] for current graphics priorities.
