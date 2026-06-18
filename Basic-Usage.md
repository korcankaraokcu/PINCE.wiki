PINCE's workflow is extremely similar to Cheat Engine's as we try to keep the UX similar for consistency. This way people can keep jumping between CE and PINCE without needing to learn 2 different tools, just basic Windows/Linux differences.

Having said that, if you still want a quick overview of PINCE's features and workflow to familiarize yourself, Guided Hacking have made an excellent [video](https://www.youtube.com/watch?v=hUPvk2ejYTk) on YouTube.

If you don't like watching videos for some reason, you can find similar info below in text form.

## Attaching to Processes
Click the top-left monitor Icon to spawn a Process selection window where you can type the name or PID (Process ID) of the process you want to attach to and select from the list.

Once attached, you can also de-attach from the process by pressing shift+F10 and re-attach back with the same shortcut. You can change this default keybinding in the settings as well.

## Process Pausing
PINCE can do a lot of stuff without needing to manually stop the process, but in case you need to for specific operations (such as register editing) or simply because you want to, you can **press F1 to pause, F2 to break and F3 to continue the process**. These default keybinds can be changed in settings.

Once the process has been stopped, the title that shows process name and PID will turn red and there'll be a text next to it as **"\[stopped\]"**.

### What's the difference between pausing and breaking?
The only difference is that PINCE won't update the Memory Viewer screen (causing your disassembly view to jump where the last executed instruction was) when you pause, but it will update when you break.

Basically, use pause to not lose your disassembly location, unless you already bookmarked it.

## Variable Types
Before you start scanning, you should know what types of variables you can search for. The scan type dropdown lets you pick the data type:
- **Integer types** (Int8, Int16, Int32, Int64): for whole numbers like health, ammo, money
- **Float types** (Float32, Float64): for decimal numbers like position coordinates
- **String**: for text values
- **Array of Bytes (AOB)**: for raw byte patterns
- **All**: searches for any type (uses more memory and is slower)

You can also change the **scan mode** between Little Endian (default for most Linux games) and Big Endian (used by Java games). More on this in the [Working on Java](https://github.com/korcankaraokcu/PINCE/wiki/Working-on-Java) page.

## Finding Variables
Once you're attached to a process, you can now start searching for values to find variables.

Let's say you want to find your health variable and you're at 100HP right now. Leave the scan settings at their default, type in 100 at the "**Scan for**" input box and then press "**First Scan**".

You'll get a lot of entries so they're not helpful right now. Reduce your health to let's say 90 and then type in 90 in the same input box and then press "**Next scan**". You should now have significantly less entries.

Once you have just a few entries, you can test each one by double clicking to add them to the address table and change their values to see which one works and then congrats, you have found your variable. Maybe you will be lucky and reduce the search entries to just one and skip testing all together.

## Address Table
The address table is where your found variables live. You can add entries by double clicking scan results, and from here you can:
- **Edit values**: Double click the value column to change it
- **Edit descriptions**: Double click the description column to rename your entry
- **Freeze values**: Check the freeze box to lock a value in place
- **Delete entries**: Select and press Delete key
- **Change types**: Double click the type column to change how the value is interpreted

You can also manually add addresses by clicking the **`Add Address Manually`** button, which is useful when you know an address from disassembly or other sources.

You can find more info about the Address Table [here](https://github.com/korcankaraokcu/PINCE/wiki/Address-Table-and-Sessions).

## Freezing Variables
Clicking on the Freeze button of your variable in the address table will cause the current value to be frozen so it won't change at all.

This comes with a small caveat as the way this feature works is by constantly writing the current value to the variable's address, which means that if your variable is changing faster than we can write, you might still get some unintended behaviour.

One example is taking damage higher than your current health in one go and the game checking your health before we could write it back in time, which will cause you to die.

You can change the freeze writing interval by going to **`Settings -> General`** and changing the **Freeze Interval** value which by default is set to 100ms (write value every 100 ms).

### Different types of freeze
Clicking on the small (near invisible) box to the right of the Freeze box while Freeze is active will cycle between different types of freeze.

The first type will be with a green up arrow and check mark, which means the variable is allowed to increase in value but not decrease at all. One good use case for this is money variables, you want your money to increase but never decrease, allowing infinite purchases.

The second type will be with a red down arrow and check mark, which means the variable is allowed to decrease in value but not increase at all. One good use case for this is if you have a resource that's bad the more it increases so you want it to either stay at the same value or decrease.

Of course you could also just set your variable to a good value and use the normal Freeze to stay there but it's good to know you also have options for different freezing behaviours.

## Memory Viewer
The Memory Viewer is your main window for advanced reverse engineering. You can open it from the main window. It has several sections:
- **Hex Editor**: View and edit raw memory bytes
- **Disassembly View**: See the assembly instructions being executed
- **Register View**: Monitor CPU register values
- **Stack View**: Inspect the call stack

Right clicking in different areas will give you context-specific options. You can find more details in the [Memory Viewer](https://github.com/korcankaraokcu/PINCE/wiki/Memory-Viewer) page.

## Saving and Loading Sessions
You can save your address table entries, structure definitions and scripts to a **.pct file** (PINCE Cheat Table) by going to **`File -> Save`** or pressing **Ctrl+S**. This lets you reload your work later without having to scan for everything again.

Load a saved session with **`File -> Open`** or **Ctrl+O**. You can also pass a .pct file as a command line argument when launching PINCE to auto-load it.

## Common Hotkeys
Here are some useful default hotkeys:
- **F1**: Pause process
- **F2**: Break process (updates Memory Viewer)
- **F3**: Continue process
- **Ctrl+M**: Open Memory Viewer
- **Ctrl+S**: Save session
- **Ctrl+O**: Open session
- **Shift+F10**: Detach/Reattach from process
- **Delete**: Remove selected address table entries

You can change these keybindings in **`Settings -> General`**.