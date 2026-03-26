***Please note that right now this feature is still in an experimental stage, so most of the feature design might change in the near future. Please bear with us while we iterate on it.***

## Using Pointer Scanner
The following steps outlined below will help you in learning how to use PINCE's included pointer scanning feature:
1. Open up the **Pointer Scanner** window by right clicking on the empty space inside the address table and selecting "**Open pointer scanner**".
 - If you already have a variable you want to scan for in the address table, just right click on it and choose "**Pointer scan for this address**", then skip to step 3.
2. In **Actions** choose **Scan** which will pop up the scan settings dialog.
3. Fill in the **Address** field if not already filled and change the **File Path** (which points to current working directory by default) if you want a different path or filename.
 - We recommend leaving the optional parameters as default unless you know what you're doing or you have a specific need for them.
 - **Scan Range** and **Depth** have a good default set in them, but you can increase them if you don't find a consistent pointer chain.
 - ***Be warned though that increasing those two, especially Depth, will result in longer scan times and bigger scandata files***.
4. Click **Scan** and wait for the dialog to disappear which will signal that the scan is done.
5. You can now open the resulting **`.scandata`** file inside the **Pointer Scanner** window by clicking on **File**->**Open**.
 - You can also sort this list of pointer chains if you wish to by pressing on the **Sort** button.

### Interpreting Scan Results
Congratulations, you now have a pointer chain scandata that ultimately points to your value address, where each line is a single chain.

You can now input one of these in the **Add Address Manually** dialog:
1. Open up the dialog by pressing on the button with the same name in the Main Window.
2. Check the **Pointer** checkbox to make the pointer fields appear.
3. Taking the following example, **`kmines[4]+2C8->248->18->60`**, input the fields like so:
- Base Address: **`kmines[4]+2C8`**
- Offset 1: **`0x248`** ***(offset fields grow upwards so the first offset is at the bottom, press on **Add Offset** if you need more)***
- Offset 2: **`0x18`**
- Offset 3: **`0x60`**

## Multiple Scans Filtering
### "I've got a `.scandata` file but most of the pointer chains inside do not work after restarting the game!"
Usually one scan is not enough to find all of the pointer chains that are stable and persist after every restart.

The way to find consistent pointer chains is to restart the game after doing a scan and find your value once again with the normal scanning methods. After that, generate a second **`.scandata`** file following the steps above.

### Filtering Scans
1. Go back to the **Pointer Scanner** window and access **`Actions->Filter`**.
2. Put the two files in their respective fields.
3. Press on Filter.

This will clear out any remaining text inside the **Pointer Scanner** window and then display the pointer chains that appear in both of the scans.
Optionally, you can also press on the **`Sort`** button to sort the results and then save it as a new **`.scandata`** file using **`File->Save As...`** for later access.

### Why Is This Important?
Logically, if a pointer chain appears in multiple scans, then it's way more likely for this pointer chain to be permanent or persist through multiple restarts of the game.

You should still have quite a few entries, depending on the size of the **`.scandata`** file and the game. The only way to figure out which one of these are good is to keep doing scans after every restart and then filtering until you have just a few entries or nothing changes anymore.

You can also simply add these chains in chunks and just play the game for some time checking which ones become invalid over time.

### "I've did a filter with 2 `.scandata` files and I don't have any result!"
You have to start over using different scan settings, like higher range or bigger depth as the previous pointer chains were not good enough.

### "I still cannot find anything even after changing the settings!"
If the target process is running through WINE/Proton, you might have issues such as reduced scanning performance or even trouble finding correct values (if any at all) as WINE messes with memory too much and the pointer scanner we use is not good enough to handle it.

The above might apply to various emulators as well.

If it's a Linux native game and you tried higher range/bigger depth settings then it is possible that there's no valid pointer chain to lead to your variable so you might have to tweak your approach in finding this variable after restarts. Maybe try finding the [disassembled code that modifies the variable and patch it out permanently](https://github.com/korcankaraokcu/PINCE/wiki/Modifying-Game-Code), but this is out of scope for this section.