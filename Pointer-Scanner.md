***Please note that right now this feature is still in an experimental stage, so most of the feature design might change in the near future. Please bear with us while we iterate on it.***

## Using Pointer Scanner
The following steps outlined below will help you in learning how to use PINCE's included pointer scanning feature:
1. Open up the **`Pointer Scanner`** window by right clicking on the empty space inside the address table and selecting **`Open pointer scanner`**.
 - If you already have a variable you want to scan for in the address table, just right click on it and choose **`Pointer scan for this address`**, then skip to step 3.
2. In **`Actions`** choose **`Scan`** which will pop up the scan settings dialog.
3. Fill in the **`Target Address`** field if not already filled and change the **`Pointer Map File Path`** (which points to user home by default) if you want a different path or filename.
 - Scan default options can be seen in the greyed out area below but can be changed by ticking **`Advanced Options`**.
 - We recommend leaving **`Advanced Options`** unticked unless you know what you're doing or you have a specific need for them.
 - ***Be warned though that increasing these parameters, especially Depth, will result in longer scan times and bigger pointer map files***.
4. Click **`Scan`** and wait until the scan is done.
5. The resulting **`.lmptr`** file should automatically open inside the **`Pointer Scanner`** window once you dismiss the success popup.

### Using Scan Results
Congratulations, you now have a pointer chain map file that ultimately points to your value address, where each row is a single chain.

You can simply double click on a row to add it to your current address table.

You can also select multiple rows (either with Ctrl+Click or Shift+Click) and then press Enter to add multiple rows at once to your address table.

## Multiple Scans Filtering
### "I've got a `.lmptr` file but most of the pointer chains inside do not work after restarting the game!"
Usually one scan is not enough to find all of the pointer chains that are stable and persist after every restart.

The way to find consistent pointer chains is to restart the game after doing a scan and find your value once again with the normal scanning methods. After that, generate a second **`.lmptr`** file following the steps above.

### Filtering Scans
1. Go back to the **`Pointer Scanner`** window and access **`Actions -> Filter`**.
2. Put the two map files in their respective fields: first map file goes into **`Previous Map`** and the newest map file goes to **`Current Map`**.
3. Choose a new location and name for the new map file which will only contain entries that appear in both files (stable paths).
4. Press on Filter.

The new resulting map file should automatically open after you dismiss the success popup which will contain pointer chains that only appear in both files.

### Why Is This Important?
Logically, if a pointer chain appears in multiple scans, then it's way more likely for this pointer chain to be permanent or persist through multiple restarts of the game.

You should still have quite a few entries, depending on the size of the **`.lmptr`** file and the game. The only way to figure out which one of these are good is to keep doing scans after every restart and then filtering until you have just a few entries or nothing changes anymore.

You can also simply add these chains in chunks and just play the game for some time checking which ones become invalid over time.

### "I've did a filter with 2 `.lmptr` files and I don't have any result!"
You have to start over using different scan settings, like higher range or bigger depth as the previous pointer chains were not good enough.

### "I still cannot find anything even after changing the settings!"
If you tried tweaking with **`Advanced Options`** and still nothing, then it is possible that there's no valid pointer chain that leads to your address so you might have to tweak your approach in finding this address after restarts.

Maybe try finding the [disassembled code that modifies the variable and patch it out permanently](https://github.com/korcankaraokcu/PINCE/wiki/Modifying-Game-Code), but this is out of scope for this section.