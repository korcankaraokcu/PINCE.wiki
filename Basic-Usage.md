PINCE's workflow is extremely similar to Cheat Engine's as we try to keep the UX similar for consistency. This way people can keep jumping between CE and PINCE without needing to learn 2 different tools, just basic Windows/Linux differences.

Having said that, if you still want a quick overview of PINCE's features and workflow to familiarize yourself, Guided Hacking have made an excellent [video](https://www.youtube.com/watch?v=hUPvk2ejYTk) on YouTube.

If you don't like watching videos for some reason, you can find similar info below in text form.

## Attaching to Processes
Click the top-left monitor icon to spawn a process selection window where you can type the name or PID (Process ID) of the process you want to attach to and select from the list.

Once attached, you can also detach from the process by pressing **Shift+F10** and re-attach back with the same shortcut. You can change this default keybinding in the settings as well.

## Process Pausing
PINCE can do a lot of stuff without needing to manually stop the process, but in case you need to for specific operations (such as register editing) or simply because you want to, you can press **F1 to pause**, **F2 to break** and **F3 to continue** the process. These default keybinds can be changed in settings.

Once the process has been stopped, the title that shows process name and PID will turn red and there'll be a text next to it as **`[stopped]`**.

### What's the difference between pausing and breaking?
The only difference is that PINCE won't update the Memory Viewer screen (causing your disassembly view to jump where the last executed instruction was) when you pause, but it will update when you break.

Basically, use pause to not lose your disassembly location, unless you already bookmarked it.

## The Basic Workflow
The core workflow in PINCE goes like this:
1. **Attach** to the process you want to hack
2. **Scan** for the variable you want to find (health, ammo, money etc.)
3. **Add** found variables to your **address table**
4. **Modify or freeze** their values
5. **Save** your work to a session file so you don't have to scan again next time

For detailed scanning instructions including variable types, scan types, alignment options and endianness settings, check the [Scanning](https://github.com/korcankaraokcu/PINCE/wiki/Scanning) page.

For detailed info about the address table including manual address entry, pointer chains, freezing, descriptions, types, show-as options and session management, check the [Address Table & Sessions](https://github.com/korcankaraokcu/PINCE/wiki/Address-Table-and-Sessions) page.

## Memory Viewer
The Memory Viewer is your main window for advanced reverse engineering. You can open it by clicking the **Memory View** button in the main window. It has four sections:
- **Disassembly** (top left): See the assembly instructions being executed
- **Registers** (top right): Monitor CPU register values
- **Hex Dump** (bottom left): View and edit raw memory bytes
- **Stack** (bottom right): Inspect the call stack

Right clicking in different areas will give you context-specific options. For full details including breakpoints, watchpoints, code modification, bookmarks, tracing and more, check the [Memory Viewer](https://github.com/korcankaraokcu/PINCE/wiki/Memory-Viewer) page.

## Common Hotkeys
Here are some useful default hotkeys:
- **F1**: Pause process
- **F2**: Break process (updates Memory Viewer)
- **F3**: Continue process
- **Ctrl+S**: Save session
- **Ctrl+O**: Open session
- **Shift+F10**: Detach/Reattach from process
- **Delete**: Remove selected address table entries
- **Ctrl+Shift+S**: Toggle speedhack
- **Ctrl+Shift+Up/Down**: Speed up/slow down speedhack

You can change these keybindings in **`Settings -> Hotkeys`**.