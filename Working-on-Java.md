**There are a few things you should know before working on Java games:**
- ***Don't attach to the launcher, attach to Java itself.*** There should be a Java process listed right after the launcher which will be your attach target.
- ***Java uses big endian***. Switch your scanning mode to big endian and also make sure that you are working with the correct types in the address table.
- ***Segfault signal (SIGSEGV) should be ignored for Java processes to provide a smoother experience.*** Java processes use segfault signal for memory management and this causes constant stops since GDB stops on SIGSEGV by default.
  - By default, SIGSEGV ignore should be enabled in **`Settings -> Java`**.
  - If that option does not work correctly because our Java autodetection fails, you can manually override SIGSEGV settings in [here](https://github.com/korcankaraokcu/PINCE/wiki/Signal-Behaviour).
  - You can also read more about Java and SIGSEGV in [here](https://stackoverflow.com/a/27242060).