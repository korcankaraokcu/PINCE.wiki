The scan panel is where you find normal values in memory. Health, ammo, money, timers, coordinates, item counts, that sort of thing.

The usual idea is simple:
1. Search for a value
2. Change that value in the game
3. Search again using the new value or how it changed
4. Repeat until only a few results are left
5. Add the good looking ones to the address table and test them

Most failed scans are not because the scanner is broken. It is usually the wrong value type, the game showing a rounded value, the value being stored somewhere weird or the scan scope being too small.

## Basic Scan Loop
Start with something visible if you are new to this. Ammo is better than health because you can usually change it by exactly `1` whenever you want.

Example with ammo:
1. Attach to the game
2. Set `Value Type` to `Int32`
3. Set `Scan Type` to `Exact`
4. Enter the current ammo value, for example `30`
5. Click `First Scan`
6. Spend one bullet in the game
7. Enter the new value, for example `29`
8. Click `Next Scan`
9. Repeat until the result count is small
10. Double click likely addresses to add them to the address table
11. Change or freeze them and see which one actually affects the game

After the first scan, `First Scan` becomes `New Scan`. Clicking `New Scan` throws away the current scan and starts over.

Pressing `Enter` in the value field runs the next sensible scan. Before the first scan it starts a first scan, after that it runs `Next Scan`. `Ctrl+Enter` starts a new scan.

## First Scan vs Next Scan
`First Scan` creates the first result list. It searches the selected memory regions and stores every address that matches.

`Next Scan` filters that existing result list. It does not search the whole process from scratch, it checks the previous matches and keeps only the ones that still fit.

That is why the first scan can return millions of results but later scans get much faster.

`Undo Scan` goes back one scan step. Useful when you picked the wrong next scan type or changed the game value in a bad way. It becomes available only after a successful `Next Scan`.

`Cancel Scan` asks the scanner to stop the current scan. This is mainly useful for huge first scans, `Full` scans or bad `ByteArray` searches.

## Picking a Value Type
`Value Type` decides how PINCE reads the bytes it finds.

For most normal game values:
- Start with `Int32` for whole numbers like ammo, money, levels, item counts and health shown as `100`
- Try `Float32` for coordinates, speed, timers, bars, percentages and values that feel smooth
- Try `Int16` or `Int8` for small old games, emulators, flags and compact structs
- Try `Int64` for very large counters or games that store everything as 64-bit values
- Use `Int(any)` if you know it is an integer but not the size
- Use `Float(any)` if you know it is a float but not whether it is 32-bit or 64-bit
- Use `Any(int, float)` if you really have no idea, but expect more results
- Use `String` for text
- Use `ByteArray` for raw byte patterns, usually code or known binary data

The default `Int32` is a good first guess. Do not jump straight to `Any(int, float)` unless you need it. It can find more stuff but that also means more junk to filter.

After the first scan, `Value Type` is locked until `New Scan`. Changing the type would make the old result list meaningless, so PINCE resets the scan when you do it before starting.

## Picking a Scan Type
`Scan Type` decides how PINCE compares memory against your input or against the previous scan.

For first scans:
- `Exact` finds values equal to what you typed
- `Not` finds values that are not equal to what you typed
- `Less Than` finds values below your input
- `More Than` finds values above your input
- `Between` uses both value fields as a range
- `Unknown Value` takes a snapshot without needing a value

For next scans:
- `Exact` keeps values that now equal what you typed
- `Not` keeps values that now do not equal what you typed
- `Increased` keeps values that went up since the previous scan
- `Increased by` keeps values that went up by the amount you typed
- `Decreased` keeps values that went down since the previous scan
- `Decreased by` keeps values that went down by the amount you typed
- `Less Than` keeps values below your input
- `More Than` keeps values above your input
- `Between` keeps values inside the range
- `Changed` keeps anything that changed
- `Unchanged` keeps anything that stayed the same

For `String` and `ByteArray`, next scans only support `Exact`. First scans support `Exact` and `Unknown Value`.

## Unknown Value Scans
Use `Unknown Value` when the game does not show the number. For example hidden stamina, suspicion meters, internal timers or a charge value behind a bar.

The first `Unknown Value` scan does not need an input. PINCE takes a snapshot of matching memory and waits for you to narrow it down.

A typical hidden value scan looks like this:
1. Start with `Unknown Value`
2. Make the value go up in the game
3. Use `Increased`
4. Make the value go down
5. Use `Decreased`
6. Wait without changing it
7. Use `Unchanged`
8. Repeat until the result list is manageable

`Changed` is useful when you know something happened but not the direction. `Unchanged` is useful to throw away noisy values while you keep the game state stable.

## Values That Lie
Games do not always store the number exactly as it appears on screen.

Some common cases:
- The UI says `100` but memory stores `99`, `100.0`, `0.75`, `7500` or a pointer to an object that contains the real value
- The UI rounds a float, so `12.5` on screen might be `12.483921` in memory
- Health bars often store a float ratio like `0.0` to `1.0`
- Money might be split into multiple values, cached for display or checked by server code
- Some games encrypt or obfuscate important values

If `Exact` does not work, try `Unknown Value` with `Increased` and `Decreased`. If an integer scan fails for a bar or physics value, try `Float32`.

## Scan Scope
`Scan Scope` controls which memory regions are searched.

