# Using EngLang

This guide describes how to run EngLang scripts and the interactive session.
All examples were checked against the eng.exe binary committed to this
repository.

## Modes

### Interactive mode

Run `eng.exe` with no arguments. The interpreter prints an `eng>` prompt.
Type `exit` or `quit` to leave.

### Script mode

Run `eng.exe your_script.eng` to execute a script file. Scripts use the
`.eng` extension.

### Update mode

Run `eng.exe update` to check for an updated binary. Follow the installer
instructions in docs/INSTALL.md to apply updates.

## Language notes

EngLang is a small interpreted language. Observed language elements include:

- `Print` statement for output
- `If ... then ... End If` conditional blocks
- Variables
- Numeric runtime errors reported as DOMAIN, OVERFLOW, PLOSS, or TLOSS

See docs/LANGUAGE.md for the full command reference.

## Exit behavior

The interpreter exits when the script finishes, when `exit` or `quit` is
typed in interactive mode, or on a syntax or runtime error.

## Examples

- `eng.exe` — interactive mode
- `eng.exe examples/hello.eng` — run a script
- `eng.exe update` — update check

## PATH setup

install.ps1 adds ~/ENG to the user PATH so eng works from any directory. The
change takes effect after you restart the terminal. If eng is not found after
installation, confirm that ~/ENG contains eng.exe and that the directory is in
your user PATH environment variable.

## Error messages

The binary can report:

- Error: Maximum number of variables reached.
- Syntax Error: Invalid condition: <condition>
- Syntax Error: 'If' statement missing 'then'.
- Syntax Error: Unknown command. Line: <line>
- Error opening file
- Math errors reported through _matherr(): DOMAIN, SIGN, OVERFLOW, PLOSS,
  TLOSS, UNDERFLOW, Unknown error.
