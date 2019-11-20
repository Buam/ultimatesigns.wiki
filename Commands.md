Commands can easily added to signs that will be executed if a player left- or right-clicks on a sign.

## Adding, removing and editing commands
You can add a command to a sign using the `/ultimatesigns cmd add` command.

You can remove commands with the `/ultimatesigns cmd remove` command and edit commands with `/ultimatesigns cmd edit` respectively.

## Scripting
There are multiple ways to modify the behavior of commands. They can either be put in front of commands (command modifiers) or stand on their own (statements). 

### Command Modifiers
* `(left)` and `(right)` to only execute a command if the sign was left or right clicked
* `(silent)` to hide messages this command may send to the player
* `(console)` to execute a command as the console
* ``