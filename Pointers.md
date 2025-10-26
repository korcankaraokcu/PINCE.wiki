## What are pointers?
Simply put, Pointers are a type of variable that store a memory address in them.

Normal variables can be different types, like int (integers) and floats (decimals). They store values, like a player's HP amount or how much ammo they have.

Pointers' purpose is to store a memory address of a variable (or more, but let's keep it simple) so you can always reference a particular variable during a program's (or a pointer's) lifetime.

## Why do we need them?
Games are complex programs, most of them will never store a player's HP amount in a simple variable that always has the same address. Instead, those variables are usually allocated/created during runtime in structures/classes that define a Player entity.

This results in the address for Player's HP to be random every time you restart the game, which is where Pointers come in clutch as you can use them to point to addresses allocated during runtime and find the variables you're looking for every time, even after restarting the game.

## How do they solve the issue of variables being random?
There are a lot of ways where pointers' address tracing solves this issue, but a common one is by finding a stable pointer chain path that will eventually point to your desired value.

Going in-depth about how they work is a bit out of scope for this quick introduction so if you want to know more about how exactly they work, you can check out [Cheat Engine wiki](https://wiki.cheatengine.org/index.php?title=Tutorials:Pointers) about this or look up any online tutorial to satisfy your curiosity itch.

## Do we need to manually find and trace pointers every time?
No, generally tracing them manually is not necessary. This is why most game focused RE tools do include a [Pointer Scanner](https://github.com/korcankaraokcu/PINCE/wiki/Pointer-Scanner).