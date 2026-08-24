***Please note that right now this feature is still in an experimental stage, so most of the feature design might change in the near future. Please bear with us while we iterate on it.***

_This page starts from pointer scanning itself. If pointers don't make sense yet, read [Pointers](https://github.com/korcankaraokcu/PINCE/wiki/Pointers) first._

## Using Pointer Scanner
First scan:
1. Open the `Pointer Scanner` window by right clicking on the empty space inside the address table and selecting `Open pointer scanner`.

   If you already have a variable in the address table, right click on it and choose `Pointer scan for this address`, then skip to step 3.

2. In `Actions` choose `Scan`. This opens the scan settings dialog.
3. Fill in `Target Address` if it's not already filled.
4. Change `Pointer Map File Path` if you want a different output path or filename.

   Naming files like `health-1.lmptr`, `health-2.lmptr` helps later when filtering.

5. Leave `Advanced Options` unticked for your first scan.
6. Click `Scan` and wait until the scan is done.

PINCE first scans memory for possible pointers, then resolves them into pointer chains. When it finishes, the resulting `.lmptr` file should open automatically after you dismiss the success popup.

You can also save the resulting map file as a text file by using `File -> Save As`, but be warned that Pointer Scanner window won't open these files for reading, only `.lmptr`.

## Using Scan Results
You now have a pointer map file. Each row is one pointer chain that reached your target address during this scan.

This doesn't mean every row is good. It only means it worked at the time of scanning.

The first column is the base address. The other columns are offsets.

You can double click a row to add it to the current address table.

You can also select multiple rows with Ctrl+Click or Shift+Click, then press Enter to add multiple rows at once.

After adding a result, check if the value updates correctly. If it works now but fails after restarting the game, that's expected for a lot of first scan results. You need filtering for that.

## Why One Scan Is Usually Not Enough
One scan can find a lot of pointer chains that only work by coincidence.

They can break after:
- Restarting the game
- Loading another save
- Changing map / level
- Going back to main menu
- The game allocating memory in a different order

The usual way to find better chains is to do multiple scans and filter them.

## Multiple Scans Filtering
Usually one scan is not enough to find pointer chains that stay valid after every restart.

The way to find more stable chains is:
1. Do your first scan and save the `.lmptr` file
2. Restart the game or reload the situation you care about
3. Find the same value again with normal scanning
4. Do another pointer scan for the new address
5. Filter the old and new maps

Filtering keeps only pointer chains that appear in both files. If a chain survives multiple scans, it's more likely to be useful.

### Filtering Scans
1. Go back to the `Pointer Scanner` window and access `Actions -> Filter`.
2. Put the older map file in `Previous Map`.
3. Put the newest map file in `Current Map`.
4. Choose a new path for `New Output Map`.
5. Press `Filter`.

The new resulting map file should automatically open after you dismiss the success popup. It will contain only chains that appeared in both input files.

You can repeat this:
1. Restart / reload again
2. Find the value again
3. Create another `.lmptr` file
4. Filter it against your latest filtered map

Keep doing that until you have only a few results left or filtering doesn't reduce the list much anymore.

## Testing The Results
If you still have lots of rows, don't add all of them to the table at once.

Add a small bunch, play for a bit and see which ones survive. Remove anything that turns into `??`, stops updating or points to a wrong value.

Good things to test:
- Restart the game
- Load a save
- Change level / map
- Die and respawn
- Go back to main menu then load again

## Advanced Options
Leave `Advanced Options` unticked unless you know what you're doing or need to change something.

Increasing these parameters, especially depth, can result in longer scan times and bigger pointer map files.

Defaults:
- Scan scope: `Normal`
- Endianness: `Host`
- Pointer size: chosen from the program being debugged
- Max depth: `5`
- Max positive offset: `0x800`
- Max negative offset: `0`
- Last offset: disabled
- Module bases only: enabled
- Max results: disabled

### Scan Scope
This controls which memory regions PINCE looks through.

- `Basic`: readable and writable heap, stack and mappings belonging to the main executable image.
- `Normal`: `Basic` plus readable and writable anonymous (BSS-like) mappings.
- `Read+Write`: every readable and writable region.
- `Full`: every readable region, including read-only code and data.

