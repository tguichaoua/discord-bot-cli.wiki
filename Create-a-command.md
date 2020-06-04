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
        hoo: { type: "number", optional: true, defaultValue: 5 }
    }
});

cmd.executor = async ({ foo, goo, hoo }, { }, { }) => {

};
```