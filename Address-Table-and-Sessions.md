# Address Table & Sessions
The address table is where you keep track of all the memory addresses you've found during your search. Every important value, pointer or piece of code you discover gets added here so you can monitor and modify it in real time.

Sessions let you save your entire address table along with bookmarks, notes and structures to a file, so you can pick up where you left off later.

## Address Table Layout
The address table has five columns:
- **Freeze:** A checkbox that lets you freeze the value at this address. When checked, PINCE continuously writes the value back to memory, preventing the game from changing it.
- **Description:** Your own label for this entry, like "Health" or "Ammo Count". Helps you remember what each address does.
- **Address:** The memory address or pointer chain. This can be a static address like **`0x00456789`** or a pointer chain like **`[[base+123]+45]`**.
- **Type:** The data type of the value at this address. Determines how PINCE reads and writes the memory.
- **Value:** The current value at this address. Updates in real time as the program runs. You can double click to edit it.

## Value Types
When you add an entry to the address table, you need to specify what type of data it holds:
- **Int8, Int16, Int32, Int64:** Integer values of different sizes (1, 2, 4 or 8 bytes). Use these for whole numbers like health, ammo or score. Can be displayed as signed, unsigned or hexadecimal.
- **Float32, Float64:** Floating point numbers (4 or 8 bytes). Use these for decimal values like position coordinates, speed or percentages.
- **String_ASCII, String_UTF8, String_UTF16, String_UTF32:** Text values. Each encoding is a separate type. ASCII is the most common for older games, UTF8 for modern ones, UTF16/UTF32 for games with international text.
- **ByteArray:** Array of bytes. Use this for raw binary data, custom structures or when you don't know the exact type.
- **Struct:** A custom data structure you've defined. This type is not selectable from the type dropdown. It gets added automatically when you create a structure from the Structures window and send it to the address table. It only carries an address and has no readable value on its own, it just groups the structure's fields under it.

## Freezing Values
Freezing is one of the most powerful features of the address table. When you check the Freeze checkbox, PINCE continuously writes the current value back to memory, preventing the game from changing it. This is how you make infinite health, unlimited ammo or god mode.

This comes with a small caveat as the way this feature works is by constantly writing the current value to the variable's address, which means that if your variable is changing faster than we can write, you might still get some unintended behaviour.

One example is taking damage higher than your current health in one go and the game checking your health before we could write it back in time, which will cause you to die.

You can change the freeze writing interval by going to **`Settings -> General`** and changing the **`Freeze Interval`** value which by default is set to 100ms (write value every 100 ms). The minimum is 100ms, maximum is 10000ms and the step is 100ms.

### Different types of freeze
Clicking on the small (near invisible) box to the right of the Freeze box while Freeze is active will cycle between different types of freeze.

The first type will be with a green up arrow (▲) and check mark, which means the variable is allowed to increase in value but not decrease at all. One good use case for this is money variables, you want your money to increase but never decrease, allowing infinite purchases.

The second type will be with a red down arrow (▼) and check mark, which means the variable is allowed to decrease in value but not increase at all. One good use case for this is if you have a resource that's bad the more it increases so you want it to either stay at the same value or decrease.

Of course you could also just set your variable to a good value and use the normal Freeze to stay there but it's good to know you also have options for different freezing behaviours.

## Script Entries
Script entries are special rows in the address table that run custom code when you toggle them on or off. Instead of freezing a memory address, they execute Python code to perform complex actions like modifying multiple values at once, calling game functions or injecting custom logic.

To create a script entry, use the Libpince Engine to write your code, then send it to the address table with **Send to cheat table** (Ctrl+Shift+T). The script can have **`[ENABLE]`** and **`[DISABLE]`** sections that run when you check or uncheck the box. The tags are case-insensitive and surrounding whitespace is ignored. If a script has no tags, the whole script runs when enabled and nothing runs when disabled.

The namespace is built on first enable and kept around so variables set by the **`[ENABLE]`** section survive into a later **`[DISABLE]`** run within the same session.

## Groups
You can organize your address table entries into collapsible groups to keep things tidy. This is especially useful when you have dozens or hundreds of entries. Right click on selected entries and choose **Add to a new group** to create a new group and move the entries into it. Groups can be expanded or collapsed by clicking the arrow next to them.

You can also use **Create a new group** to create an empty group without moving anything into it. You'll be prompted to enter a description for the group.

## Address Table Context Menu
Right clicking on an entry in the address table gives you access to many operations:
- **Delete (Del):** Deletes the selected entry or entries.
- **Edit submenu:**
    - **Description (Ctrl+Enter):** Changes the label for this entry.
    - **Address (Ctrl+Alt+Enter):** Changes the memory address or pointer chain.
    - **Type (Alt+Enter):** Changes the data type.
    - **Value (Enter):** Changes the current value.
- **Edit script:** Opens the Libpince Engine to edit the script code for a script entry.
- **View as structure:** Opens a submenu listing your saved structures. Selecting one overlays that structure definition on this address so you can see multiple related values at once.
- **Show as hexadecimal:** Changes the display to hex.
- **Show as decimal:** Changes the display to unsigned decimal.
- **Show as unsigned:** Changes the display to unsigned decimal.
- **Show as signed:** Changes the display to signed decimal.
- **Toggle (Space):** Checks or unchecks the Freeze checkbox for this entry.
- **Toggle including children (Ctrl+Space):** Checks or unchecks the Freeze checkbox for all child entries under a group.
- **Browse this memory region (Ctrl+B):** Opens the Memory Viewer's hex dump pane at this address.
- **Disassemble this address (Ctrl+D):** Opens the Memory Viewer's disassembly pane at this address.
- **Open pointer scanner:** Opens the pointer scanner dialog.
- **Pointer scan for this address:** Performs a pointer scan starting from this address.
- **Find out what writes to this address:** Sets a write watchpoint on this address to find what code modifies it.
- **Find out what reads this address:** Sets a read watchpoint on this address to find what code reads from it.
- **Find out what accesses this address:** Sets a read/write watchpoint on this address to find all code that interacts with it.
- **Cut (Ctrl+X):** Cuts the selected entries.
- **Copy (Ctrl+C):** Copies the selected entries.
- **Paste (Ctrl+V):** Pastes entries into the address table.
- **Paste inside (V):** Pastes entries as children of the selected group.
- **Add to a new group:** Creates a new group and moves the selected entries into it.
- **Create a new group:** Creates a new empty group at the end of the address table.

The **Show as** options only appear for integer types and are context-sensitive: the option matching the current display mode is hidden from the menu.

## Saving and Loading Sessions
Sessions let you save your entire workspace to a file so you can pick up where you left off later. A session includes:
- All entries in the address table (including their freeze states, freeze modes, descriptions, addresses, types, values, group hierarchy and script entries)
- All bookmarks with their comments
- Notes you've written in the session notes widget
- Custom structure definitions
- The process name

**Saving a Session:** Click the **Save** button in the main window or press **Ctrl+S**. You'll be prompted to choose a file location. Sessions are saved with the **.pct** extension (PINCE Cheat Table).

**Loading a Session:** Click the **Open** button in the main window or press **Ctrl+O**. Select a **.pct** file to load.

**Session Versions:** Sessions have a version number (currently version 3) that increases when new features are added. Old sessions are automatically migrated to the latest version when you load them, so you can still open sessions from older versions of PINCE and they'll be upgraded automatically.