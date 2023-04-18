Here you can understand how to use the library for your own scripts, this library allows the developer to create their own custom chat commands by just calling one function, as an overview, you can create your own commands by simply doing something like the next example:

### Example

```cpp
init() {
  setCommand("hello",::command_helloWorld);
}

command_helloWorld(player, args) {
  player iPrintLn("Hello world!");
}
```
This command will allow the player to use `/hello` to execute the command and print _Hello world!_ for themselves, but only if they are alive.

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
This command will allow the player to use `/hello` to execute the command and print _Hello world!_ for themselves.

## In-depth Guide
Now let's start with a guide on how to use the library for your own development, It's quite simple I promise.

### Implementing the library
Although you can place the library wherever you want inside the storage, I'd recommend you to place it inside `scripts\amrv\` as is where any APIs or script might search and it wont disturb to your **zm** or **mp** folders, in fact, you can use for both multiplayer and zombies scripts.

If you followed my recomendation, to be able to use the library you would then just add this line of code and it will work perfectly.
`#include scripts\amrv\_command_lib;`
If you placed it somewhere else, then the path should point towards the location of the file, being the root folder the storage of the game.

### Declaring commands
I'd recommend you to declare the commands inside the `init()` function but as the checking is dynamic you should be able to register the commands anywhere on the code. However, as a very important notice, keep in mind that no resources from the script are loaded until a command is declared, meaning that any call to a function to retrieve information from the script will result on a **undefined** variable or even a **exception**.

Having said that, declaring a command is pretty simple, the syntax is the next `setCommand(<command_label>,::<calling_function>[,::<validation_function>])`.

* **<command_label>** is the label (string) that the player must input for the command to be executed.
* **<calling_function>** is the name of the function that will process the command.
* [_Optional_] **<validation_function>** is a function that will be executed before the command and will act as a check to see if the command should be executed, this can implement a permission validation, conditional command or even include the command itself even if it's bad practise.

If you expect your command to be resource-consuming or just want to make sure it gets executed on its own thread no matter what, you can call `setThreadedCommand(<command_label>,::<calling_function>[,::<validation_function>])` it has the same parameters as the `setCommand` function.

### Adding the player to use the commands
The library has a built-in command that allows the player to use `/help` to get information about a desired command, you can add some information to show when they request help for your command insted of the default `No information provided by the developer` message, to do so its really simple.

Calling `setCommandHelp(<command_label>,<help_message>);` will cause any subsecuent calls to the `/help <command_label>` to show that message on the chat.

* **<command_label>** is the label (string) of the command.
* **<help_message>** is the message (string) that will be displayed as the help for that command.

### Removing commands WIP
Removing commands is not recommended but you can do so by using the function `deleteCommand(<command>)`. You really should try to avoid deleting commands, if you want to execute a conditional command then you should use the __validation function__ that commands allow.

* **<command>** is directly the command structure, not the label, this is to avoid deletion of commands implemented by other scripts.
 
### Download
In case you missed it, you can download the library from [here](https://github.com/TheAnsuz/GSC-AMRV/blob/main/amrv/_command_lib.gsc):