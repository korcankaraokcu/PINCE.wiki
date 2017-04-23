PINCE has two gdbinit files, both can be found in `~/PINCE_USER_FILES/`. `gdbinit` is called when PINCE gets executed, `gdbinit_after_attach` is called when created or attached to a process. You can create your own gdb commands with the gdbinit file and then call them within GDB Console of PINCE. It's pretty useful, for full documentation please check [here](https://sourceware.org/gdb/onlinedocs/gdb/Sequences.html)

It's also useful if you encounter [pausing after resuming problems](https://github.com/korcankaraokcu/PINCE/issues/26). But the solution is simple:

1-)Find the signal that pauses the process by checking the gdb output in the terminal. It should look something like:

`received signal SIGNAME, info about the signal`

2-)Append this line to your gdbinit file: `handle SIGNAME nopass`. Replace `SIGNAME` with the name of your signal