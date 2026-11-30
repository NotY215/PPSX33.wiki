
# Getting Started

This page explains the basic PPSX33 workflow.

## Before Starting

You need:

- A Windows 10 or Windows 11 64-bit computer.
- A supported PPSX33 build.
- A compatible graphics driver.
- A decrypted ELF input that you are authorized to process.
- Sufficient storage for generated projects and build outputs.

PPSX33 does not decrypt encrypted SELF/EBOOT files.

## First Launch

1. Download a PPSX33 release from the official repository.
2. Extract the release archive.
3. Open PPSX33.exe.
4. Read and accept the application's legal notice.
5. Wait for the main interface to initialize.

## Basic Workflow

```mermaid
flowchart TD
    A[Launch PPSX33] --> B[Load ELF]
    B --> C[Analyse ELF]
    C --> D[Decompile]
    D --> E[Review Reports]
    E --> F[Build]
    F --> G[Copy to Game Folder]
    G --> H[Configure Modify.exe]
    H --> I[Run Generated EXE]
```

### Step 1: Load ELF

Use the Load ELF option and select a supported decrypted ELF file.

PPSX33 creates a project for the selected input.

### Step 2: Decompile

Start the PPU lifting process.

The application analyses instructions and generates translated source code.

### Step 3: Review Reports

Review:

- Lift statistics
- Translated instruction counts
- Unsupported instruction counts
- ELF analysis
- Build diagnostics

### Step 4: Build

Build the generated project using the configured Microsoft C++ toolchain.

A successful build creates a native Windows executable and runtime files.

### Step 5: Copy to Game Folder

Use Copy to Game Folder to place the generated files in the appropriate game directory.

### Step 6: Configure Modify.exe

Use the per-game Modify application to configure available settings.

Current settings include:

- Graphics API
- Resolution quality
- Controller configuration
- Play/launch controls

### Step 7: Run

Launch the generated executable and inspect the runtime log.

Remember that successful compilation does not establish game compatibility.

## Next Steps

- [[User-Guide]]
- [[Controller-Configuration]]
- [[Troubleshooting]]
- [[Game-Compatibility]]
