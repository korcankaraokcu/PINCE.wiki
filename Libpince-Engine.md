Libpince Engine is PINCE's in-app scripting environment for inspecting and modifying the attached process. Think of it as PINCE's equivalent of CE's scripting in Auto Assembler, except we use Python instead of Lua.

You can use this to create scripts to do more advanced game hacking, such as automating read/writes to addresses, AOB scans, instruction patching or NOPing, code injection and so on.

### Why Python instead of Lua?
PINCE is already written in Python, so using Python makes it simpler for everybody, especially for you as you have access to all of our backend Python functions.

Even if we used Lua and then emulated CEs script functions so you can just directly import CE script files, it probably still wouldn't work due to Linux/Windows memory differences, see [the FAQ entry for CE tables](https://github.com/korcankaraokcu/PINCE/wiki/Frequently-Asked-Questions#is-there-a-way-to-convert-ce-tables-to-pince-tables-or-use-them), so there's no reason for the extra work in creating a Lua shim.

## How can I access it?
- You need to be attached to a process first.
- After that, open **`Memory View`**.
- Go to **`Tools -> Libpince Engine`**.

## Editor features
The script editor has a bunch of conveniences to make life easier:
- **Multiple tabs**: Click the `+` tab to create a new script. Tabs with unsaved changes show a `*`. Each tab has its own namespace, so variables and functions you define in one script don't bleed into
  another.
- **Autocomplete**: Triggers automatically as you type or after a `.`. Press `Ctrl+Space` to force it. Arrow keys to navigate, `Enter` or `Tab` to accept, `Esc` to dismiss.
- **Tooltip help**: Type `(` after a function name to see its signature and docstring.
- **Open / Save**: `Ctrl+O` / `Ctrl+S`, or use the `File` menu.
- **Smart indent**: `Tab` and `Shift+Tab` work on multi-line selections.
- **Syntax highlighting**: Keywords, builtins, namespaces, strings (including f-strings), comments, numbers.

