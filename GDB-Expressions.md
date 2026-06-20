## What are GDB Expressions?
Simply put, they are expressions like in other programming languages where you can combine various constants, variables, operators and even function calls to analyze the program in greater detail.

PINCE delegates all expression evaluation to **`gdb.parse_and_eval()`** so anything GDB accepts in an expression will work.

## Where You Can Use Them
GDB expressions are accepted in many input fields throughout PINCE:
- **Add Address Manually** dialog - the **Address** field and the **Base Address** field (for pointer chains). Whatever you type is stored as-is and resolved on every refresh
- **Structures** (base address in **`View at address`**/**`Add to address`** table and when editing a structure row's address)
- **Memory Viewer** - right click the Disassembly pane or Hex View and select **`Go to expression[Ctrl+G]`**. A dialog titled **Enter the expression** pops up
- **Hex Edit** dialog - the **Address** field at the top
- **Bookmarks** - right click the bookmark list and select **Add new entry**, then type an expression in the dialog
- **Register editing** - double click any register in the Memory Viewer and type an expression in the **Enter the new value of register {}** dialog. The register will be set to the result of the expression
- **Breakpoint conditions** - right click a breakpoint and select **Add/Change condition for breakpoint**. The condition is a GDB expression that must evaluate to a boolean
- **Trace conditions** - the **Trigger Condition** and **Stop Condition** fields in the trace dialog accept GDB expressions
- **Track breakpoint** - the register expression dialog where you enter expressions like **`$rax+$rbx`** to track specific addresses
- **Tools -> Call Function** - enter a function expression like **`printf("1234")`** to call it from the inferior
- **GDB Console** - raw GDB commands, basically a passthrough to GDB itself

The scan value field does **not** accept GDB expressions. It only accepts literal numbers, hex values, byte arrays and strings depending on the selected value type.

## Examples
### Function Names
In the **Add Address Manually** dialog, try typing any widely used library function in the **Address** field (such as **`malloc`**, **`open`**, **`printf`**, **`scanf`** etc.).
- PINCE will return the value residing at the function's starting address
- Pressing the OK button will cause PINCE to add the function's address and its value to the address table

### Register Expressions
You can use register values in any expression field. Try inputting register expressions such as:
- **`$rip`**
- **`$rsp+6`**
- **`$rip+$rax`**

You can also use these in the register edit fields to set registers to the result of an expression. Have the process paused first by using **F1** or **F2**, then double click on any register inside the Memory Viewer window and type an expression.

### Math
Pure hex math like **`0x1000+0x20`** is evaluated locally by PINCE as a fast path without even calling GDB. Anything more complex goes straight to GDB.

### Module + Offset
You can reference module bases by name and add an offset:
- **`game.exe+0x10`**
- **`libc.so.6+0x1000`**

When GDB can't parse the expression directly, PINCE replaces each module name with its base address (looked up from the memory regions) and retries. This works anywhere in an expression, not only as a standalone **`module+offset`**, so a module-relative address can appear inside a larger expression (e.g. **`*(long*)(game.exe+0x10)+0x20`**).

### Module Indexing
If a module is loaded multiple times you can pick a specific instance with bracket indexing:
- **`kmines[2]`** - picks the 3rd mapping of **`kmines`**
- **`libc.so[0]`** - picks the 1st mapping of **`libc.so`**

## Allocation Using Expressions
There's another use case with expressions that you can find useful, you can allocate memory on demand!

After stopping the process (by using **F1** or **F2**), some GDB expressions like the ones below will allocate memory depending on the context:
- **`"asdf"`** will return a string
- **`{0x00ffba42}`** will return a 4 bytes integer
- **`{0x00000023,0x00513245}`** will return an array of 2 integers

After pressing the OK button, PINCE will add the allocated memory address to the table.

## Advanced
### Breakpoint Conditions
You can use GDB expressions for setting breakpoint conditions like this:
- **`$eax==0x523`**
- **`$rax>0 && ($rbp<0 || $rsp==0)`**
- **`printf($r10)==3`**

Right click any breakpoint in the Memory Viewer and select **Add/Change condition for breakpoint** to enter a condition.

### Demangled Function Names
You can use single quotes(**'**) to grab demangled function names. For example:
- Open up Memory Viewer to see the Disassembly View
- Right click any disassembled instruction and select **`Go to expression[Ctrl+G]`**
- Type in **`'KMinesScene::metaObject() const'`** which will translate to **`_ZNK11KMinesScene10metaObjectEv`**
  - Obviously this can fail if your process does not have that function symbol but you get the gist

### Type Casts
You can cast expressions to specific types, just like in C:
- **`(int)malloc(0x100)`**
- **`(void*)0x1234`**

### Convenience Variables
GDB assigns convenience variables like **`$28`** to results of function calls. You can use these in subsequent expressions. Calling a function via **`Tools -> Call Function`** will show you the assigned variable, which you can then reference from the GDB Console or any other expression field.

## Useful GDB Documentation
- https://visualgdb.com/gdbreference/commands/expression_evaluating_commands
- https://ftp.gnu.org/old-gnu/Manuals/gdb/html_node/gdb_51.html
- https://ftp.gnu.org/old-gnu/Manuals/gdb/html_node/gdb_55.html
- https://ftp.gnu.org/old-gnu/Manuals/gdb/html_node/gdb_59.html