## "I get an error about not finding ".git" folder!"
You downloaded the zip file instead of cloning the repository or using the AppImage by following the [instructions](https://github.com/korcankaraokcu/PINCE?tab=readme-ov-file#installing-and-running-pince).

## "My process keeps freezing randomly while I'm attached with PINCE!"
You're most likely catching a signal that is unhandled where GDB's default behaviour is to stop the program and print it on the terminal.

You can find a fix for this [here](https://github.com/korcankaraokcu/PINCE/wiki/Signal-Behaviour).

## PINCE freezes/crashes while scanning
If you encounter freezes/crashes while scanning, check to make sure you're not using expensive scanning options as those can trigger a ***Segmentation Fault*** from running out of memory. An example of an expensive scan is running **`Int(any)`** or **`Float(any)`** with **`UNKNOWN`** scan type. 

Try reducing it to **`Int32`** or **`Float32`** first and try to find your variable that way. You can also use the **`BETWEEN`** scan type instead of **`UNKNOWN`** if you know the range of your value. If you can't find your variable this way then you can try with lower or higher Int/Float types.

### Why does this happen with specific options?
The reason for this is our variable scanning library, ***libscanmem***, holds the scanned variables in memory and doesn't cache them to a file on storage. This cost is doubled as we always keep a list of variables from the last scan for the **`Undo Scan`** feature, which means that for **`Int(any)`** and **`UNKNOWN`** scan type, you will pretty much hold all possible Int values in memory twice on the first scan. This will cause a crash on systems with low available memory.

Until this is changed so we can cache stuff to the disk once we reach a certain memory threshold, stay clear from using these expensive scanning options, unless you're attached to a small game that doesn't use much memory. AAA games and emulators will most likely give you a crash as these consume a lot of memory.

## "The values I find do not work anymore after restarting the game!"
Most games won't store values as static addresses so you need to use [Pointers](https://github.com/korcankaraokcu/PINCE/wiki/Pointers) to find a persistent and static path to your value.

## "The values I find do not work anymore after restarting the game!"
Most games won't store values as static addresses so you need to use [Pointers](https://github.com/korcankaraokcu/PINCE/wiki/Pointers) to find a persistent and static path to your value.

## "I'm having some issues trying to work on Java games, like crashes."
You need to follow the steps in this [link](https://github.com/korcankaraokcu/PINCE/wiki/Working-on-Java) if you want to work on Java games.

## "I run the AUR package and I'm having some issues."
As stated [here](https://github.com/korcankaraokcu/PINCE?tab=readme-ov-file#users), **we're not the maintainers of the AUR package and do not officially support it!** Only raise an issue if you can reproduce the problem on our AppImages/local builds.

The reason for this is that we've seen issues that are exclusive to AUR installs, which might be from the use of package versions that are not the ones enforced by us.

**This does not mean that we won't help users that run the AUR package!** It just means "please make sure your issue does not happen only on AUR".