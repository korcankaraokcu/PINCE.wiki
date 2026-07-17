## What are init files?
PINCE creates four init files under `~/.config/PINCE/`.

You can use these files to run your own GDB commands or Python code automatically when PINCE starts and when you attach to a process.

PINCE starts GDB with `--nx`, so normal GDB init files like `~/.gdbinit` are not loaded. Use these files instead.

The files are:
- `~/.config/PINCE/gdbinit`
- `~/.config/PINCE/gdbinit_after_attach`
- `~/.config/PINCE/pinceinit.py`
- `~/.config/PINCE/pinceinit_after_attach.py`

If they do not exist, PINCE creates them as empty files on startup.

## Which File Should I Use?
### `gdbinit`
Use this for GDB commands that should run once per GDB initialization.

Good for:
- GDB settings
- GDB convenience variables
- Custom GDB commands

Example:
```
set print pretty on
set pagination off

define myregs
    info registers
end
```

### `gdbinit_after_attach`
Use this for GDB commands that should run after attaching to a process or creating a new process.

This file is also sourced during every GDB initialization when PINCE loads its GDB Python helpers, so keep its commands safe to run more than once.

Good for:
- Process-specific GDB settings
- Commands that depend on a target process being available
- GDB convenience variables you want refreshed after changing process

Example:
```
set follow-fork-mode child
set detach-on-fork off
set $my_value = 0
```

For custom commands you always want available, `gdbinit` is usually a better place since it runs once per GDB initialization rather than again after attaching.

### `pinceinit.py`
Use this for Python code that should run once per GDB initialization.

This runs on the PINCE side as a normal Python module. It does not run inside GDB, so you cannot use `gdb.execute()` here.

Good for:
- Helper functions for the Libpince Engine
  - Functions from `pinceinit.py` are importable from Libpince Engine, but they are not added as plain names automatically. Use `import pinceinit` or `from pinceinit import my_helper` first.
  - If `pinceinit.py` fails while loading, importing it later from Libpince Engine will fail too. Check the logs for the Python traceback.
- Python utilities you do not want to rewrite every session
- Importing `libpince` helpers

Example:
```python
from libpince import debugcore

def read_rax():
    return debugcore.parse_and_eval("$rax")
```

After this file runs, functions like `read_rax()` can be reused from your own scripts.

### `pinceinit_after_attach.py`
Use this for Python code that should run after attaching to a process or creating a new process.

This also runs on the PINCE side, not inside GDB.

Good for:
- Automatic setup after attach
- Small scans you always run for a specific target
- Process-specific helper variables or functions

Example:
```python
from libpince import debugcore, utils

pid = debugcore.currentpid
process_name = utils.get_process_name(pid)
print(f"Attached to {process_name} ({pid})")
```

## Execution Order
When PINCE initializes GDB:
1. PINCE starts GDB with `--nx`
2. PINCE loads its internal GDB Python helpers
3. The internal helper sources `~/.config/PINCE/gdbinit_after_attach`
4. The helper applies PINCE's GDB settings
5. PINCE sources `~/.config/PINCE/gdbinit`
6. PINCE runs `~/.config/PINCE/pinceinit.py`

When PINCE attaches to a process or creates a new one:
1. PINCE attaches to or starts the target
2. PINCE reloads its GDB Python helpers
3. The helper sources `~/.config/PINCE/gdbinit_after_attach` and reapplies PINCE's GDB settings
4. PINCE runs `~/.config/PINCE/pinceinit_after_attach.py`

PINCE can reinitialize GDB during the same application session, including after a target exits, when switching targets or after changing the configured GDB executable. The complete GDB initialization sequence then runs again, so keep all four init files safe to rerun.

PINCE also applies these GDB settings during its GDB init helper:
- `set disassembly-flavor intel`
- `set case-sensitive auto`
- `set code-cache off`
- `set stack-cache off`

## GDB Files vs Python Files
The `gdbinit` files run inside GDB. Use GDB commands and GDB syntax there.

The `pinceinit.py` files run inside PINCE as Python. Use Python syntax there.

This means:
- `gdbinit` can use commands like `set`, `define`, `source`, `break`
- `pinceinit.py` can import Python modules and use `libpince`
- `pinceinit.py` cannot use `gdb.execute()` because it is not running inside GDB's Python runtime

## Troubleshooting
If a GDB init command fails, check the GDB output / logs.

If a Python init file fails, PINCE logs the Python traceback. Check the log file before assuming the file did not run.

If you really need to load another GDB file, put a `source` command in one of the GDB init files:
```
source /path/to/your/file.gdb
```

## Libpince Scripts
The Python init files are useful together with the [Libpince Engine](https://github.com/korcankaraokcu/PINCE/wiki/Libpince-Engine).

You can define helper functions in `pinceinit.py`, then call them from the Libpince Engine later instead of rewriting them every session.

You can open the Libpince documentation from the Memory Viewer with `Help -> Libpince`.