## What can I do here?
You can start by clicking on [**`Templates`**](https://github.com/korcankaraokcu/PINCE/wiki/Libpince-Engine#templates) and then checking each one out to get a grasp of the basics.

Once you have written a script, you can either press on **`Run -> Run current script`** or use the hotkey **`Ctrl+R`** to run the contents of the editor.

You can also highlight a portion of the script and then press on **`Run -> Run selection`** or use the hotkey **`Ctrl+Shift+R`** to run just the selected portion instead of the entire script contents.

### How scripts run
- Each editor tab has its own persistent namespace. Variables and functions you define in one run are still available the next time you press `Ctrl+R`. This is great for iterating so you can prepare some state in one run, then quickly fiddle with it via `Ctrl+Shift+R` on a selection.
- Stdout, stderr, and Python tracebacks are captured and shown in the output pane. `print()` goes there, not to your terminal.
- Closing a tab discards its namespace.

## What functions do we have available?
You have the entirety of `typedefs`, `utils` and `debugcore` namespaces included in the script editor. You can access the variables or functions from the namespaces by doing `debugcore.nop_instruction(addr, len)` as an example.

Below you can also find aliases for the most common and important functions you might need.
### Reading and writing values
- **`read_int(address, size=4, signed=False)`**
  - Use this to read an integer at specified address. Size 1 for int8, 2 for int16, 4 for int32, 8 for int64.
- **`write_int(value, address, size=4)`**
  - Use this to write an integer at specified address. Same size values as above.
- **`read_float(address, double=False)`** and **`write_float(value, address, double=False)`**
  - Same as the int functions above. Set `double` to `True` for Float64, otherwise we'll assume Float32.
- **`read_string(address, length=128, encoding="utf8", zero_terminate=True)`**
  - Use it to read a string with a specified length and encoding at target address. `zero_terminate=True` will append a null termination character at the end of returned bytes.
  - Additional encoding values: `ascii`, `utf16`, `utf32`.
- **`write_string(value, address, encoding="utf8", zero_terminate=True)`**
  - Write the string to the specified address. Same options explanation as above.
- **`read_bytes(address, length)`** and **`write_bytes(data, address)`**
  - Use these to read or write bytes (AOB/Array of Bytes).

### Address helper
- **`address(expression)`**
  - Resolves anything address-shaped to an `int`. You can pass:
    - An integer: `address(0x401000)` -> `0x401000`
    - A hex string: `address("0x401000")` -> `0x401000`
    - A symbol name: `address("main")`
    - A register: `address("$rax")`
    - A GDB expression: `address("main+0x42")` or `address("&player1")`
  - Every read/write function above runs its `address` parameter through this internally, so you can pass any of these forms directly to `read_int`, `write_bytes`, `patch`, etc... You only need to call `address()` yourself when you want the resolved integer to use in arithmetic.

### Patching code
- **`patch(data, address, expected=None)`**
  - Use this to patch instruction bytes at the target address. `data` can be `bytes`, `bytearray`, `list[int]`, or a hex string like `"90 90 90"`.
  - If `expected` is provided, the original bytes at `address` are read first and compared against it. If they don't match, the patch raises and nothing is written. Treat this as your guardrail when patching AOB-scanned addresses so a wrong match can't silently corrupt code.
  - Can be undone with `restore(address)`.
- **`nop(address, length)`**
  - Replace `length` bytes starting at `address` with NOP instructions.
  - Can be undone with `restore(address)`.
- **`restore(address)`**
  - Reverts a previous `patch()` or `nop()` at the given address.

### AOB scanning
- **`aobscan(pattern, writable=None, executable=None, limit=1000)`**
  - Scans the attached process's readable memory regions for an array-of-bytes pattern and returns a list of matching addresses, in ascending order.
  - `pattern` is whitespace-separated hex tokens. Use `?` or `??` for wildcard bytes: `"48 8b 05 ?? ?? ?? ??"`.
  - `writable=True` restricts the scan to writable regions, `writable=False` excludes them, `None` includes both. Same for `executable`. Useful for "only scan code" (`executable=True, writable=False`) or
  "only scan data" (`executable=False`).
  - `limit` caps the number of results. Pass `None` for unlimited.
- **`aobscan_first(pattern, writable=None, executable=None)`**
  - Same as `aobscan()` but returns just the first matching address, or `None` if nothing matched. Use this when you only want one hit and don't want to deal with list indexing.

### Memory allocation
- **`alloc(size, name=None)`**
  - Allocates `size` bytes of executable memory in the attached process and returns its address. The memory is RWX, so it's directly usable as a code cave.
  - If you don't pass a `name`, an automatic one is generated. Provide one if you'd like to free it later by name.
- **`dealloc(name)`**
  - Free memory previously allocated with `alloc(size, name)`.

### Assembling and disassembling
- **`assemble(instructions, address=0)`**
  - Assemble x86 instructions and return the resulting bytes. Multiple instructions can be separated by `;` or newlines. Multi-line strings work great here:
      ```python
      code = assemble("""
      mov rax, 1
      add rax, 2
      """, cave)
      ```
  - `address` matters for position-dependent instructions like `jmp rel32` or `call rel32` since their
   encoded offset is computed from the base address. Architecture (32- vs 64-bit) is picked
  automatically based on the attached process.
- **`disassemble_bytes(data, address=0)`**
  - The inverse: take raw bytes and return a string of instructions separated by `;`.
  - Same `address` rules as `assemble()` apply (it affects how relative branches and RIP-relative operands are printed).

### Modules
- **`module_base(name)`**
  - Returns the first mapped base address for the given module, matched by basename like
  `"libc.so.6"`. Matching is case-insensitive. Returns `None` if the module isn't loaded.
  - Raises if no process is attached.

### Registers
- **`regs()`**
  - Returns a dict of all general-purpose registers and their current values, e.g. `{"rax": ..., "rbx": ..., ...}`.
- **`reg(name)`**
  - Returns the value of a single register. The leading `$` is optional, so both `reg("rax")` and `reg("$rax")` work.
- **`set_reg(name, value)`**
  - Sets the value of a register through GDB. Leading `$` is optional, same as `reg()`.

### Raw GDB access
- **`gdb(command, cli_output=True)`**
  - Run an arbitrary GDB command and return its output as a string. Use this for anything the alias layer doesn't cover, e.g. `gdb("info proc mappings")` or `gdb("bt full")`.

## Examples
Bump a value by 100:
```python
health = address("0x7ffd1234abcd")
write_int(read_int(health) + 100, health)
```

NOP out an instruction found by AOB scan:
```python
addr = aobscan_first("48 8b 05 ?? ?? ?? ?? 48 89 41")
if addr is not None:
    nop(addr, 7)
    print(f"NOPed at {addr:#x}")
```

Flip a conditional jump to unconditional:
```python
addr = aobscan_first("83 f8 01 74 05")
if addr is not None:
    patch(b"\xeb", addr + 3, expected="74")
```

Dump all registers:
```python
for name, value in regs().items():
    print(f"{name} = {value}")
```

Run a raw GDB command:
```python
print(gdb("info proc mappings"))
```

## Templates
The `Templates` menu inserts a starter script at your cursor.

Use them as skeletons where the boilerplate is done for you and the bits you need to fill in are obvious.

| Template | What it does |
|---|---|
| **Read/write address** | The simplest: resolve an address, read an int, write it back changed. |
| **AOB scan + NOP** | Scan for a pattern, NOP out the matched bytes. |
| **AOB scan + patch** | Scan for a pattern, patch a specific instruction to something else (the example flips a conditional jump into an unconditional one). |
| **Code injection** | The full detour: read the target instruction, allocate a code cave, jump there, run your code, optionally re-run the original, jump back. |

### A word on code injection safety
The `Code injection` template handles the boring math (instruction-boundary alignment, cave layout, return-jump construction) but two things can still bite you when more than your target instruction gets pulled into the stolen window:
- **RIP-relative loads in stolen bytes.** When stolen instructions like `mov rax, [rip+0x1234]` get relocated into the cave, the `[rip+...]` displacement now points to garbage. Same for `lea rax, [rip+...]` and friends. These will silently load wrong data or segfault when the cave runs.
- **Relative branches in stolen bytes.** `jmp rel32`, `jcc rel32`, `call rel32` all encode their offset relative to the original PC, so they jump to the wrong place after relocation.

Add `print(disassemble_bytes(original, target))` before the `patch()` call to see what's being stolen. If the disassembly contains any `[rip+...]`, `jmp`, `call`, or `jcc`, pick a different target where the surrounding instructions are plain ALU/load/store ops.
