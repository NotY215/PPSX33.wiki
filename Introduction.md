
# Introduction to PPSX33

## What is PPSX33?

PPSX33 is an open-source PlayStation 3 Full Recompiler developed by NotY215.

The project aims to transform PlayStation 3 executable code into native Windows executables through static recompilation and a dedicated compatibility runtime.

The generated executable relies on the PPSX33 runtime to provide the system services and hardware-facing behaviour required by the original game.

## Recompiler vs Emulator

PPSX33 is designed around recompilation rather than traditional full-system emulation.

| Feature | Traditional Emulation | PPSX33 |
|---|---|---|
| Main execution approach | Emulated guest instructions | Translated native code |
| Output | Emulated execution | Native Windows executable |
| Runtime | Emulator environment | ps3rt.dll |
| Graphics | Emulated GPU interface | Host Vulkan/OpenGL |
| Build output | Usually no standalone native game build | Game-specific executable |
| Compatibility | Depends on emulator implementation | Depends on translation and runtime implementation |

## Main Components

### 1. ELF Loader

Reads supported decrypted ELF64 big-endian PowerPC64 executable inputs.

It handles executable segments, entry points, symbols and function descriptors.

### 2. PPU Lifter

Analyses PowerPC instructions and generates translated native code.

### 3. Build System

Generates a Windows project and invokes the Microsoft C++ toolchain.

### 4. Runtime

The unified ps3rt.dll provides runtime functionality including:

- PPU execution support
- LV2 kernel services
- PRX/NID handling
- SPU and MFC support
- Filesystem services
- Audio
- Controller input
- RSX/GCM graphics

### 5. Graphics Backend

The graphics subsystem currently offers:

- Vulkan 1.1 as the default backend.
- OpenGL 4.5 as a secondary backend.

## Project Philosophy

PPSX33 follows these principles:

1. Native recompilation is the primary goal.
2. Runtime correctness matters more than reported instruction counts.
3. Unsupported behaviour must remain visible.
4. Testing must be reproducible.
5. Compatibility claims must be supported by actual evidence.
6. Game files and copyrighted assets must not be redistributed without authorization.

## Current Development State

PPSX33 is experimental software.

Some components have implemented baselines, while others remain partial or planned.

Consult [[Roadmap]] and [[Game-Compatibility]] for current status.
