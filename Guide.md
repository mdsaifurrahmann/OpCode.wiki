Welcome to the OpCode wiki.
This page is a complete guide to installing, writing code in, and debugging with OpCode - a native macOS 8086/80186 assembler, emulator, and debugger built as an emu8086-style teaching tool for x86 assembly language.

## Table of contents

- [Overview](#overview)
- [Installing on macOS](#installing-on-macos)
- [Getting started](#getting-started)
- [Writing assembly code](#writing-assembly-code)
- [The editor](#the-editor)
- [Assembling and running](#assembling-and-running)
- [Debugging](#debugging)
- [Inspecting program state](#inspecting-program-state)
- [Console and keyboard input](#console-and-keyboard-input)
- [Sample programs](#sample-programs)
- [Utilities](#utilities)
- [File management](#file-management)
- [Simulated interrupts reference](#simulated-interrupts-reference)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Overview

OpCode assembles real 8086/80186 assembly source and runs it against a from-scratch CPU emulation, backed by a full source-level debugger.
It is built for learning x86 assembly on a Mac, in the same spirit as the classic Windows-only emu8086 tool.

## Installing on macOS

Download the latest `.dmg` from the [Releases](../../releases) page, open it, and drag **OpCode** into **Applications**.

This build is not code-signed, so macOS will show a security warning the first time you open it, something like *"Apple could not verify 'OpCode' is free of malware"*.
To open it anyway:

1. In Finder, Control-click (or right-click) `OpCode.app` and choose **Open**, then confirm **Open** in the dialog that appears.
2. If that option is not offered, or the app still will not launch, open **System Settings > Privacy & Security**, scroll to the Security section, and click **Open Anyway** next to the message about OpCode.

You only need to do this once.
After the first successful launch, OpCode opens normally like any other app.

## Getting started

1. Launch OpCode.
2. Use `File > New` to start with a blank file, or `File > Open Sample` to load one of the bundled example programs.
3. Click **Run**.
4. Watch the Console panel for output, and the Registers/Flags panels update as the program executes.

## Writing assembly code

OpCode's assembler supports two syntax styles side by side, so existing tutorials and sample code in either style should assemble largely unmodified.

- **MASM/emu8086-style**: `.MODEL`, `.STACK`, `.DATA`, `.CODE`, `PROC`/`ENDP`.
- **NASM-style**: `SECTION`, plain labels, `$` for the current address.

Supported data directives include `DB`, `DW`, and `DD`, with literal values, `?` for uninitialized storage, and `DUP` for repeated blocks.
`EQU` defines constants, and `OFFSET` retrieves a symbol's address.
The instruction set covers the full 8086/80186 surface: data movement, arithmetic and logic, shift and rotate, string operations (`MOVSB`, `STOSB`, `LODSB`, `CMPSB`, `SCASB`, and their word forms) with `REP`/`REPE`/`REPNE` prefixes, and all control-flow instructions including conditional jumps, calls, and interrupts.

## The editor

- **Syntax highlighting** is driven by the same tokenizer the assembler uses, so highlighting can never drift out of sync with what actually assembles.
- **Breakpoint gutter**: click next to a line number to toggle a breakpoint there.
- **Inline diagnostics**: assembly errors appear as a line-numbered list below the editor; click an entry to jump straight to that line.
- Full **undo/redo** is supported while editing.

## Assembling and running

Click **Run** to assemble the current source from the top and execute it.
If assembly fails, the error list shows every error found, each with a line number, rather than stopping at the first one.
If a program never reaches `HLT` or `INT 21h, AH=4Ch` (a common beginner mistake), OpCode stops it automatically after a fixed instruction budget and reports the likely cause, instead of hanging.

## Debugging

- **Breakpoints**: click the gutter next to a line, then **Run**. Execution stops there with full state visible.
- **Step In**: executes exactly one instruction, following into a `CALL`.
- **Step Over**: runs an entire subroutine call in one step, without descending into it.
- **Undo Step**: OpCode's signature reverse-step feature. It restores registers, flags, and memory to exactly the state they were in before the last instruction executed.
- **Run to Here**: select a line in the Disassembly panel and run straight to it, like a one-off breakpoint.

## Inspecting program state

All of these update live any time execution is paused:

- **Registers** and **Flags** panels.
- **Memory** panel, showing the byte range you scroll to.
- **Stack** panel, resolved against the real `SS:SP`.
- **Variables** panel, listing your program's labeled data.
- **Watches**: add your own expressions to track specific values across steps.

## Console and keyboard input

Program output (via the simulated BIOS/DOS interrupts) appears directly in the Console panel.
When a program is waiting for keyboard input, click into the Console panel and type. Keystrokes are captured there directly. There is no separate input field to find.

## Sample programs

`File > Open Sample` loads one of several bundled example programs, written specifically for OpCode:

- Hello World
- Arithmetic & Flags
- Counting Loop
- Keyboard Echo
- Subroutine Call

These are good starting points for exploring the debugger, since each demonstrates a different core concept.

## Utilities

- **Number Converter**: convert values between binary, decimal, and hexadecimal.
- **ASCII Table**: a quick reference for character codes.
- **Export/print listing**: produces a text listing of your source alongside its assembled addresses and machine code, suitable for printing or archiving.

## File management

- `File > New`, `Open`, `Save`, and `Save As` behave as expected for a native Mac app.
- A **Recent Files** list is kept automatically.
- `.asm` files are registered with macOS, so you can double-click one in Finder, drag it onto OpCode's Dock icon, or use `Open With`, and it opens directly in OpCode.

## Simulated interrupts reference

OpCode simulates the common BIOS/DOS services used by emu8086-style teaching programs, rather than the entire DOS API:

| Interrupt | Function | Description |
|---|---|---|
| `INT 10h` | `AH=0Eh` | Teletype character output (BIOS video) |
| `INT 16h` | - | Read a character from the keyboard |
| `INT 21h` | `AH=01h` | Character input, with echo |
| `INT 21h` | `AH=02h` | Character output |
| `INT 21h` | `AH=09h` | Print a `$`-terminated string |
| `INT 21h` | `AH=4Ch` | Terminate program with a return code |
| `INT 20h` | - | Terminate program (old-style) |

## Limitations

- Real-mode 8086/80186 only. No protected mode or later x86 extensions.
- Simulated BIOS/DOS interrupts cover the common console/keyboard/terminate services shown above, not the full DOS API surface.
- macOS only, distributed directly rather than through the Mac App Store.
- Builds are not currently code-signed. See [Installing on macOS](#installing-on-macos) above for the one-time bypass steps.

## Troubleshooting

**"Apple could not verify this app" on first launch.**
Expected for an unsigned build. Follow the [Installing on macOS](#installing-on-macos) steps above.

**My program never stops.**
Check for a missing `HLT` or `INT 21h, AH=4Ch` at the end of your code path. OpCode will eventually stop a runaway program on its own and report this as the likely cause, but fixing the missing terminator is the real solution.

**Console output looks truncated.**
A program that produces a very large amount of output without ever halting is stopped early, with a notice appended to the console. This is almost always paired with the missing-terminator issue above.

**Breakpoint on a blank line or directive does not do anything.**
Only lines that produce actual code have an address to break on. Blank lines, comments, and pure segment/procedure boundaries are skipped, matching emu8086's behavior.