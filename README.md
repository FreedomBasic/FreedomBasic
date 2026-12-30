# Freedom BASIC

**A BASIC interpreter and IDE for Windows and Linux.** Write a program, press F5, and it runs — or build it into a standalone `.exe`. Real windows and controls, graphics, sound, files and SQLite, all from plain BASIC. Comes with a visual form designer and a QB64-compatible mode.

Free to try for one year: full features, including `.exe` creation. After that: programs up to 1800 lines and no `.exe` creation, unless you have a license (not on sale yet).

![The Freedom BASIC IDE](images/ide.png)

*The IDE with two files open: syntax colouring, editor tabs, a document minimap, and the statement list below. The program on screen prints text in nine languages — Freedom BASIC handles Unicode throughout.*

## What you get

**The language** — a classic, easy-to-read BASIC dialect. No semicolons to forget, no boilerplate, no build system. Variables, loops, subroutines, arrays, string handling, file I/O.

**Real GUI programs** — windows, buttons, text boxes, list boxes, menus, dialogs. Not a console emulator: actual native windows.

**Graphics and sound** — drawing, sprites, images, colour, timers.

**An IDE that helps** — syntax colouring, a choice of editor background colour, auto-complete, auto-indent, find and replace, editor tabs, a side-by-side split view, a document minimap, and a source-level debugger that steps through *your* code, not machine code. Double-click an error message to jump to the line.

**Freedom Designer** — draw your window with the mouse; it writes the form code for you, so you only write what the program actually does.

**Two dialects** — its own classic BASIC, and a QB64 mode so QB64 programs run here too.

**Databases and the web** — built-in SQLite, and an HTTP client for talking to web services.

## A small program

A window with a button, start to finish:

```basic
nomainwin
statictext #main.msg, "Press the button", 30, 30, 200, 20
button #main.hi, "Say hello", [hello], UL, 30, 60, 120, 28
open "My first window" for window as #main
#main "trapclose [quit]"
wait

[hello]
    #main.msg "Hello from Freedom BASIC!"
    wait

[quit]
    close #main
    end
```

That's the whole thing. No project file, no imports, no compiler flags.

## Download

Get the latest build from the **[Releases](../../releases)** page.

Includes the 32-bit and 64-bit Windows versions, Linux, Freedom Designer, and the bilingual (English/Greek) help.

| Platform | Status |
|---|---|
| Windows (64-bit and 32-bit) | Released — Windows 8 or newer |
| Linux | Released |
| Web (FRunBasic) | In development |
| macOS | Experimental, see below |

## Overview in pictures

A short tour of what Freedom BASIC can do today, no download needed: **[slides](slides)**, starting with [01_cover.png](slides/01_cover.png).

## Website

**[freedombasic.github.io](https://freedombasic.github.io)** — the project page and the full help online.

## Help

Help ships with every release, in **English and Greek**, as HTML pages and as `freedombasic_help.zip`. Press F1 in the IDE.

## macOS (experimental, not released yet)

Freedom BASIC builds and runs on macOS (Apple Silicon and Intel) in automated tests: programs run, and a QB-style window draws text and graphics correctly. Mouse, keyboard, menus and forms are not tested yet because I have no Mac. If you have a Mac and would like to test, please get in touch on Discord.

## Welcome screen (optional)

`welcome.bas` is the start-up screen of the Windows IDE (New, Open, Recent files, Help).

1. Download [`welcome.bas`](welcome.bas).
2. Put it **next to `FreedomBasic64.exe`** (or `FreedomBasic32.exe`), or in a folder named `startup` next to the exe.
3. Start the IDE. The welcome screen opens in its own window.

Without the file the IDE works as usual, just without the welcome screen. To turn it off, delete the file or use "don't show again". You can edit `welcome.bas` freely — it is an ordinary Freedom BASIC program.

## Source code

The source code is private. For access, please get in touch on Discord.

## Community

Questions, bug reports and ideas: **https://discord.gg/PyZCR5UdXD**

## Known issues

**32-bit builds b699, b700 and the first b710: File > Open and File > Save did nothing** (fixed on 2026-11-19).
The 32-bit `FreedomBasic32.exe` of these releases reserved too much stack memory per thread, so the Windows file dialog could not start. The 64-bit version was not affected.
If you use the 32-bit version, please download `FreedomBasic32.exe` again from the **b710** release (the file there has been replaced with a fixed build; its SHA-256 is in the release text). The 32-bit files in b699 and b700 still have the problem.

---

— Guslouk
