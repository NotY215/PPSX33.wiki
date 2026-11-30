
# Troubleshooting

This page covers common PPSX33 development and runtime problems.

## Application Does Not Start

Possible causes:

- Missing runtime dependencies
- Missing DLL files
- Incompatible Windows environment
- Damaged release extraction
- Graphics initialization problems

Recommended checks:

1. Verify the release archive was extracted correctly.
2. Keep the application dependencies together.
3. Check Windows application error information.
4. Inspect the application logs.

## ELF Loading Fails

Check:

- Input format
- ELF architecture
- ELF validity
- File access permissions
- Whether the input is a supported decrypted ELF

Encrypted SELF inputs are not supported by the loader.

## Decompilation Problems

Review:

- ELF analysis output
- Lift report
- Unsupported instruction information
- Generated source files
- Application log

A high translated count does not prove instruction correctness.

## Build Fails

Check:

- MSVC installation
- Windows SDK
- CMake configuration
- Runtime headers
- Generated source
- Compiler errors
- Linker errors

Record the complete compiler output.

## Vulkan Initialization Fails

Check:

- GPU driver compatibility
- Vulkan 1.1 support
- Vulkan loader availability
- GPU device availability

OpenGL 4.5 is available as the secondary graphics backend.

## OpenGL Problems

Check:

- Graphics driver
- OpenGL version
- WGL initialization
- Host window initialization

## Game Opens but Displays an Incorrect Image

A visible window does not mean the RSX pipeline is complete.

Possible investigation areas:

- GCM FIFO processing
- PUT/GET state
- RSX methods
- Vertex attributes
- Texture formats
- Shader processing
- Render surfaces
- Guest display-buffer state

## Game Crashes During Execution

Inspect:

- Runtime log
- Guest PC
- LR
- CTR
- Stack pointer
- TOC
- Branch target
- Missing translated chunks
- Unresolved imports

Use the strict fault diagnostic option when investigating invalid guest control flow:

```bat
set PS3RT_STRICT_FAULT=1
```

## Boot FIFO Assist

PPSX33 includes diagnostic/assist functionality.

Assist behaviour must not be mistaken for normal game-authored graphics commands.

For correctness testing, consult ENGINEERING.md and the runtime diagnostic guidance.

## PSARC Problems

Compressed PSARC streaming may require zlib support.

Check the runtime dependency and relevant file access logs.

## Reporting an Issue

Provide:

- PPSX33 version
- Windows version
- Relevant hardware information
- Graphics backend
- Steps to reproduce
- Complete error message
- Sanitized runtime log

Do not upload proprietary game files, encryption keys or private information.

Report issues:

https://github.com/NotY215/PPSX33/issues
