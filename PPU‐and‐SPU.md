
# PPU and SPU Architecture

## Overview

The PlayStation 3 uses multiple processor types.

PPSX33 must reproduce the relevant execution behaviour of these processors to achieve full recompilation.

## PPU

The PPU is the primary PowerPC processor.

PPSX33 uses static lifting to translate supported PPU instructions into native code.

### PPU Responsibilities

- Instruction decoding
- Register operations
- Branch handling
- Condition registers
- Memory operations
- Function descriptors
- Guest execution context
- Translated chunk dispatch

### PPU Runtime

The PPU runtime maintains the execution state required by generated code.

Relevant source areas include:

```text
src/processor/PPU/
src/core/ppu_lifter.cpp
runtime/ppu_runtime_run.h
```

### Coverage

Recorded static-lift snapshots currently include:

| Game | Instructions | Chunks | Reported Translation |
|---|---:|---:|---:|
| God of War III | 1,285,560 | 157 | 100% |
| Minecraft PS3 | 3,034,530 | 371 | 100% |
| Uncharted 2 | 3,485,016 | 426 | 100% |
| Demon's Souls | 6,343,506 | 775 | 100% |
| GTA San Andreas | 1,893,428 | 232 | 100% |
| GTA V | 6,934,214 | 847 | 100% |

These are historical input-specific static translation reports.

They are not semantic correctness or compatibility measurements.

## SPU

The SPU is a separate processor architecture used for parallel workloads.

PPSX33 contains an SPU interpreter.

### Current SPU Areas

- SPU instruction interpretation
- Local store
- Arithmetic operations
- Branches
- Channels and mailboxes
- MFC operations
- DMA transfers
- Tag management
- SPURS-related job execution

## MFC and DMA

MFC provides data transfer functionality between SPU local storage and other memory regions.

Correct transfer ordering and completion behaviour are important for compatibility.

## SPURS

The runtime contains partial SPURS-like scheduling and job-assist functionality.

Full scheduling accuracy is not established.

## Development Priorities

1. Expand PPU semantic testing.
2. Improve branch and indirect-call handling.
3. Expand SPU instruction coverage.
4. Improve MFC/DMA ordering.
5. Validate SPURS scheduling.
6. Add reproducible regression tests.

See [[Game-Compatibility]] for testing methodology.
