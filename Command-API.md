Here you can understand how to use the library for your own scripts, this library allows the developer to create their own custom chat commands by just calling one method, as an overview, you can create your own commands by simply doing something like the next example:

### Example

```cpp
init() {
  setCommand("hello",::command_helloWorld);
}

command_helloWorld(player, args) {
  player iPrintLn("Hello world!");
}
```

Or you could even specify a condition for the command to be executed
```cpp
init() {
  setCommand("hello",::command_helloWorld,::command_helloWorld_condition);
}

command_helloWorld(player, args) {
  player iPrintLn("Hello world!");
}

command_helloWorld_condition(player, args) {
  if (IsAlive(player)) {
    player iPrintLn("Hello world!");
  }
}
```
## In-depth Guide
Now let's start with a guide on how to use the library for your own development, It's quite simple I promise.

### Implementing the library
Although you can place the library wherever you want inside the storage, I'd recommend you to place it inside **scripts\amrv\** as is where any APIs or script might search and it wont disturb to your **zm** or **mp** folders, in fact, you can use for both multiplayer and zombies scripts.

If you followed my recomendation, to be able to use the library you would then just add this line of code and it will work perfectly.
`#include scripts\amrv\_command_api;`
If you placed it somewhere else, then the path should point towards the location of the file, being the root folder the storage of the game.

### Declaring commands
I'd recommend you to declare the commands inside the `init()` method but as the checking is dynamic you should be able to place
