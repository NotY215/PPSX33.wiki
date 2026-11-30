
# PPSX33 Development Roadmap

## Primary Objective

Develop a full PlayStation 3 to native Windows recompilation pipeline.

The goal is to translate supported guest code, recreate the required runtime services and render the original game through host graphics APIs.

**Current host version:** 1.1.0-Alpha

## Completed Engineering Work

| Area | Status |
|---|---|
| Qt 6 host UI | Complete |
| Unified ps3rt.dll | Complete baseline |
| Vulkan 1.1 presentation | Implemented baseline |
| OpenGL 4.5 presentation | Implemented baseline |
| GCM flip and label handling | Implemented baseline |
| FIFO drain and method classification | Implemented baseline |
| Dispatch sink | Implemented baseline |
| cellAudio host path | Implemented baseline |
| PPU recovery infrastructure | Implemented baseline |
| Shader binding | Implemented baseline |
| Software rasterization | Implemented baseline |
| Version resource and executable icon | Implemented |

These statuses describe engineering work, not complete game compatibility.

## Currently In Progress

| Area | Priority |
|---|---|
| Title-specific FIFO geometry | High |
| GOW3 runtime validation | High |
| SPIR-V generation from guest microcode | High |
| Vulkan stability | High |
| RSX draw fidelity | High |
| Runtime correctness | High |

## Planned Work

| Area | Objective |
|---|---|
| Graphics | Fullscreen SPIR-V presentation pipeline |
| GCM | Deeper system and command support |
| SPU | More instruction and scheduling coverage |
| Textures | Expanded format decoding |
| Runtime | Deeper system-service coverage |
| Compatibility | Repeatable title-level validation |

## Development Priorities

### PPU
Improve semantic correctness, instruction coverage and control-flow handling.

### Runtime
Expand LV2, PRX, NID and cell-library compatibility.

### SPU
Improve execution, MFC/DMA and SPURS behaviour.

### Graphics
Improve FIFO processing, geometry, shaders, textures and rendering.

### Testing
Build reproducible end-to-end tests.

## Per-Game Modify.exe

The per-game Modify application provides configuration options.

Current documented settings include:

- Vulkan 1.1
- OpenGL 4.5
- Quality settings: 720 / 560 / 480
- Controller configuration

## Testing Policy

A feature should only be marked complete when its actual implementation and relevant tests support that status.

A successful static lift does not prove a title is playable.

## Non-Goals

- Bundling proprietary decryption keys.
- Claiming universal game compatibility.
- Treating diagnostic assist draws as real game rendering.
- Importing third-party emulator source trees wholesale into the product.

## Source of Truth

The root ROADMAP.md file in the main repository is the authoritative development roadmap.

https://github.com/NotY215/PPSX33/blob/main/ROADMAP.md
