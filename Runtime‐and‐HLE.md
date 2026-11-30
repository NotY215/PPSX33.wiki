
# Runtime and HLE

## Overview

PPSX33 uses a unified runtime library named:

```text
ps3rt.dll
```

The runtime provides the host-side services required by generated native game executables.

HLE means High-Level Emulation.

Instead of reproducing every original hardware component directly, HLE implements the system interfaces required by guest software.

## Runtime Components

| Component | Responsibility |
|---|---|
| PPU Runtime | Guest CPU execution support |
| LV2 HLE | Kernel system services |
| PRX / NID | Module and import resolution |
| Filesystem | Guest file operations |
| Save Data | Save-related services |
| cellPad | Controller input |
| cellAudio | Audio output |
| cellGcmSys | Graphics control |
| SPU / MFC | SPU and data movement |
| RSX | Graphics processing |

## LV2

The LV2 HLE layer provides kernel-style functionality.

Current implementation areas include:

- Thread operations
- Mutexes
- Condition variables
- Semaphores
- Events
- Timers
- Memory management

Coverage is partial.

## PRX and NID

The PRX/NID subsystem supports import-related runtime resolution.

Current implementation includes static-style stub binding and recovery paths.

Not all system modules or imports are supported.

## Filesystem

The filesystem layer provides host-side file operations for guest requests.

It includes partial cellFs support and PSARC streaming functionality.

Compressed PSARC blocks may require the appropriate zlib runtime dependency.

## Audio

The audio subsystem contains a cellAudio host output path.

Audio timing and complete title-level behaviour remain experimental.

## Controller Input

The runtime receives host input and maps it to guest controller state.

See [[Controller-Configuration]].

## Correctness

A system-service implementation must be validated against the actual behaviour expected by guest applications.

The existence of a function or import stub does not prove complete API compatibility.
