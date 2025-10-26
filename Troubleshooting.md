## I get an error about not finding ".git" folder!
You downloaded the zip file instead of cloning the repository or using the AppImage by following the [instructions](https://github.com/korcankaraokcu/PINCE?tab=readme-ov-file#installing-and-running-pince).

## My process keeps freezing randomly while I'm attached with PINCE!
You're most likely catching a signal that is unhandled where GDB's default behaviour is to stop the program and print it on the terminal.

You can find a fix for this [here](https://github.com/korcankaraokcu/PINCE/wiki/PROCESS-IS-FREEZING-CONSTANTLY).

## I'm having some issues trying to work on Java games, like crashes.
You need to follow the steps in this [link](https://github.com/korcankaraokcu/PINCE/wiki/Java-games) if you want to work on Java games.

## I run the AUR package and I'm having some issues.
As stated [here](https://github.com/korcankaraokcu/PINCE?tab=readme-ov-file#users), **we're not the maintainers of the AUR package and do not officially support it!** Only raise an issue if you can reproduce the problem on our AppImages/local builds.

The reason for this is that we've seen issues that are exclusive to AUR installs, which might be from the use of package versions that are not the ones enforced by us.

**This does not mean that we won't help users that run the AUR package!** It just means "please make sure your issue does not happen only on AUR".