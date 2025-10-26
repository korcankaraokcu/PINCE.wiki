**Some programs might make extensive use of signals. When this happens, GDB tends to stop the process very frequently, but the solution is simple:**

1. Find the signal that pauses the process by checking the gdb output in the terminal. It should look something like this:

`~"1 \"process_name\" received signal SIGNAME, info about the signal`

2. In the main window, open Settings -> Debug -> Handle Signals and then choose the signals you want to ignore