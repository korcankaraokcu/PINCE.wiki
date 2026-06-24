***Please note that right now this feature is still in an experimental stage, so most of the feature design might change in the near future. Please bear with us while we iterate on it.***

## Opening the Pointer Scanner
You can open the Pointer Scanner in two ways:
- Right click an entry in the address table and select **Pointer scan for this address**. This opens the scanner and immediately pops up the scan dialog with the address pre-filled
- Right click the empty space in the address table and select **Open pointer scanner**. This opens an empty scanner window where you can start a scan manually

## Pointer Scanner Window
The window title is **Pointer Scanner**. It has a menu bar with two menus and a results table below it.

### File Menu
- **Open** - opens an existing **`.lmptr`** file
- **Save As...** - exports the current results as a plain text file (one pointer chain per line, formatted as **`base -> offset1 -> offset2 -> ...`**). This is not a **`.lmptr`** file, just a text export

### Actions Menu
- **Scan** - opens the scan settings dialog
- **Filter** - opens the filter dialog for comparing two **`.lmptr`** files

The menu bar also shows a path count label in the top right corner with the text **`Pointer paths count: {}`** after loading a map file.

## Scanning
### Scan Settings
The scan dialog (titled **Scan for Pointers**) has these fields:
- **Target Address:** The address you want to find pointer chains to. Pre-filled if you opened the scanner from an address table entry
- **Pointer Map File Path:** Where to save the **`.lmptr`** file. Defaults to **`~/<processname>.lmptr`**
- **Browse:** Button to change the file path
- **Advanced Options:** Checkbox to reveal advanced settings. Leave unchecked unless you know what you're doing

### Advanced Options
- **Scan Scope:** **Basic**, **Normal**, **Read+Write** or **Full** (default: Normal)
- **Endianness:** **Native**, **Little** or **Big** (default: Native)
- **Pointer Size:** **8 Bytes** or **4 Bytes** (default: 8 for 64bits, 4 for 32bits inferior processes)
- **Max Depth:** Maximum number of pointers in a chain (default: 5). Increasing this results in longer scan times and bigger map files
- **Max Positive Offset:** Maximum offset value searched forward (default: 0x800, step: 0x4)
- **Max Negative Offset:** Maximum offset value searched backward (default: 0x0, step: 0x4)
- **Max Results:** Checkbox to cap the number of results. When checked, a spinbox appears (range 1 to 999999999)
- **Module Bases Only:** Checkbox to only search for chains starting from module bases (checked by default)

### Running a Scan
1. Fill in the **Target Address** field if not already filled and change the **Pointer Map File Path** if you want a different path or filename
2. Click **Scan** and wait until the scan is done
3. The scan has two phases: first **Scanning for pointers** then **Resolving pointer paths**. Both show a progress bar
4. When the scan finishes, you'll see **`Pointer scan finished. Found {} valid pointer paths.`**
5. The resulting **`.lmptr`** file should automatically open inside the Pointer Scanner window once you dismiss the success popup

Be warned that increasing the advanced parameters, especially **Max Depth**, will result in longer scan times and bigger pointer map files.

### Stopping a Scan
While a scan is running, the **Scan** button changes to **Scanning** and the **Cancel** button changes to **Stop**. Press **Stop** to cancel the scan. The button then changes to **Stopping** while the scan thread winds down.

## Using Scan Results
The results table shows one row per pointer chain. Columns are:
- **Base Address** - the starting address (module-relative like **`game.exe+0x10`** or absolute like **`0x3000`**)
- **Offset 1**, **Offset 2**, ... - the offsets at each level of the chain. The number of offset columns depends on the maximum depth found across all loaded paths. Shorter chains leave trailing offset cells empty

You can sort by clicking column headers. The path count label in the menu bar shows how many chains are loaded.

### Adding Results to the Address Table
- **Double click** any row to add that single pointer chain to your address table
- Select multiple rows with **Ctrl+Click** or **Shift+Click**, then press **Enter** to add all selected rows at once

Added entries use the pointer chain (base + offsets) as their address expression. The description defaults to **`No Description`**.

## Multiple Scans Filtering
### "I've got a .lmptr file but most of the pointer chains inside do not work after restarting the game!"
Usually one scan is not enough to find all of the pointer chains that are stable and persist after every restart.

The way to find consistent pointer chains is to restart the game after doing a scan and find your value once again with the normal scanning methods. After that, generate a second **`.lmptr`** file following the steps above.

### Filtering Scans
The filter dialog (titled **Compare & Filter Pointers**) has three fields:
- **Previous Map:** Your first (older) **`.lmptr`** file
- **Current Map:** Your newest **`.lmptr`** file
- **New Output Map:** Where to save the filtered result

Each field has a **Browse** button. The **Filter** button is disabled until all three fields are filled.

1. Go back to the Pointer Scanner window and access **Actions -> Filter**
2. Put the two map files in their respective fields: first map file goes into **Previous Map** and the newest map file goes to **Current Map**
3. Choose a new location and name for the new map file which will only contain entries that appear in both files (stable paths)
4. Press **Filter**

When filtering finishes, you'll see **`Pointer filtering finished. Found {} stable pointer paths.`** The new resulting map file should automatically open after you dismiss the success popup.

### Why Is This Important?
Logically, if a pointer chain appears in multiple scans, then it's way more likely for this pointer chain to be permanent or persist through multiple restarts of the game.

You should still have quite a few entries, depending on the size of the **`.lmptr`** file and the game. The only way to figure out which one of these are good is to keep doing scans after every restart and then filtering until you have just a few entries or nothing changes anymore.

You can also simply add these chains in chunks and just play the game for some time checking which ones become invalid over time.

### "I did a filter with 2 .lmptr files and I don't have any result!"
You have to start over using different scan settings, like higher range or bigger depth as the previous pointer chains were not good enough.

### "I still cannot find anything even after changing the settings!"
If you tried tweaking **Advanced Options** and still nothing, then it is possible that there's no valid pointer chain that leads to your address so you might have to tweak your approach in finding this address after restarts.

Maybe try finding the disassembled code that modifies the variable and patch it out permanently, but this is out of scope for this section.