## What are init files?
There are two sets of files found in `~/.config/PINCE` that PINCE uses to control startup and attach behaviour.

You can use these to customize your reverse engineering environment or even have PINCE run [libpince](https://korcankaraokcu.github.io/PINCE/modules.html) scripts.

## GDBINIT
This file is called upon GDB initialization, which happens when PINCE boots up.
You can use this file to change GDB options for the session, setup variables or even create your own GDB commands to call them later from within PINCE.

You can check out GDB's documentation [here](https://sourceware.org/gdb/onlinedocs/gdb/Sequences.html) on how to make your own commands and other useful information.

## GDBINIT_AFTER_ATTACH
This is very similar to GDBINIT above except it will be called only when you attach to a process. Ideally you would put process specific options and custom variables here to make sure they're refreshed whenever you change processes.

For making custom commands that you would use often, it would be better to place them in [GDBINIT](https://github.com/korcankaraokcu/PINCE/wiki/Init-Files#gdbinit).

## PINCEINIT
This file can be used to create your own [libpince](https://korcankaraokcu.github.io/PINCE/modules.html) scripts and functions. Libpince is written in Python so this file will also require Python instead of the GDB syntax in the other files.

Libpince has additional capability over GDB, like pointer scanning or improved variable scanning through integrated libraries, amongst other things, which you can leverage with this file.

The most likely use case would be creating functions tailored to your workflow which you can call inside our [libpince engine](https://github.com/korcankaraokcu/PINCE/wiki/Libpince-Engine) editor, instead of having to rewrite these functions there on each session.

You can always revisit libpince documentation by going to the Memory Viewer window and then clicking on **Help**->**Libpince**.

## PINCEINIT_AFTER_ATTACH
The same as above but this will only be called after attaching to a process.

This is the file you should use if you want automatic scripts that perform work or analyze the process you attach to, for example doing an array of bytes scan for a specific pattern and then modifying it upon attach.