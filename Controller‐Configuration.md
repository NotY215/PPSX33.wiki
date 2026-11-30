
# Controller Configuration

## Overview

PPSX33 provides controller mapping functionality for translating host input into PS3 controller input.

The project includes an interactive controller mapping interface.

## Default Keyboard Mapping

| PS3 Control | Default Key |
|---|---|
| Left Stick Left | Left Arrow |
| Left Stick Down | Down Arrow |
| Left Stick Right | Right Arrow |
| Left Stick Up | Up Arrow |
| Right Stick Left | H |
| Right Stick Down | J |
| Right Stick Right | K |
| Right Stick Up | U |
| Start | V |
| Select | Space |
| PS Button | Backspace |
| Square | A |
| Cross | Z |
| Circle | X |
| Triangle | S |
| D-Pad Left | Numpad 4 |
| D-Pad Down | Numpad 5 |
| D-Pad Right | Numpad 6 |
| D-Pad Up | Numpad 8 |
| R1 | R |
| R2 | Right Ctrl |
| R3 | Left Ctrl |
| L1 | L |
| L2 | Right Shift |
| L3 | Left Shift |

## Controller Studio

The project contains an interactive controller configuration interface.

Its documented functionality includes:

- Controller diagram
- Keyboard rebinding
- Import mapping
- Export mapping
- Reset defaults
- Save mapping

## Configuration Storage

Desktop application settings are stored under:

```text
%APPDATA%/PPSX33/settings.json
```

The key mapping is stored in the KeyMap section.

Per-game mapping output can include:

```text
pad_map.json
```

The Modify.exe workflow also uses per-game keymap configuration.

## Editing Mappings

1. Open the controller configuration interface.
2. Select the desired controller button.
3. Choose a new keyboard binding.
4. Save the mapping.
5. Verify the generated configuration.
6. Test input in a supported runtime scenario.

## Runtime Limitations

A configured mapping does not automatically prove that a game receives the correct guest input.

Actual behaviour depends on runtime polling and the guest cellPad implementation.

## Related Documentation

- [[User-Guide]]
- [[Runtime-and-HLE]]
- [[Troubleshooting]]
