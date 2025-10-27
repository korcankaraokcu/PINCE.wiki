PINCE's workflow is extremely similar to Cheat Engine's as we try to keep the UX similar for consistency. This way people can keep jumping between CE and PINCE without needing to learn 2 different tools, just basic Windows/Linux differences.

Having said that, if you still want a quick overview of PINCE's features and workflow to familiarize yourself, Guided Hacking have made an excellent [video](https://www.youtube.com/watch?v=hUPvk2ejYTk) on YouTube.

If you don't like watching videos for some reason, you can find similar info below in text form.

## Attaching to Processes
Click the top-left monitor Icon to spawn a Process selection window where you can type the name or PID (Process ID) of the process you want to attach to and select from the list.

Once attached, you can also de-attach from the process by pressing <kbd>shift</kbd>+<kbd>F10</kbd> and re-attach back with the same shortcut.
You can change this default keybinding in the settings as well.

## Process Pausing
PINCE can do a lot of stuff without needing to manually stop the process, but in case you need to for specific operations (such as register editing) or simply because you want to, you can **press <kbd>F1</kbd> to pause, <kbd>F2</kbd> to break and <kbd>F3</kbd> to continue the process**. These default keybinds can be changed in settings.

Once the process has been stopped, the title that shows process name and PID will turn red and there'll be a text next to it as **"[stopped]"**.

### What's the difference between pausing and breaking?
The only difference is that PINCE won't update the Memory Viewer screen (causing your disassembly view to jump where the last executed instruction was) when you pause, but it will update when you break.

Basically, use pause to not lose your disassembly location, unless you already bookmarked it.

## Finding Variables
Once you're attached to a process, you can now start searching for values to find variables.

Let's say you want to find your health variable and you're at 100HP right now. Leave the scan settings at their default, type in 100 at the "**Scan for**" input box and then press "**First Scan**".

You'll get a lot of entries so they're not helpful right now. Reduce your health to let's say 90 and then type in 90 in the same input box and then press "**Next Scan**". You should now have significantly less entries.

Once you have just a few entries, you can test each one by double clicking to add them to the address table and change their values to see which one works and then congrats, you have found your variable. Maybe you will be lucky and reduce the search entries to just one and skip testing all together.

## Freezing Variables
Clicking on the Freeze button of your variable in the address table will cause the current value to be frozen so it won't change at all.

This comes with a small caveat as the way this feature works is by constantly writing the current value to the variable's address, which means that if your variable is changing faster than we can write, you might still get some unintended behaviour.

One example is taking damage higher than your current health in one go and the game checking your health before we could write it back in time, which will cause you to die.

You can change the freeze writing interval by going to **Settings**->**General** and changing the **Freeze Interval** value which by default is set to 100ms (write value every 100 ms).

### Different types of freeze
Clicking on the small (near invisble) box to the right of the Freeze box while Freeze is active will cycle between different types of freeze.

The first type will be with a green up arrow and check mark, which means the variable is allowed to increase in value but not decrease at all. One good use case for this is money variables, you want your money to increase but never decrease, allowing infinite purchases.

The second type will be with a red down arrow and check mark, which means the variable is allowed to decrease in value but not increase at all. One good use case for this is if you have a resource that's bad the more it increases so you want it to either stay at the same value or decrease.

Of course you could also just set your variable to a good value and use the normal Freeze to stay there but it's good to know you also have options for different freezing behaviours.