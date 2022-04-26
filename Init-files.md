PINCE has two types of init files: `gdbinit` and `pinceinit`, they all can be found in `~/.config/PINCE/`. `gdbinit` and `pinceinit` are called when PINCE gets executed, `gdbinit_after_attach` and `pinceinit_after_attach` are called when created or attached to a process.

### GDBINIT FILES
You can create your own gdb commands with the gdbinit file and then call them within GDB Console of PINCE. It's pretty useful, for full documentation please check [here](https://sourceware.org/gdb/onlinedocs/gdb/Sequences.html)

It's also useful if you encounter [pausing after resuming problems](https://github.com/korcankaraokcu/PINCE/issues/26). But the solution is simple:

1-)Find the signal that pauses the process by checking the gdb output in the terminal. It should look something like:

`received signal SIGNAME, info about the signal`

2-)Append one of these lines to your gdbinit file by replacing `SIGNAME` with the name of your signal: 
- `handle SIGNAME nostop noprint` -> Ignores the signal but passes it to the process
- `handle SIGNAME nopass` -> Ignores the signal completely, process won't be able to see it

### PINCEINIT FILES
You can use `pinceinit` files to create your own libPINCE scripts. Check tests folder for examples. You can use MemoryViewer->Help->libPINCE for the complete documentation of the available libPINCE functions and members.