EngLang language reference
==========================

This reference describes the commands recognized by eng.exe. All examples were
checked against the binary committed to this repository.

Commands
--------

Define <name> = <value>

    Defines a variable. Variables can be referenced in If conditions.

    Define score = 85

Display <text>

    Writes text to stdout. The argument is written literally.

    Display "Hello, EngLang"

Print <number>

    Writes a number to stdout.

    Print 42

Show <number>

    Writes a number to stdout.

    Show 9

Output <text>

    Writes text to stdout. The argument is written literally.

    Output "Hello, EngLang"

If <condition> then

    Starts a conditional block. The block ends with End If.

Otherwise

    Else branch for the most recent If block.

End If

    Ends an If block.

Conditions
----------

A condition compares a variable with a value using one of:

- is
- is not
- is greater than
- is less than
- be

Example:

    Define score = 85
    If score is less than 50 then
        Output "too low"
    Otherwise
        Output "ok"
    End If

Interactive mode
----------------

Running eng without arguments starts the REPL:

    EngLang Interactive Mode (Type 'exit' or 'quit' to leave)
    eng>

Type exit or quit to leave.

Invoking eng with update prints update instructions instead of running a
program:

    eng update

Notes
-----

- The binary reports Syntax Error: Unknown command for input it does not
  recognize.
- Define has a maximum variable count; exceeding it reports Error: Maximum
  number of variables reached.
- Math errors are reported through the MinGW _matherr handler (DOMAIN, SIGN,
  OVERFLOW, PLOSS, TLOSS, UNDERFLOW, Unknown error).
