
# Frequently Asked Questions

## Is PPSX33 an emulator?

No. PPSX33 is designed as a static PlayStation 3 recompiler that generates native Windows executables.

## Does PPSX33 produce native Windows EXEs?

Yes. Native executable generation is the primary objective.

## Does PPSX33 support every PS3 game?

No. Full commercial-game compatibility has not been established.

## Why does a game compile but fail to run?

Compilation only proves that the generated project passed the build stage.

The runtime may still lack required PPU semantics, SPU behaviour, system services or graphics functionality.

## Why does the game display a blue screen?

The guest graphics pipeline may not yet reproduce the commands, geometry, textures or shaders required by the game.

## Which graphics API is used?

Vulkan 1.1 is the default backend.

OpenGL 4.5 is the secondary backend.

## Is Direct3D 11 supported?

No. It is not part of the current supported graphics architecture.

## What is ps3rt.dll?

It is the unified runtime library used by generated game executables.

## What is Modify.exe?

It is a separate per-game configuration application for graphics, quality and controller settings.

## Does 100% PPU translation mean 100% compatibility?

No.

Translation coverage does not measure semantic correctness, runtime correctness or playability.

## Can I contribute?

Yes. Read CONTRIBUTING.md and the Developer Guide.

## Where can I report bugs?

https://github.com/NotY215/PPSX33/issues

## Where can I find the roadmap?

https://github.com/NotY215/PPSX33/blob/main/ROADMAP.md