The options are:
- `Basic`: readable and writable heap, stack and mappings belonging to the main executable image. Fastest, but can miss values.
- `Normal`: `Basic` plus readable and writable anonymous (BSS-like) mappings. This is the default and usually the best starting point.
- `Read+Write`: all readable and writable memory regions. Slower, but catches more normal variables.
- `Full`: all readable memory regions, including read-only code and data. Slowest and usually overkill for normal values.

Start with `Normal`. If the value is not found, try `Read+Write`. `Full` is mostly useful when you know what you are doing, for example some `ByteArray` searches.

Changing `Scan Scope` resets the scan. After the first scan it is locked until `New Scan`.

For WINE/Proton targets, PINCE recognizes the mapped Windows `.exe` as the main executable instead of treating only `wine-preloader` as the game. This also covers older DEP-disabled games whose PE image mappings may be merged, so the writable parts of the real game image can participate in `Basic` and `Normal` scans.

## Manage Scan Regions
`Manage Scan Regions` shows the regions that will be scanned. Checked regions are removed from the current scan.

This is useful when you want to:
- Skip huge mapped files
- Ignore regions that clearly cannot contain the value
- Focus on a specific module or memory area
- Make a slow scan less painful

The dialog shows things like region id, start address, size, type, load address, permissions and file path. `Invert Selection` flips what is selected.

Region exclusions persist across `New Scan`. To restore every region, reopen `Manage Scan Regions` and click `Reset Regions`. Changing `Scan Scope` also clears the exclusions.

## Endianness
`Endianness` controls byte order for multi-byte values.

The options are:
- `Host`: use your system byte order. On normal x86/x64 Linux this is little endian
- `Little`: force little endian
- `Big`: force big endian

Use `Host` unless you have a reason not to. `Big` is mostly for emulators, file-like data, network-style data or targets that store values in big endian.

`Endianness` can only be changed before the first scan. Click `New Scan` to unlock it.

## Alignment
`Alignment` filters which addresses are checked.

The options are `Auto`, `1`, `2`, `4`, `8` and `16`.

Normal values are often aligned. A 4 bytes integer is often at an address divisible by `4`, an 8 bytes value is often at an address divisible by `8`. Alignment makes scans faster and cuts down junk results.

`Auto` is the normal choice. Use `1` if you suspect the value is packed into an odd address or if you are searching bytes.

`Alignment` can only be changed before the first scan. Click `New Scan` to unlock it.

## Hex Input
`Hex` changes integer input from decimal to hexadecimal.

With `Hex` checked, `FF` and `0xFF` both mean `255`. Negative hex works too, for example `-10` means `-0x10` when hex mode is on.

`Hex` is only available for integer value types. It is mostly useful when you are working from disassembly, offsets, flags or raw memory values.

## ByteArray Searches
`ByteArray` searches bytes instead of typed numbers.

Input is written as two hex characters per byte:
```text
48 8B 05 11 22 33 44
```

You can use `??` as a wildcard:
```text
48 8B ?? ?? ?? 89
```

This is useful for AOB-style searches where part of the pattern changes between launches. For code patterns, the Memory Viewer and Libpince Engine are usually the next step after you find the bytes.

## Search Results
After a scan, results appear with:
- `Address`: where the value was found
- `Value`: the live value currently read from that address
- `Previous`: the value captured by the latest completed scan step

The two values can differ if the target changes memory after the scan, and `Value` continues updating while the result is visible.

PINCE may find more matches than it displays. The table shows up to `5000` rows, while the match count label still tells you the real count. Keep scanning until the count is small enough to test properly.

Double click a result to add it to the address table.

Right click results for common actions:
- `Copy Address`: copy the selected address or addresses
- `Browse this memory region`: open the Memory Viewer hex view around that address
- `Disassemble this address`: open the Memory Viewer disassembly around that address
- `Delete selection`: remove selected results from the scan list

Green addresses are static according to PINCE. Static addresses are often nicer than heap addresses, but they can still be display copies or temporary values, so always test them.

## Testing Results
Finding an address is not the end. You still need to check if it is the real one.

Good tests:
- Change the value in the address table and see if the game changes
- Freeze it and see if the game stops changing it
- Let the game change it again and see if the address table updates
- Restart the level or reload the save and see if it still makes sense

Bad signs:
- The value changes in PINCE but not in the game
- The game changes once then snaps back
- The address stops updating after a menu, loading screen or death
- Freezing it breaks unrelated things

If an address works only until restart, read the [[Pointers]] page next. If you need to find the code changing it, use [[Search Opcodes & Watchpoints|Search-Opcodes-and-Watchpoints]] from the address table.

## When Scans Fail
Try these before assuming the value cannot be found:
- Switch between `Int32` and `Float32`
- Use `Unknown Value` instead of `Exact`
- Use `Increased` and `Decreased` instead of typing the exact displayed number
- Change `Scan Scope` from `Normal` to `Read+Write`
- Set `Alignment` to `1` if the value might be packed
- Check if the game is online or server authoritative
- Pause the game or keep the value stable while scanning
- Scan for a nearby value, like current ammo instead of max ammo

Sometimes the value you want is not the value you should edit. For example, editing health might do nothing because the game recalculates it from stats. In those cases, finding what writes to the value is usually more useful than fighting the scan forever.

If the scan itself fails, PINCE shows the error in a dialog and restores the scan controls. A failed first scan returns to `First Scan` mode instead of leaving the panel stuck halfway through a scan.