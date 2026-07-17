PINCE works a lot like Cheat Engine on purpose. If you already know CE, the main loop is basically the same: attach to something, scan for a value, narrow the results, add the useful address to the table, then edit or freeze it.

The Linux side changes some details though. PINCE uses GDB for debugging features, reads Linux process maps for scans and has Linux/WINE-specific pages for stuff like speedhack, signals, injection and Mono/IL2CPP.

If you prefer video, Guided Hacking made a good PINCE overview here (though it's pretty outdated now, good intro still): [PINCE tutorial on YouTube](https://www.youtube.com/watch?v=hUPvk2ejYTk).

If you prefer text, this page is the short version. It tries to explain where to start and where to go next, not every button in the program.

## Attach or create a process
Click the monitor icon in the top-left of the main window. This opens the process selection window.

From there you can:
- type a process name or PID into the search box
- select a process and click `Open`
- double-click a process to attach
- press `Enter` to open the selected process
- click `Create Process[F1]` to start an executable through PINCE

`Create Process` asks for:
- executable path
- optional arguments
- optional `LD_PRELOAD` path

Use attach when the game/program is already running. Use create process when you want PINCE to launch it, especially if you need startup breakpoints, startup behavior or `LD_PRELOAD`.

Once attached, the scan controls unlock and the title area shows the process name and PID.

You can detach and reattach with `Shift+F10`. That is useful when you want to temporarily release the debugger without closing PINCE.

## The basic scan loop
Most beginner usage is this loop:
1. Attach to the target.
2. Pick the value type, usually `Int32`, `Float32` or `Int(any)` if you are not sure.
3. Enter the current value.
4. Click `First Scan`.
5. Change the value in-game.
6. Enter the new value.
7. Click `Next Scan`.
8. Repeat until there are only a few results.
9. Add likely results to the address table.
10. Edit or freeze the value from the table.

Example with health:
1. Health is `100`, scan for `100`.
2. Take damage, health becomes `73`.
3. Next scan for `73`.
4. Heal to `90`.
5. Next scan for `90`.
6. Test the few remaining results by changing them.

If you do not know the exact value, use an unknown-value scan. Start with `Unknown Value`, then use scan types like `Increased`, `Decreased`, `Changed` or `Unchanged` as the value changes in-game.

The scan page covers the details: [Scanning](https://github.com/korcankaraokcu/PINCE/wiki/Scanning).

## Choosing a value type
A quick starting point:
- health, money, ammo: try `Int32`
- coordinates, speed, timers: try `Float32`
- unknown integer size: try `Int(any)`
- mixed unknown value: try `Any(int, float)`
- text: use one of the string types
- bytes or signatures: use `ByteArray`

Wrong type is one of the most common reasons a scan finds nothing. A value shown as `100` in the UI does not mean the game stores it as a normal 4 bytes integer. It could be float, double, encrypted, scaled, mirrored, server-side or only displayed text.

## Scan scope
The default scan scope is meant to be useful without scanning the whole process.

If you get too many results, narrow normally with `Next Scan` first. If you get no results, then try changing value type, scan type, endianness or scan scope.

Common rough idea:
- `Basic`: smaller and faster
- `Normal`: good default
- `Read+Write`: more writable memory
- `Full`: broadest, slowest and noisiest

For region details and `Manage Scan Regions`, see [Scanning](https://github.com/korcankaraokcu/PINCE/wiki/Scanning).

## Results and address table
Scan results are temporary. The address table is where you keep values you care about.

After a scan, add interesting results to the table. From the table you can:
- edit the value
- freeze it
- change the displayed type or signed/hex representation
- add descriptions
- add manual addresses
- add pointer chains
- group entries
- save everything to a `.pct` session

Freezing is not magic. PINCE repeatedly writes the frozen value at the freeze interval. If the game writes the value again after PINCE does, you may still see it flicker or change. Some values need code modification, pointer work or a better address instead of a simple freeze.

For the full table docs, see [Address Table & Sessions](https://github.com/korcankaraokcu/PINCE/wiki/Address-Table-and-Sessions).

## Saving your work
Use `Ctrl+S` or the disk icon to save a `.pct` session.

A session can save things like:
- address table entries
- groups
- scripts
- bookmarks
- structures
- notes
- process name

A session is not a save-state of the game. It does not save the target process memory. You still need to attach again later, and any plain dynamic addresses may be wrong on the next run.

If an address changes every restart, that is where pointers, pointer scanner results, module-relative addresses or scripts come in.

Useful pages:
- [Pointers](https://github.com/korcankaraokcu/PINCE/wiki/Pointers)
- [Pointer Scanner](https://github.com/korcankaraokcu/PINCE/wiki/Pointer-Scanner)
- [GDB Expressions](https://github.com/korcankaraokcu/PINCE/wiki/GDB-Expressions)
- [Libpince Engine](https://github.com/korcankaraokcu/PINCE/wiki/Libpince-Engine)

## Pausing, breaking and continuing
PINCE can scan and edit many things while the target keeps running. You only need to stop it for debugger-style work, register editing, breakpoints, watchpoints, stepping or when you want the game frozen in place.

Default hotkeys:
- `F1`: pause
- `F2`: break
- `F3`: continue

When the process is stopped, the process title turns red and shows `[stopped]`.

The difference between pause and break is mostly the Memory Viewer behavior:
- `Pause` stops the process without forcing the disassembly view to jump
- `Break` stops the process and updates Memory Viewer to the current execution point

So use `Pause` if you do not want to lose your current disassembly location. Use `Break` if you want to see where the process currently is.

## Memory Viewer
`Memory View` opens the advanced window.

It is where you go for:
- disassembly
- registers
- stack and stacktrace
- hex view
- breakpoints
- watchpoints
- finding what writes, reads or accesses an address
- patching instructions
- NOPing code
- bookmarks
- structures
- library injection
- Mono/IL2CPP tools
- the Libpince Engine

The layout is split into disassembly, registers, hex view and stack areas. Right-click menus matter a lot in this window.

For the full page, see [Memory Viewer](https://github.com/korcankaraokcu/PINCE/wiki/Memory-Viewer).

## Finding what changes a value
If freezing a value is not enough, the next step is usually finding the code that writes it.

Typical flow:
1. Add the value to the address table.
2. Right-click it.
3. Use `Find out what writes this address`.
4. Trigger the value change in-game.
5. Look at the instruction that wrote it.
6. Decide whether to patch the instruction, inspect registers or find the object base from the offset.

If the instruction looks like `[rax+0x10]`, then `rax` is probably some object base and `0x10` is a field offset. That is where structures start becoming useful.

Relevant pages:
- [Search Opcodes & Watchpoints](https://github.com/korcankaraokcu/PINCE/wiki/Search-Opcodes-and-Watchpoints)
- [Modifying Game Code](https://github.com/korcankaraokcu/PINCE/wiki/Modifying-Game-Code)
- [Structures](https://github.com/korcankaraokcu/PINCE/wiki/Structures)

## Speedhack
The main window has an `Enable Speedhack` checkbox and speed value.

Default hotkeys:
- `Ctrl+Shift+S`: toggle speedhack
- `Ctrl+Shift+Up`: increase speed
- `Ctrl+Shift+Down`: decrease speed

Speedhack works by hooking time-related functions. Native Linux targets and WINE/Proton targets are handled differently. Some games use their own timing, server timing or anti-cheat checks, so speedhack is not guaranteed for every target.

Details are here: [Speedhack](https://github.com/korcankaraokcu/PINCE/wiki/Speedhack).

## Useful default hotkeys
Common defaults:
- `F1`: pause process
- `F2`: break process
- `F3`: continue process
- `Ctrl+S`: save session
- `Ctrl+O`: open session
- `Shift+F10`: detach or reattach
- `Delete`: remove selected address table entries
- `Space`: toggle selected freeze checkbox
- `Ctrl+Space`: toggle children
- `Ctrl+B`: browse selected address in Memory Viewer
- `Ctrl+D`: disassemble selected address in Memory Viewer
- `Ctrl+Shift+S`: toggle speedhack
- `Ctrl+Shift+Up`: speedhack faster
- `Ctrl+Shift+Down`: speedhack slower

You can change hotkeys in `Settings -> Hotkeys`.

## What to read next
A decent reading order for new users:
1. [Scanning](https://github.com/korcankaraokcu/PINCE/wiki/Scanning)
2. [Address Table & Sessions](https://github.com/korcankaraokcu/PINCE/wiki/Address-Table-and-Sessions)
3. [Memory Viewer](https://github.com/korcankaraokcu/PINCE/wiki/Memory-Viewer)
4. [Search Opcodes & Watchpoints](https://github.com/korcankaraokcu/PINCE/wiki/Search-Opcodes-and-Watchpoints)
5. [Pointers](https://github.com/korcankaraokcu/PINCE/wiki/Pointers)
6. [Pointer Scanner](https://github.com/korcankaraokcu/PINCE/wiki/Pointer-Scanner)

For specific features, jump straight to the matching page from the sidebar. This page is only meant to get you oriented enough that the rest of the wiki makes sense.