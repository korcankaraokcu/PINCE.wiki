## What are init files?
There are four files found in **`~/.config/PINCE/`** that PINCE uses to control startup and attach behaviour. These files are auto-created (as empty files) on startup if they don't exist already.

You can use these to customize your reverse engineering environment or even have PINCE run [libpince](https://korcankaraokcu.github.io/PINCE/modules.html) scripts.

Note that PINCE launches GDB with the **`--nx`** flag, which means standard GDB init files like **`~/.gdbinit`** are **not** loaded. You should use PINCE's own init files instead.

The four files are:
- **`~/.config/PINCE/gdbinit`** - GDB commands, run once on startup
- **`~/.config/PINCE/gdbinit_after_attach`** - GDB commands, run on startup and after every attach
- **`~/.config/PINCE/pinceinit.py`** - Python script, run once on startup
- **`~/.config/PINCE/pinceinit_after_attach.py`** - Python script, run after every attach

The **`gdbinit`** and **`gdbinit_after_attach`** files run inside GDB so they can use GDB commands and syntax. The **`pinceinit.py`** and **`pinceinit_after_attach.py`** files run on the PINCE side as regular Python scripts, not inside GDB, so they cannot use **`gdb.execute()`** but they can import and use libpince directly.

## gdbinit
This file is sourced once when PINCE boots up (during GDB initialization). You can use this file to change GDB options for the session, setup variables or even create your own GDB commands to call them later from within PINCE.

You can check out GDB's documentation [here](https://sourceware.org/gdb/onlinedocs/gdb/Sequences.html) on how to make your own commands and other useful information.

## gdbinit_after_attach
This file is sourced both on startup and every time you attach to a process (or create one). Ideally you would put process specific options and custom variables here to make sure they're refreshed whenever you change processes.

For making custom commands that you would use often, it would be better to place them in [gdbinit](#gdbinit) since that one is only sourced once.

In addition to sourcing this file, PINCE also applies these GDB settings on every init:
- **`set disassembly-flavor intel`**
- **`set case-sensitive auto`**
- **`set code-cache off`**
- **`set stack-cache off`**

## pinceinit.py
This file can be used to create your own [libpince](https://korcankaraokcu.github.io/PINCE/modules.html) scripts and functions. Libpince is written in Python so this file will also require Python instead of the GDB syntax in the other files.

Libpince has additional capability over GDB, like pointer scanning or improved variable scanning through integrated libraries, amongst other things, which you can leverage with this file.

The most likely use case would be creating functions tailored to your workflow which you can call inside our [libpince engine](https://github.com/korcankaraokcu/PINCE/wiki/Libpince-Engine) editor, instead of having to rewrite these functions there on each session.

You can always revisit libpince documentation by going to the Memory Viewer window and then clicking on **`Help -> Libpince`**.

## pinceinit_after_attach.py
The same as above but this will only be called after attaching to a process.

This is the file you should use if you want automatic scripts that perform work or analyze the process you attach to, for example doing an array of bytes scan for a specific pattern and then modifying it upon attach.