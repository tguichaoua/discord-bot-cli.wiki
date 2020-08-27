`help` is a build-in command that provide information about how to use a command to the user.

## Behaviour

#### `help`
If the command is executed without argument, the command reply with a generic help text (where `!` is replaced by the prefix used):
```
Type `!list` to get a list of all commands or `!help <command name>` to get help on a command.
```
This text can be customised with the [localization](https://github.com/tguichaoua/discord-bot-cli/wiki/Localization) at `help.default`.

#### `help <command name>`
The command name can either a top level command (`help cmd`), a sub command (`help cmd reload`) or an alias (`help cmd r`).

If the command name is invalid, `help` reply with:
```
The command/sub-command `foo` cannot be found.
```
This text can be customised with the [localization](https://github.com/tguichaoua/discord-bot-cli/wiki/Localization) at `help.commandNotFound`.

If the command is found `help` call `Command#help` that will execute the suitable help handler.
Theire is 3 levels of help handler:
1) command
2) command set
3) default

##### 1) command

It's possible to attach a help handler to the command in its [definition](https://github.com/tguichaoua/discord-bot-cli/wiki/Create-a-command#command-settings):

```ts
const cmd = makeCommand("ping", {
    useHelpOnSubs: true,
    help: async (command, { message, options, commandSet }) => {
        await message.channel.send(`Command name is ${command.name}`);
    },
});
```
This handler is called when help is required for this command but not for the sub commands, except if `useHelpOnSubs` is set to `true` in this case the handler is also called when help is required for sub commands.

##### 2) command set

It's possible to attach a help handler to a command set. This handler is called when help is required by a command from the set and if the command's own help handler is not defined.

```ts
const commands = new CommandSet({ prefix: "!" });

commands.helpHandler = async (command, { message, options }) => {
    const help = HelpUtils.commandRawHelp(command, options.localization);
    const text = `
**Command name**: ${command.name}
**Full name**: ${help.fullName}
`;
    await message.reply(text);
};
```

##### 3) default
This help handler is called if there is not command level handler nor command set level handler.

This handler produce a embed message with automaticaly generated data from the command.

## Customise help behaviour
> WIP

There is two way to customise: using a help handler on either the command or either on the `CommandSet`, or override the build-in command.

### Using the help handler

(see the above section to attach the help handler)

The help handler is a function that must return either `void` or either `Promise<void>` and take two arguments:
- `command`: the command that required help.
- `context`: an object
  - `message`: the message that execute the help command.
  - `options`: the `CommandSetOptions` used.
  - `commandSet`: the `CommandSet` that parse the command.

### Overriding the build-in command

Instead of loading the build-in command, you can create your own command named `help` (see [create a command](https://github.com/tguichaoua/discord-bot-cli/wiki/Create-a-command))

You can check the implementation of the build-in command:
[help.cmd.ts](https://github.com/tguichaoua/discord-bot-cli/blob/master/src/commands/help.cmd.ts)


