EngLang usage guide
===================

This guide describes how to run EngLang scripts and the interactive session.
All examples were checked against the eng.exe binary committed to this
repository.

Running a script file
---------------------

Save an EngLang program in a plain-text file, conventionally with a .eng
extension, then pass it to eng.exe:

    eng examples/hello.eng

If the file cannot be opened, eng.exe prints:

    Error opening file

Interactive session
-------------------

Run eng with no arguments to start the REPL:

    eng
    EngLang Interactive Mode (Type 'exit' or 'quit' to leave)
    eng>

At the eng> prompt, enter commands one line at a time. Leave the session with
exit or quit:

    eng> exit
    Exiting EngLang Interactive Mode.

Entering an unknown command prints:

    Syntax Error: Unknown command. Line: <line>

The update argument
-------------------

    eng update

prints the update instructions embedded in the binary, which point at the
installer script on the default branch.

PATH setup
----------

install.ps1 adds ~/ENG to the user PATH so eng works from any directory. The
change takes effect after you restart the terminal. If eng is not found after
installation, confirm that ~/ENG contains eng.exe and that the directory is in
your user PATH environment variable.

Error messages
--------------

The binary can report:

- Error: Maximum number of variables reached.
- Syntax Error: Invalid condition: <condition>
- Syntax Error: 'If' statement missing 'then'.
- Syntax Error: Unknown command. Line: <line>
- Error opening file
- Math errors reported through _matherr(): DOMAIN, SIGN, OVERFLOW, PLOSS,
  TLOSS, UNDERFLOW, Unknown error.
