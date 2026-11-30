
# PPSX33 Installation

## Supported Platform

PPSX33 currently targets Windows x64.

| Component | Requirement |
|---|---|
| Operating System | Windows 10 / 11 x64 |
| CPU | Modern x64 processor |
| Memory | 8 GB recommended |
| Graphics | Vulkan 1.1-capable GPU recommended |
| Graphics Driver | Current compatible vendor driver |
| Storage | SSD recommended |
| Runtime | PPSX33 release dependencies |

These are general development targets, not guarantees of game compatibility.

## Installing PPSX33

1. Open the official repository.
2. Navigate to Releases.
3. Select the desired release.
4. Download the appropriate Windows archive.
5. Extract it into a dedicated directory.
6. Keep the included runtime files together with the application.
7. Launch PPSX33.exe.

Official repository:

https://github.com/NotY215/PPSX33

## Runtime Files

The current runtime architecture uses a unified runtime DLL.

| File | Purpose |
|---|---|
| PPSX33.exe | Desktop application |
| ps3core.dll | Recompiler core |
| ps3rt.dll | Unified PS3 runtime |
| ps3rt.lib | Runtime import library |
| vulkan-1.dll | Vulkan loader when included |
| runtime/ | Runtime development headers |

Actual release contents may differ by build.

## Graphics Requirements

### Vulkan

Vulkan 1.1 is the default graphics backend.

A compatible graphics driver is required.

### OpenGL

OpenGL 4.5 is the secondary backend.

It provides an alternative host presentation path.

### Direct3D

Direct3D 11 is not a supported backend in the current architecture.

## Building From Source

See [[Developer-Guide]] for the development environment and build instructions.

## Important

Do not remove runtime dependencies from the release directory unless you understand the consequences.

The generated game executable may require runtime DLLs to be located beside it.
