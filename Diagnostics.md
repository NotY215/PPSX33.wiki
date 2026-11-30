
# PPSX33 Diagnostics

## Purpose

Diagnostics help developers investigate failures in translated code and runtime services.

## Runtime Logs

PPSX33 generates runtime logs containing information about execution and subsystem behaviour.

Depending on the build, logs may be available beside the game executable or through the application's reporting interface.

## Strict Fault Mode

The runtime supports:

```bat
set PS3RT_STRICT_FAULT=1
```

This enables stricter handling of invalid guest PC execution.

## Boot Assist

Boot FIFO assist is diagnostic functionality.

It must not be considered proof that the game itself generated or executed the corresponding graphics commands.

## Diagnostic Information

When investigating a failure, record:

- PPSX33 version
- Game build identifier
- Graphics API
- Runtime configuration
- Guest PC
- LR
- CTR
- Stack pointer
- TOC
- Branch target
- Relevant runtime log entries

## Reporting

Always sanitize reports before sharing them.

Remove private paths, usernames, secrets and unauthorized game data.

Do not publish proprietary executable files or extracted game assets.
