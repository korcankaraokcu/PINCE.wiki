## What Gets Logged?
PINCE has a few different logs and they are for different things.

The terminal output is the noisy one you see when launching PINCE from a terminal. It contains PINCE messages and, depending on your settings, GDB output too.

PINCE also has two file logs:
- `/tmp/PINCE/$pid/gdb_log.txt` for GDB output from the attached process
- `/var/log/pince.log` for PINCE's own Python/internal log

## Terminal GDB Output
The amount of GDB output printed to the terminal can be changed from **`Settings -> General`**.

There are 3 options:
- **Async**: GDB messages that happen outside a direct command response. Thread stops, signal stops and similar things show up here. Keep this on if you're trying to figure out which signal keeps stopping the target, then check [Signal Behaviour](https://github.com/korcankaraokcu/PINCE/wiki/Signal-Behaviour).
- **Command**: The output of GDB commands PINCE runs in the background. This can be a lot because disassembly, register reads, memory queries and similar things go through GDB.
- **Command info**: The command PINCE sent to GDB, plus some timing info. Useful when you want to know what PINCE asked GDB to do, not just what GDB replied with.

Turning these off does not disable PINCE features. It only hides that kind of debug output from the terminal.

## GDB File Logging
GDB file logging is controlled from **`Settings -> Debug -> GDB Logging`**. It is off by default.

When enabled, GDB writes to:
```text
/tmp/PINCE/$pid/gdb_log.txt
```

You can view it from the Memory Viewer with **`View -> GDB Log File`**.

The in-app viewer refreshes automatically and shows the last `20000` bytes, so it is good for checking what just happened. If you need the full thing, open the file itself.

This log is useful when GDB is acting weird, when a process keeps stopping for a signal or when terminal output would be too much spam.

## PINCE File Logging
PINCE writes its own log to:
```text
/var/log/pince.log
```

This is not the same as the GDB log. It is for PINCE's internal messages, Python exceptions, failed init files, GUI errors and similar stuff.

The file is cleared once when PINCE starts and is then used in "append" mode only afterwards so we do not have accumulated history from different launches. A new launch can replace earlier contents, so copy it promptly if you need to preserve a failure.

`/var/log/pince.log` records `INFO`, `WARNING`, `ERROR` and exception messages. `DEBUG` messages are printed to the terminal but are not written to this file.

Check this when PINCE itself is the thing having problems. For example, if a dialog errors, a Python init file fails or something works in GDB but PINCE does not show it properly.

## Which One Should I Check?
- Target keeps stopping on a signal: enable **`Async`** output or **`GDB Logging`**
- GDB command/result looks suspicious: enable **`Command`**, **`Command info`** or **`GDB Logging`**
- PINCE crashed, printed a traceback or a Python init file failed: check `/var/log/pince.log`
- You are reporting a bug: include `/var/log/pince.log`, plus the GDB log if the issue involves attaching, breakpoints, signals, disassembly, memory reads or writes