
<p align="center">
  <img src="https://raw.githubusercontent.com/NotY215/PPSX33/main/assets/ppsx33-logo.png" width="150" alt="PPSX33 Logo">
</p>

<h1 align="center">PPSX33</h1>

<h3 align="center">PlayStation 3 Full Recompiler</h3>

<p align="center">
  A native Windows PlayStation 3 recompiler focused on translating PS3 game code into native Windows executables.
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NotY215/PPSX33/main/assets/ppsx33-banner.png" width="100%" alt="PPSX33 Banner">
</p>

<p align="center">
  <a href="https://ppsx33.xo.je/">Website</a> •
  <a href="https://github.com/NotY215/PPSX33">Repository</a> •
  <a href="https://github.com/NotY215/PPSX33/releases">Releases</a> •
  <a href="https://github.com/NotY215/PPSX33/issues">Issues</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Graphics-Vulkan%201.1-AC162C?style=for-the-badge">
  <img src="https://img.shields.io/badge/Secondary-OpenGL%204.5-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Version-1.1.0--Alpha-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge">
</p>

---

# Welcome to PPSX33

PPSX33 is an independent open-source engineering project dedicated to developing a PlayStation 3 Full Recompiler for Windows.

Its primary objective is to translate PlayStation 3 executable code into native Windows executables while recreating the necessary PS3 runtime environment.

Unlike traditional emulation approaches, PPSX33 focuses on static recompilation and native execution.

## Project Objectives

- Translate PS3 PPU instructions into native code.
- Reconstruct executable control flow.
- Build native Windows game executables.
- Reimplement essential LV2 kernel and system-library services.
- Develop SPU execution and MFC/DMA support.
- Reconstruct the RSX/GCM graphics pipeline.
- Provide Vulkan and OpenGL host rendering.
- Implement audio, input, filesystem and other runtime services.
- Improve compatibility through repeatable game testing.

## How PPSX33 Works

```mermaid
flowchart LR
    ELF[Decrypted PS3 ELF] --> ANALYSE[ELF Analysis]
    ANALYSE --> PPU[PPU Translation]
    PPU --> CODE[Generated C++]
    CODE --> BUILD[MSVC Build]
    BUILD --> EXE[Native Windows EXE]
    EXE --> RT[ps3rt.dll]
    RT --> GPU[Vulkan / OpenGL]
```

## Current Technology

| Component | Technology |
|---|---|
| Desktop interface | C++ / Qt 6 Widgets |
| Core recompiler | C++ |
| Build system | CMake |
| Host compiler | Microsoft C++ / MSVC |
| Default graphics | Vulkan 1.1 |
| Secondary graphics | OpenGL 4.5 |
| Runtime | ps3rt.dll |
| Platform | Windows x64 |

## Development Status

PPSX33 is under active development.

The project has working ELF analysis, PPU lifting, native build generation, runtime services and graphics presentation paths.

However, full compatibility with commercial PS3 games has not been established.

A successful lift or executable build does not automatically mean a game is playable.

## Explore the Wiki

| Page | Description |
|---|---|
| [[Introduction]] | Project overview |
| [[Getting-Started]] | Start using PPSX33 |
| [[Installation]] | Requirements and setup |
| [[User-Guide]] | Application instructions |
| [[Recompiler-Pipeline]] | Recompilation process |
| [[Architecture]] | Internal architecture |
| [[Graphics-and-RSX]] | Graphics subsystem |
| [[PPU-and-SPU]] | Processor architecture |
| [[Runtime-and-HLE]] | Runtime services |
| [[Controller-Configuration]] | Input configuration |
| [[Game-Compatibility]] | Game testing |
| [[Troubleshooting]] | Common problems |
| [[Developer-Guide]] | Contributing |
| [[Roadmap]] | Development progress |

## Important Links

- Website: https://ppsx33.xo.je/
- Repository: https://github.com/NotY215/PPSX33
- Releases: https://github.com/NotY215/PPSX33/releases
- Issues: https://github.com/NotY215/PPSX33/issues
- Discussions: https://github.com/NotY215/PPSX33/discussions

## License

PPSX33 is distributed under the Apache License 2.0.

See the repository LICENSE file for complete terms.

---

<p align="center">
  <b>PPSX33 — Recompiling the PlayStation 3 for Windows.</b>
</p>
