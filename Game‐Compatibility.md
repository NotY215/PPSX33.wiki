
# Game Compatibility and Testing

## Overview

PPSX33 is under development toward full PlayStation 3 game recompilation.

Game compatibility must be evaluated through actual execution and testing.

Static lifting statistics alone are insufficient.

## Compatibility Levels

| Level | Meaning |
|---|---|
| Analysed | ELF metadata successfully inspected |
| Lifted | Translated code generated |
| Built | Native executable compiled |
| Initialized | Runtime initialized |
| Booted | Game execution progressed successfully |
| In-Game | Game reached an interactive state |
| Playable | Reproducible gameplay demonstrated |

A game should not be described as playable unless there is reproducible evidence.

## Recorded Game Snapshots

| Game | Instructions | Chunks | Translation Snapshot |
|---|---:|---:|---|
| God of War III | 1,285,560 | 157 | 100% |
| Minecraft PS3 | 3,034,530 | 371 | 100% |
| Uncharted 2 | 3,485,016 | 426 | 100% |
| Demon's Souls | 6,343,506 | 775 | 100% |
| GTA San Andreas | 1,893,428 | 232 | 100% |
| GTA V | 6,934,214 | 847 | 100% |

These figures describe recorded static-lift snapshots only.

They do not establish bootability or playability.

## Current Testing Priorities

God of War III is a primary runtime investigation target.

Minecraft, Uncharted 2 and Demon's Souls have also been used as instruction and SPU stress inputs.

Other game records provide additional static analysis evidence.

## Testing Categories

### PPU

- Decode correctness
- Translation correctness
- Branch behaviour
- Register state
- Memory operations

### Runtime

- Kernel calls
- PRX imports
- Memory management
- Filesystem operations
- Threading

### SPU

- Instruction semantics
- Local store
- DMA ordering
- Tag completion
- Job execution

### Graphics

- GCM FIFO
- RSX methods
- Geometry
- Shaders
- Textures
- Frame presentation

### Game Execution

- Runtime initialization
- Boot progression
- Input
- Audio
- Rendering
- Stability

## Reporting Results

Every compatibility report should include:

- PPSX33 revision
- Input identifier where appropriate
- Graphics backend
- Test configuration
- Exact observed behaviour
- Relevant runtime log
- Known limitations

Do not upload copyrighted game executables, decrypted ELF files, proprietary assets or other unauthorized materials.

## Official Game Records

See the repository:

https://github.com/NotY215/PPSX33/tree/main/docs/games

See also:

https://github.com/NotY215/PPSX33/blob/main/docs/PPU_COVERAGE.md
