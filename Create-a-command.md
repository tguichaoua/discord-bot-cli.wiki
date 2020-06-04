> **_NOTE:_**  This section is not complete yet.  

> **_NOTE:_**  The following tutorial use typescript, some functionality may not work in javascript.

# Create command file
You can create a template file for command by running this command `npm run cmd -- /path/to/folder/commandName` (see <a href="https://github.com/baanloh/discord-bot-cli/wiki/Installation-and-Setup#setup">Setup</a>) or by creating a file with `.cmd.ts` extension and copy-paste the template code.

### Command template
```ts
import { makeCommand } from "discord-bot-cli";

const cmd = makeCommand("$NAME$", {
    description: "DESCRIPTION"
});

cmd.executor = async ({ }, { }, { }) => {

};

export default cmd;
```

# `makeCommand`

The `makeCommand` function take 2 arguments: 
- The command name: the name to type to execute this command.
- The command definition: an object that contain some property to define command behaviour.

It return an object that must be exported by default and contain data used by `CommandSet` load the command.
It contain also a variable `executor` to attach a function that will be called when the command is executed.

# Executor

The executor is a function that take 3 arguments: parsed command argument (see <a href="#">Arguments</a>), parsed flags (see <a href="#">Flags</a>) and contextual data (see <a href="#">Contextual Data</a>).

# Arguments

```ts
const cmd = makeCommand("$NAME$", {
    description: "DESCRIPTION",
    args: {
        foo: { type: "string", description: "This is the foo argument !"},
        goo: { type: "user", optional: true },
        hoo: { type: "number", optional: true, defaultValue: 1, validator: v => v < 1 ? "hoo must be at least 1 !" : true; }
    }
});

cmd.executor = async ({ foo, goo, hoo }, { }, { }) => {

};
```
An argument is defined by the following properties :
- type : The type of the argument. Either `string`, `boolean`, `integer`, `float`, `user`, `role`, `channel`, `guild`, `channel`, `dm channel`, `text channel`, `voice channel`, `category channel`, `news channel` or `store channel`
- description (optional) : A description of the argument.
- optional (optional) : A boolean the determin if the argument is optional or not. (default if false).
- defaultValue (optional) : The value returned if the argument is not provided.
- validator (optional) : A function that take the parsed value and return true if valid, false if invalid. If the returned value is a string, it considered as invalid and the returned string is send as reply message to the user that execute the command.

The order of arguments is important, it determin the order in wich argument must be passed. Also optional arguments must come after non-optional arguments.

# Flags
```ts
const cmd = makeCommand("$NAME$", {
    description: "DESCRIPTION",
    flags: {
        foo: { type: "string", description: "This is the foo flag !", shortcut: "f"},
        goo: { type: "user", shortcut: "G" },
        hoo: { type: "number", defaultValue: 5 }
    }
});

cmd.executor = async ({ }, { foo, goo, hoo }, { }) => {

};
```
A flag is defined by the following properties :
- type : The type of the flag. (see Argument type)
- description (optional) : A description of the flag.
- defaultValue (optional) : The value returned if the flag is not provided.
- shortcut (optional) : Define the shortcut version of the flag.
- validator (optional) : see Argument validator.

# Contextual Data

The third argument of the exector contains following values:
- `message` The message that execute the command.
- `guild` The guild where the command is executed.
- `member` The guild member that execute the command.
- `options` The `ParseOptions` object that contains options passed to `CommandSet` when message has been parsed.
- `commandSet` The `CommandSet` object that execute the command.
- `rest` An array of string, containing unused arguments.