Start with `Normal`. Try `Read+Write` or `Full` only if you can't find anything useful, because wider scans can be slower and noisier.

### Endianness
This controls how pointer bytes are read.

Leave it as `Host` unless you know the target stores pointers in a different byte order.

### Pointer Size
This is normally picked from the effective bitness of the program being debugged.

- 64 bits program: `8 Bytes`
- 32 bits program: `4 Bytes`

For example, a 32 bits Windows game running inside a 64 bits New-WoW64 WINE host uses `4 Bytes`. You don't need to change this most of the time.

### Max Depth
This is how many offsets a chain can have.

Higher depth can find longer chains, but it also makes the scan much heavier. If the default finds nothing, try `6` first instead of jumping to a very high value.

### Max Positive Offset
This is the biggest positive offset allowed between pointer steps. Default is `0x800`.

If the game has large structures and the default scan finds nothing good, try `0x1000` or `0x2000`.

### Max Negative Offset
This allows offsets that go backwards. Default is `0`, so negative offsets are disabled.

Most of the time you can leave this alone. Try it only if you have a reason to believe the pointer path needs negative offsets.

### Last Offset
This is disabled by default but when enabled, only chains whose last hop uses that offset value are kept.

This is useful when you already know where the value sits inside its object. For example, if `Find out what writes to this address` showed the value being written through something like `[rax+0x18]`, then `0x18` is the last offset for the value you're interested in and the scan can throw away every chain that ends with something else.

If you're unsure about the last offset you need, leave this option disabled as you might throw away the chain you might've needed.

### Max Results
This stops the scan after a fixed number of results.

It's useful for quick tests, but it can also stop before finding a good chain. For proper scans, leave it disabled.

### Module Bases Only
This restricts the first pointer location to a recognized module and stores it as a module-relative expression such as `game.exe+0x123456`. The offset is relative to the module's logical load base, not `game.exe[0]`, which is the start of its first raw memory mapping. See [GDB Expressions](https://github.com/korcankaraokcu/PINCE/wiki/GDB-Expressions#module--offset) for the distinction.

Keep it enabled if possible. These are more useful after restart. Disable it only when you can't find anything and want to allow absolute heap / stack bases too.

For WINE/Proton targets, PINCE recognizes the mapped Windows `.exe` as a module, including older DEP-disabled games whose PE image mappings may be merged. Pointer scans can therefore produce paths based on the real game executable instead of only `wine-preloader`.

Pointer map files currently identify modules by basename. If two different mapped files have the same basename, PINCE cannot tell which one a pointer-map row means and leaves that row unresolved instead of guessing. Modules with unique basenames are unaffected.

## Common Problems
### "I did a filter with 2 `.lmptr` files and I don't have any result!"
You probably need to start over with different scan settings.

Try:
- Larger `Max Positive Offset`, like `0x1000`
- Bigger `Max Depth`, like `6`
- Wider `Scan Scope`, like `Read+Write`
- Turning `Last Offset` off if you had it on or double checking that the offset is correct.
- Disabling `Module Bases Only` as a last resort

Also make sure both scans were for the same actual value. If the first scan was health and the second one was only a display copy, filtering won't help.

### "The scan is too slow or the file is too big!"
Try:
- Keep `Module Bases Only` enabled
- Use `Normal` or `Basic` scan scope
- Lower `Max Depth`
- Lower `Max Positive Offset`
- Set `Last Offset` if you already know the field offset inside the object
- Use `Max Results` only for quick testing
### "The chain works until restart, then it becomes `??`!"
This is the main reason filtering exists.

Restart the game, find the value again, create another scan and filter it with the previous one. Repeat this until only more stable chains remain.

### "I still cannot find anything even after changing the settings!"
If you tried tweaking `Advanced Options` and still get nothing useful, it might mean there's no simple pointer chain that leads to your address.

At that point you may need a different approach. For example, find the disassembled code that modifies the variable and patch it out permanently, but that's out of scope for this section.