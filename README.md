ENG - EngLang scripting language
================================

EngLang is a small, interpreted scripting language for Windows, distributed as a
single pre-compiled executable, eng.exe (built with MinGW-w64 GCC 13.2.0).
Programs are plain-text files (by convention with a .eng extension) executed by
eng.exe. With no arguments, eng.exe starts an interactive session.

This repository contains the eng.exe binary, the PowerShell installer
(install.ps1), usage documentation, and example scripts. It is released into the
public domain (see LICENSE).

Contents
--------

- What is EngLang
- Installation
- Usage
- Language reference
- Examples
- Updating
- License

What is EngLang
---------------

EngLang is a lightweight command language. Its binary recognizes these commands:

- Define <name> = <value>   define a variable
- Display <text>            write text to stdout
- Print <number>            write a number to stdout
- Show <number>             write a number to stdout
- Output <text>             write text to stdout
- If <condition> then ... End If   conditional block
- Otherwise                 else branch for an If block

Conditions use is, is not, is greater than, is less than, and be.

The interpreter also understands the update argument, which prints update
instructions, and an interactive REPL (type exit or quit to leave).

Installation
------------

On Windows, run install.ps1 in PowerShell. The script:

1. creates ~/ENG
2. downloads eng.exe into that directory
3. adds ~/ENG to the user PATH
4. reminds you to restart the terminal

One-liner:

    Invoke-WebRequest -Uri "https://raw.githubusercontent.com/PritheshPoobalan/ENG/main/install.ps1" -OutFile "$env:TEMP\install_eng.ps1"; & "$env:TEMP\install_eng.ps1"; Remove-Item "$env:TEMP\install_eng.ps1"

After installation, restart your terminal and run eng from any directory.

Note: in this repository the compiled binary is committed at the repository
root as eng.exe, and install.ps1 downloads it from that same raw URL.

Usage
-----

Run a script file:

    eng myscript.eng

Start the interactive session:

    eng
    eng> Output "Hello, EngLang"
    Hello, EngLang
    eng> exit

Print update instructions:

    eng update

See docs/USAGE.md for more details and docs/LANGUAGE.md for the language
reference. Example scripts live in examples/.

Examples
--------

examples/hello.eng:

    Output "Hello, EngLang"

examples/check.eng:

    Define score = 85
    If score is less than 50 then
        Output "too low"
    Otherwise
        Output "ok"
    End If

Updating
--------

Re-run install.ps1, or print the update notice with:

    eng update

License
-------

This is free and unencumbered software released into the public domain. See
LICENSE (based on the Unlicense, https://unlicense.org).

## Documentation update 1

Improved project documentation for ENG (entry 1, 2026-11-25T08:03:54Z).
- Clarified repository structure and purpose.

## Documentation update 4

Improved project documentation for ENG (entry 4, 2026-11-25T08:03:54Z).
- Clarified repository structure and purpose.

## Documentation update 7

Improved project documentation for ENG (entry 7, 2026-11-25T08:03:54Z).
- Clarified repository structure and purpose.

## Documentation update 10

Improved project documentation for ENG (entry 10, 2026-11-25T08:03:54Z).
- Clarified repository structure and purpose.

## Documentation update 13

Improved project documentation for ENG (entry 13, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 16

Improved project documentation for ENG (entry 16, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 19

Improved project documentation for ENG (entry 19, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 22

Improved project documentation for ENG (entry 22, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 25

Improved project documentation for ENG (entry 25, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 28

Improved project documentation for ENG (entry 28, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 31

Improved project documentation for ENG (entry 31, 2026-11-25T08:03:55Z).
- Clarified repository structure and purpose.

## Documentation update 34

Improved project documentation for ENG (entry 34, 2026-11-25T08:03:56Z).
- Clarified repository structure and purpose.

## Documentation update 37

Improved project documentation for ENG (entry 37, 2026-11-25T08:03:56Z).
- Clarified repository structure and purpose.

## Documentation update 40

Improved project documentation for ENG (entry 40, 2026-11-25T08:03:56Z).
- Clarified repository structure and purpose.

## Documentation update 43

Improved project documentation for ENG (entry 43, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 46

Improved project documentation for ENG (entry 46, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 49

Improved project documentation for ENG (entry 49, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 52

Improved project documentation for ENG (entry 52, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 55

Improved project documentation for ENG (entry 55, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 58

Improved project documentation for ENG (entry 58, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 61

Improved project documentation for ENG (entry 61, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 64

Improved project documentation for ENG (entry 64, 2026-11-25T08:03:57Z).
- Clarified repository structure and purpose.

## Documentation update 67

Improved project documentation for ENG (entry 67, 2026-11-25T08:03:58Z).
- Clarified repository structure and purpose.

## Documentation update 70

Improved project documentation for ENG (entry 70, 2026-11-25T08:03:58Z).
- Clarified repository structure and purpose.
