I'll upload videos and pictures when the first release(1.0.0) is done. Until that day, this will remain as a text guide

### Attaching:
Click the computer icon on top-left to select the process
### PINCE working logic:
It's the same with gdb's all-stop mode. You have to stop your process to make PINCE work, if you try to use PINCE without stopping, you'll get the "inferior is running" exception from the terminal. **Press F1 to pause, F2 to break and F3 to continue the process***(You can configure these hotkeys in settings)*. Once the process have been stopped, the title that shows process name and PID will turn red and there'll be a text next to it as "[stopped]".  
Btw, there's almost no difference between pausing and breaking the process, the only difference is PINCE doesn't update Memory Viewer screen when you pause. Pausing instead of breaking is really useful when you are doing something other than debugging because you won't be losing your old debug info(view of Memory Viewer screen). Seeing the disassemble screen reset itself whenever you stop the process is pretty annoying(especially if you forgot to bookmark the address you are working on).
### Using GameConqueror with PINCE
Memory searching isn't implemented yet, so you'll have to use GameConqueror with PINCE for now. But unfortunately, you can't attach to the same process with both at the same time. So, you have to detach PINCE first to use GC. To do this, open GDB Console from top right and execute the command "phase-out" then do anything you want with GC. After you are done with GC, attach back to the process by executing "phase-in" and enjoy debugging features of PINCE.
### Variable Inspection&Modification:
To add variables click the "AddAddressManually" button and select the type of the variable with an expression, expression can be a function name with an offset(malloc, printf+42, _start+567 etc.) or an address(0x00400000 etc.). To modify the contents of list elements, just double click on them and edit as you like. Multiple selection works. Smart casting mechanism will try to understand your expression in the most retarded ways, this lets you set "ff" to a float variable(it'll be 255.0).
### About GDB Expressions
GDB expressions are used in many input fields of PINCE. Once you understand it, you'll feel even more comfortable while using PINCE. For instance, lets look how you can use it for displaying data. In AddAddressManually dialog, try typing any widely used library function(such as malloc, open, printf, scanf etc). PINCE will return the value residing in the function's starting address. If you press OK button, PINCE will add the function's address and it's value to address list.


Neat, right? You can use this information to set registers on the fly as well! Double click on the registers and try typing a function name in the field, starting with a "\*" character(*printf, *malloc etc.). You'll see that the registers will be set to the starting address of the function.

There's another use case in AddAddressManually dialog, you can allocate memory on demand! If your input is in quotes it's treated as a string, if your input is in curly brackets, it's treated as an array of variables(for instance: "asdf"=string, {0x00ffba42}=integer(4byte), {0x00000023,0x00513245,..}=array of 2 integers. Thanks to GDB expressions, after pressing OK button PINCE will display the allocated memory address for you to use that variable right away!

You can also use GDB expressions for setting breakpoint conditions, check the condition dialog for examples.
### Extending PINCE with .so files
If you need to execute a function from a .so file within gdb, there's an automated way of doing it.

1-) Open the GDB Console by clicking the console icon from top right in the main window. Execute the command `pince-init-so-file` with the path of the .so file as the parameter. I'll use the C code located at "/PINCE/libPINCE/gdb_python_scripts/tests/example.c" for this tutorial. If you don't know how to compile your code into a .so file, check "Notes.txt" file in the same directory with "example.c". Here's the code for the first step:  
`pince-init-so-file /home/korcan/PINCE/libPINCE/gdb_python_scripts/tests/example.so`

2-Optional) See loaded functions by executing the command `pince-get-so-file-information`

3-) Execute the function you want with the command `pince-execute-from-so-file` as python code by using the variable `lib`. In "example.c" we have a function called "hello_world". It takes an integer as the parameter and prints "Hello World! for n times" for n times and returns n+1 as an integer. To call that function, execute this command:  
`pince-execute-from-so-file lib.hello_world(3)`  
You have to write the the parameter as a python code. The variable `lib` holds all members of the loaded so file. PINCE will assign the result of the call to a gdb convenience variable. For our example, you'll see something like this:  
`"$28 = 4"`  
"$28" is the gdb convenience variable and "4" is the result returned from the call. Now you can use that gdb convenience variable in other gdb commands as well. For instance, executing `set *0x00400000=$28` will set the value of address 0x00400000 to 4.

If this stuff looks too tedious, you can create a short script and call it with the command `source`. If we try to create a script with the commands above, it'll look like this:  
___________________________________________________________________________________
pince-init-so-file /home/korcan/PINCE/libPINCE/gdb_python_scripts/tests/example.so  
pince-get-so-file-information  
pince-execute-from-so-file lib.hello_world(3)  
___________________________________________________________________________________
Now, save it somewhere. Let's say you saved it as "load_so_file". You can now call it like this:
`source /home/korcan/load_so_file`
### PINCE working modes:
**All-stop:** PINCE's working mode by default, this is same with the [gdb's all-stop mode](https://sourceware.org/gdb/onlinedocs/gdb/All_002dStop-Mode.html)  
**PINCE-non-stop:** This is similar to [gdb's non-stop mode](https://sourceware.org/gdb/onlinedocs/gdb/Non_002dStop-Mode.html). But! It has a very unique mechanism which lets PINCE to run *ANY* gdb command without stopping. With gdb's non-stop mode you can also achieve this feature on some commands, but you'll have to stop the target again for running most of the commands. PINCE-non-stop mode avoids this by injecting a thread to the target and then interrupting it. Whenever a command that requires stopping runs, PINCE automatically switches to that thread, runs the command and then switches back to the old thread. This is the true non-stop mode. But unfortunately, I had to drop the support for this mode. As I'm getting close to the debugging part of this project, I've noticed that PINCE-non-stop mode is going to cause some serious problems because of concurrency. Also PINCE needs hookpost feature of gdb for this and it's broken at some critical parts. The old codes that made this mode alive can be found in the "pince-non-stop-files" folder. This mode [WILL RISE FROM IT'S GRAVE](https://www.youtube.com/watch?v=hihEhsdwiIk) once the basic features of PINCE has been done.
### Logging:
All PINCE&GDB logging output is redirected to the terminal. Separate log file of GDB can be found in "/tmp/PINCE-connection/$pid/gdb_log.txt" or viewed from View->GDB Log File in Memory Viewer window  
______________________________________________________________________________   
Have some [music](https://www.youtube.com/watch?v=WKnVaDwUg5s) fam  
______________________________________________________________________________   