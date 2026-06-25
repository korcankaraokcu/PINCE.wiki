***Please note that right now this feature is still in an experimental stage, so most of the feature design might change in the near future. Please bear with us while we iterate on it.***

## What Is Pointer Scanner For?
Sometimes you find an address but that address stops working after restarting the game.

That's normal. A lot of games allocate things in different places every time they start. So the value you found might be at `0x7f...` now, but after restart it can be somewhere else.

Pointer scanner tries to find a path that leads to that address instead of saving the address directly. If that path starts from somewhere more stable, like a module base, it has a better chance of still working after restart.

You should use pointer scanner when:
- You already found the value with normal scanning
- The address changes after restart / reload
- You want a more permanent address table entry

If you haven't found the value yet, don't start from here. Pointer scanner needs the current address of the value.

## Some Terms
**Target Address** is the current address of the value you want.

**Pointer** is a value in memory that points to another address.

**Offset** is a number added while following a pointer.

**Pointer Chain** is the full path from a base address to your value.

For example, a result can look like this:
```text
game.exe+0x123456 -> 0x18 -> 0x20 -> 0x8
```

PINCE resolves it like this:
1. Read the pointer at `game.exe+0x123456`
2. Add `0x18` and read the pointer there
3. Add `0x20` and read the pointer there
4. Add `0x8`, this is the final value address

The first column in the result table is the base address. The other columns are offsets.

`game.exe+0x123456` type bases are usually better than plain addresses because the module can move after restart and PINCE can still calculate the right place.

## Before Scanning
Attach PINCE to the process and find your value with normal scan first.

Make sure the address is actually the value you care about. Some games keep display copies of values, so changing or tracking the wrong one might look correct for a while then break.

It's also better to scan while the game is not changing too much. Pause the game if possible, stand still, keep the same menu open, etc. The target address should stay valid while the scan is running.

Pointer scan files can get big. They're saved as `.lmptr` files, so choose a path with enough free space if you're doing a large scan.

## Using Pointer Scanner
The following steps should be enough for a first scan:
1. Open the `Pointer Scanner` window by right clicking on the empty space inside the address table and selecting `Open pointer scanner`.

   If you already have a variable in the address table, right click on it and choose `Pointer scan for this address`, then skip to step 3.

2. In `Actions` choose `Scan`. This opens the scan settings dialog.
3. Fill in `Target Address` if it's not already filled.
4. Change `Pointer Map File Path` if you want a different output path or filename.

   Naming files like `health-1.lmptr`, `health-2.lmptr` helps later when filtering.

5. Leave `Advanced Options` unticked for your first scan.
6. Click `Scan` and wait until the scan is done.

PINCE first scans memory for possible pointers, then resolves them into pointer chains. When it finishes, the resulting `.lmptr` file should open automatically after you dismiss the success popup.

## Using Scan Results
You now have a pointer map file. Each row is one pointer chain that reached your target address during this scan.

This doesn't mean every row is good. It only means it worked at the time of scanning.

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
We recommend leaving `Advanced Options` unticked unless you know what you're doing or you have a specific need for them.

Be warned that increasing these parameters, especially depth, can result in longer scan times and bigger pointer map files.

Defaults are roughly:
- Scan scope: `Normal`
- Endianness: `Host`
- Pointer size: chosen from the target process
- Max depth: `5`
- Max positive offset: `0x800`
- Max negative offset: `0`
- Module bases only: enabled
- Max results: disabled

### Scan Scope
This controls which memory regions PINCE looks through.

- `Basic`: heap, stack and executable/module regions
- `Normal`: `Basic` plus anonymous / BSS-like writable regions
- `RW`: every readable and writable region
- `Full`: every readable region, including read-only ones

Start with `Normal`. Try `RW` or `Full` only if you can't find anything useful, because wider scans can be slower and noisier.

### Endianness
This controls how pointer bytes are read.

Leave it as `Host` unless you know the target stores pointers in a different byte order.

### Pointer Size
This is normally picked from the target process.

- 64-bit process: `8 Bytes`
- 32-bit process: `4 Bytes`

You usually don't need to touch this.

### Max Depth
This is how many offsets a chain can have.

Higher depth can find longer chains, but it also makes the scan much heavier. If the default finds nothing, try `6` first instead of jumping to a very high value.

### Max Positive Offset
This is the biggest positive offset allowed between pointer steps. Default is `0x800`.

If the game has large structures and the default scan finds nothing good, try `0x1000` or `0x2000`.

### Max Negative Offset
This allows offsets that go backwards. Default is `0`, so negative offsets are disabled.

Most of the time you can leave this alone. Try it only if you have a reason to believe the pointer path needs negative offsets.

### Max Results
This stops the scan after a fixed number of results.

It's useful for quick tests, but it can also stop before finding a good chain. For proper scans, it's usually better to leave it disabled.

### Module Bases Only
This keeps chains that start from module bases such as `game.exe+0x123456`.

Keep it enabled if possible. These are usually more useful after restart. Disable it only when you can't find anything and want to allow absolute heap / stack bases too.

## Common Problems
### "I did a filter with 2 `.lmptr` files and I don't have any result!"

You probably need to start over with different scan settings.

Try:
- Larger `Max Positive Offset`, like `0x1000`
- Bigger `Max Depth`, like `6`
- Wider `Scan Scope`, like `RW`
- Disabling `Module Bases Only` as a last resort

Also make sure both scans were for the same actual value. If the first scan was health and the second one was only a display copy, filtering won't help.

### "The scan is too slow or the file is too big!"
Try:
- Keep `Module Bases Only` enabled
- Use `Normal` or `Basic` scan scope
- Lower `Max Depth`
- Lower `Max Positive Offset`
- Use `Max Results` only for quick testing

### "The chain works until restart, then it becomes `??`!"
This is the main reason filtering exists.

Restart the game, find the value again, create another scan and filter it with the previous one. Repeat this until only more stable chains remain.

### "I still cannot find anything even after changing the settings!"
If you tried tweaking `Advanced Options` and still get nothing useful, it might mean there's no simple pointer chain that leads to your address.

At that point you may need a different approach. For example, find the disassembled code that modifies the variable and patch it out permanently, but that's out of scope for this section.