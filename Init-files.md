PINCE has two types of init files: `gdbinit` and `pinceinit`, they all can be found in `~/.config/PINCE/`. `gdbinit` and `pinceinit` are called when PINCE gets executed, `gdbinit_after_attach` and `pinceinit_after_attach` are called when created or attached to a process.

### GDBINIT FILES
You can create your own gdb commands with the `gdbinit` file and then call them within GDB Console of PINCE. It's pretty useful, for full documentation please check [here](https://sourceware.org/gdb/onlinedocs/gdb/Sequences.html)

### PINCEINIT FILES
You can use `pinceinit` files to create your own libpince scripts. Check tests folder for examples. You can use MemoryViewer->Help->libpince for the complete documentation of the available libpince functions and members.