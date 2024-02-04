There are a few things you should know before working on Java games:
- Don't attach to the launcher, attach to java itself. There should be a java process listed right after the launcher, that's your target
- Java uses big endian, switch your scanning mode to big endian, also make sure that you are working with the correct types in the address table
- The constant SIGSEGV you encounter is a part of the design, read more in here -> https://stackoverflow.com/a/27242060, you can disable SIGSEGV signal from the settings. I'll try to create a setting specifically for Java processes soon