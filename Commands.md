Commands are the core of the framework and is the implementation of your own commands the only thing that you should worry about. To implement new commands you just have to extend the correct class depending on the [[command type|Command-types]] that you wish to implement and to annotate your command class with the annotation `@TelegramCommand`.

The annotation `@TelegramCommand` has a mandatory attribute: `name`, that indicates what the name of your command is. For more information about  command names, read [[this|Name-of-commands]]. If your command is not annotated with the annotation `@ TelegramCommand` it will be silently ignored.

Information related to the commands here:
* [[Name of commands | Name-of-commands]]
* [[Command groups | Command-groups]]
* [[Command types | Command-types]]
   * [[Simple commands | Simple-commands]]
   * [[Multistage commands | Multistage-commands]]
