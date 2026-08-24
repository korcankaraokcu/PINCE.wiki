## What are GDB Expressions?
GDB expressions are expressions GDB can evaluate for you. They can contain constants, variables, registers, operators, casts, symbols and even function calls.

PINCE uses GDB expressions in many places where you need to enter an address or a value. Some simple cases are handled by PINCE first for speed, but if it is not a plain address / module expression / simple hex math, it usually ends up being evaluated by GDB.

One important thing to know: expressions are not always harmless. If an expression calls a function in the target process, that function really runs in the target process. Bad calls can change program state, hang it or crash it.

## Where You Can Use Them
### Address Fields
GDB expressions are accepted in these address-style fields:
- `Add Address Manually` dialog: `Address` field and `Base Address` field for pointer chains
- `Structures`: `View at address`, `Add to address table` and structure row address fields
- `Hex Edit` dialog: `Address` field
- `Bookmarks`: right click the bookmark list, choose `Add new entry` and type an expression

These fields normally expect the expression to resolve to an address.

The scan value field does not accept GDB expressions. It only accepts literal numbers, hex values, byte arrays or strings depending on the selected value type.

Value editing fields are a separate case because the address table's "Value" dialog and "Structure view" value editor evaluate basic arithmetic on their own, but they never reach GDB. See [Editing Values](https://github.com/korcankaraokcu/PINCE/wiki/Address-Table-and-Sessions#editing-values) for more info.

### Memory Viewer Navigation
In the Memory Viewer, right click the Disassembly pane or Hex View and select `Go to expression[Ctrl+G]`.

This is useful for jumping to:
- A raw address like `0x555555554000`
- A symbol like `main`
- A register like `$rip`
- A module expression like `game.exe+0x1234`

### Register Editing
Double click any register in the Memory Viewer and type an expression in the `Enter the new value of register {}` dialog.

The register will be set to the result of that expression. Pause the process first with `F1` or `F2`.

### Breakpoints and Tracing
GDB expressions can be used in:
- Breakpoint conditions from `Add/Change condition for breakpoint`
- Trace `Trigger Condition`
- Trace `Stop Condition`
- Track breakpoint register expressions, such as `$rax+$rbx`

For conditions, the expression should evaluate to true or false.

### Calling Functions
`Tools -> Call Function` accepts function expressions such as:
- `printf("1234")`
- `malloc(0x100)`

Be careful with this. Calling functions through GDB temporarily changes the target process state. If the function has side effects, blocks forever or receives bad arguments, the target can behave badly.

### GDB Console
The GDB Console is a raw passthrough to GDB commands. You can use expressions there too, but you are closer to plain GDB behavior.

## Examples
### Function Names
In the `Add Address Manually` dialog, try typing a common library function in the `Address` field:
- `malloc`
- `open`
- `printf`
- `scanf`

PINCE will resolve the function's address and read the value at that address.

If you press `OK`, PINCE adds the function's address and value to the address table.

### Register Expressions
You can use register values in expression fields:
- `$rip`
- `$rsp+6`
- `$rip+$rax`
- `$pc`
- `$sp`

`$pc` and `$sp` are GDB's generic program counter and stack pointer names. Architecture-specific names like `$rip`, `$eip`, `$rsp` and `$esp` also work when they exist for the target.

### Math
The address table evaluates simple hexadecimal arithmetic like `0x1000+0x20` locally as a fast path. Other expression fields may send the same expression to GDB. Anything more complex goes to GDB.

Value editing has its own small evaluator that is not using GDB. It accepts `+`, `-`, `*`, `/`, parentheses and hex numbers but won't accept registers, symbols or casts.

### Module + Offset
You can reference module bases by name and add an offset:
- `game.exe+0x10`
- `libc.so.6+0x1000`

PINCE first lets GDB resolve the expression so real symbols take priority. If that fails, a bare module name refers to the module's logical load base. PINCE calculates this from its mapped file offsets:
```
logical base = min(mapping start - file offset)
```

The logical base is not necessarily the start of the first mapped region. It can even be below the first VMA when the beginning of the file is not mapped. A VMA is one mapped memory range, normally represented by one line in `/proc/<pid>/maps`.

If a module basename is unique, you can use it directly. If different mapped files have the same basename, PINCE leaves that ambiguous name unresolved instead of guessing. Use the full mapped path to select one, for example:
```
/path/to/game.exe+0x10
```

This works inside larger expressions too:
```
*(long*)(game.exe+0x10)+0x20
```

### Module Indexing
Bracket indexing explicitly selects a raw VMA start for that basename:
- `game.exe[0]` selects the first mapping of `game.exe`
- `game.exe[1]` selects the second mapping
- `game.exe[2]` selects the third mapping

Indexes are zero-based and follow mapping order. They do not represent separately loaded instances; one normally loaded module usually has several mappings for code, data and other sections.

`game.exe` and `game.exe[0]` therefore have different meanings and can resolve to different addresses. For example, if the first visible mapping starts at `0x401000` with file offset `0x1000`:
```
game.exe       -> 0x400000
game.exe[0]    -> 0x401000
```

## Allocation Using Expressions
Some GDB expressions allocate memory in the target process depending on the context.

Pause the process first with `F1` or `F2`, then try examples like:
- `"asdf"` will return a string
- `{0x00ffba42}` will return a 4 bytes integer
- `{0x00000023,0x00513245}` will return an array of 2 integers

After pressing `OK`, PINCE will add the allocated memory address to the table.

## Advanced
### Breakpoint Conditions
You can use GDB expressions for breakpoint conditions:
- `$eax==0x523`
- `$rax>0 && ($rbp<0 || $rsp==0)`
- `printf($r10)==3`

Right click any breakpoint in the Memory Viewer and select `Add/Change condition for breakpoint` to enter a condition.

Remember that function calls inside conditions can have side effects. `printf($r10)==3` is a valid kind of expression, but it actually calls `printf`.

### Demangled Function Names
You can use single quotes to grab demangled function names.

For example:
1. Open the Memory Viewer
2. Right click any disassembled instruction
3. Select `Go to expression[Ctrl+G]`
4. Type `'KMinesScene::metaObject() const'`

GDB can translate that to the mangled C++ symbol `_ZNK11KMinesScene10metaObjectEv`.

This can fail if the process does not have that function symbol, but you get the gist.

### Type Casts
You can cast expressions to specific types, just like in C:
- `(int)malloc(0x100)`
- `(void*)0x1234`

GDB also supports reading memory as a type at an address:
```
{int}0x12345678
```

### Convenience Variables
GDB assigns convenience variables like `$28` to results of function calls. You can use these in later expressions.

Calling a function via `Tools -> Call Function` will show you the assigned variable. You can then reference it from the GDB Console or another expression field.

## Useful GDB Documentation
- https://sourceware.org/gdb/current/onlinedocs/gdb.html/Expressions.html
- https://sourceware.org/gdb/current/onlinedocs/gdb.html/Registers.html
- https://sourceware.org/gdb/current/onlinedocs/gdb.html/Calling.html