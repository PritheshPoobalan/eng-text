# EngLang

EngLang is a small interpreted scripting language distributed as a pre-compiled Windows binary (`eng.exe`). It can run `.eng` script files or start an interactive REPL.

## Features

- Run a script: `eng your_script.eng`
- Interactive mode: run `eng` with no arguments, type `exit` or `quit` to leave
- Update: `eng update` downloads and runs the installer one-liner
- Windows installer: `install.ps1` installs `eng.exe` to `%USERPROFILE%\ENG` and adds it to the user PATH

## Installation (Windows)

Open PowerShell and run:

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/PritheshPoobalan/ENG/main/install.ps1" -OutFile "$env:TEMP\install_eng.ps1"; & "$env:TEMP\install_eng.ps1"; Remove-Item "$env:TEMP\install_eng.ps1"
```

Restart your terminal after installation so the PATH change takes effect.

## Usage

```text
eng [your_script.eng | update]
```

- `eng` — interactive mode
- `eng script.eng` — run the given script file
- `eng update` — update EngLang via the installer

## Files

- `eng.exe` — pre-compiled binary (MinGW-w64 console executable, x86-64)
- `install.ps1` — PowerShell installer for Windows
- `LICENSE` — Unlicense (public domain)

## License

This is free and unencumbered software released into the public domain. See `LICENSE` for details.
