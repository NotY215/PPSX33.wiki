
# PPSX33 User Guide

## Overview

The PPSX33 desktop application provides the main workflow for loading, analysing, translating and building PlayStation 3 executable inputs.

## Main Workflow

### Load ELF

Loads a supported decrypted ELF and initializes a project.

The loader analyses ELF metadata, including:

- ELF segments
- Entry point
- Symbols
- Function descriptors
- Embedded SPU images
- Module-related information

### Decompile

Starts the PPU static lifting process.

Generated code and analysis reports are stored in the project directory.

### Build

Compiles the generated project using the configured Windows C++ toolchain.

### Copy to Game Folder

Copies the generated executable and runtime dependencies into the selected game directory.

### Run

Starts the generated Windows executable.

### Stop / Cancel

The Stop/Cancel control has context-dependent behaviour.

It can stop a running game or request cancellation of an active build.

## Project Directory

Projects are generally created under:

```text
build/
└── dist/
    └── projects/
        └── GameName/
            ├── input/
            ├── codebase/
            │   ├── generated source
            │   ├── lift_report.txt
            │   └── analysis_report.txt
            └── output/
                ├── GameName.exe
                ├── guest_image.bin
                ├── ps3rt.dll
                └── reports/
```

The exact contents depend on the build stage and configuration.

## Modify.exe

Modify.exe is a separate per-game configuration application.

It is generated as part of the game-porting workflow.

It is not the main PPSX33 desktop interface.

Current documented responsibilities include:

- Selecting Vulkan 1.1 or OpenGL 4.5.
- Selecting available quality settings.
- Editing controller mappings.
- Starting the configured game.

### Quality Settings

The current documented choices are:

- 720
- 560
- 480

The actual rendering output depends on the runtime implementation.

### Graphics API

The available choices are:

- Vulkan 1.1
- OpenGL 4.5

## Reports

Always inspect the reports after lifting or building.

A successful lift means that the tool generated translated output for the analysed input.

It does not prove that the output is semantically correct or that the game will run.

## Recommended Workflow

1. Load the input.
2. Analyse and decompile.
3. Inspect reports.
4. Build the project.
5. Verify generated files.
6. Copy to the game folder.
7. Configure Modify.exe.
8. Run.
9. Inspect logs.
10. Record reproducible results.

See [[Game-Compatibility]] for the project's testing methodology.
