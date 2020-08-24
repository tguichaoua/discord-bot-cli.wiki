
> **_NOTE:_**  The following tutorial use typescript, some functionality may not work in javascript.

# Create command file
You can create a template file for command by running this command `npm run cmd -- /path/to/folder/commandName` (see [Setup](https://github.com/baanloh/discord-bot-cli/wiki/Installation-and-Setup#setup)) or by creating a file with `.cmd.ts` extension and copy-paste the template code.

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
- **The command name**: the name to type to execute this command.
- **The command definition**: an object that contain some properties to define the command's behaviour.

It return an object that must be exported by default and contain data used by `CommandSet` to load the command.  
It contain also a handler `executor` to attach a function that will be called when the command is executed.

# Executor

The executor is a function that take 3 arguments: 
- **Parsed argument** (see [Arguments](#arguments))
- **Parsed flags** (see [Flags](#flags))
- **Contextual data** (see [Contextual Data](#contextual-data)).

# Arguments

```ts
const cmd = makeCommand("ping", {
    description: "A test command.",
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
- **type** : The type of the argument. Either `string`, `boolean`, `integer`, `float`, `user`, `role`, `channel`, `guild`, `channel`, `dm channel`, `text channel`, `voice channel`, `category channel`, `news channel` or `store channel`
- **description** *(optional)* : A description of the argument.
- **optional** *(optional)* : A boolean the determine if the argument is optional or not. (default if false).
- **defaultValue** *(optional)* : The value returned if the argument is not provided.
- **validator** *(optional)* : A function that take the parsed value and return true if valid, false if invalid. If the returned value is a string, it considered as invalid and the returned string is send as reply message to the user that execute the command.

The order of arguments is important, it determine the order in wich argument must be passed. Also optional arguments must come after non-optional arguments.

# Flags
```ts
const cmd = makeCommand("ping", {
    description: "A test command.",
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
- **type** : The type of the flag. (see Argument type)
- **description** *(optional)* : A description of the flag.
- **defaultValue** *(optional)* : The value returned if the flag is not provided.
- **shortcut** *(optional)* : The shortcut version of the flag.
- **validator** *(optional)* : See Argument validator.

# Contextual Data

The third argument of the exector contains following values:
- `message` The message that execute the command.
- `guild` The guild where the command is executed.
- `member` The guild member that execute the command.
- `options` The `ParseOptions` object that contains options passed to `CommandSet` when message has been parsed.
- `commandSet` The `CommandSet` object that execute the command.
- `rest` An array of string, containing unused arguments.

# Command Settings

```ts
const cmd = makeCommand("ping", {
    description: "A test command.",
    ignore: true,
    guildOnly: true,
    devOnly: true,
    deleteMessage: true,
    clientPermissions: ["ADMINISTRATOR"],
    userPermissions: ["ADMINISTRATOR"],
    throttling: { count: 300, duration: 30 * 60, includeAdmins: true },
    useThrottlerForSubs: true,
    canUse: (user, message) => user.username !== "bob",
    useHelpOnSubs: true,
    help: async (command, { message, options, commandSet }) => {
        await message.channel.send(`Command name is ${command.name}`);
    },
});
```

- **`ignore`**: if set to true, this command will not be loaded (default is `false`).
- **`guildOnly`**: if set to true, the command can only be executed from a server (default is `false`).
- **`devOnly`**: if set to true, only users registred as dev in `ParseOptions` can see and execute this command (default is `false`).
- **`deleteMessage`**: if set to true, the command message will be deleted after command execution. (default is `false`).
- **`clientPermissions`**: an array of permissions that the client must have to perform the action. If the client has not the required permissions, `CommandSet#Parse` return the status `client permissions`.
- **`userPermissions`**: an array of permissions that the user must have to perform the action. If the user has not the required permissions, `CommandSet#Parse` return the status `unauthorized user`.
- **`throttling`**:
  - **`count`**: how many time the command can be used before being throttled.
  - **`duration`**: how many seconds before the throttler is reset.
  - **`includeAdmins`**: if set to true, admins are also subject to the throttler. (default is `false`)
- **`useThrottlerForSubs`**: if set to true, the sub commands will use this command's throttler. (default is `false`)
- **`canUse`**: a handler that is executed before the command to determine if the user is allowed to use the command. The handler can return one of the following values:
  - `true`: the user is allowed.
  - `false`: the user is not allowed. `CommandSet#Parse` return status `unauthorized user`.
  - any `string`: the user is not allowed. `CommandSet#Parse` return status `unauthorized user`. The returned string is send as message replying.
- **`useHelpOnSubs`**: if set to true, the `help` handler of this command is also called for sub commands.
- **`help`**: this handler is called when the build-in command `help` is called on this command instead of the default help handler.

# Sub commands

It's possible to define sub command, by providing a `CommandDefinition` in `subs`.  

```ts
const cmd = makeCommand("ping", {
    description: "A test command.",
    subs: {
        foo : {
            description: "",
            args: { },
            flags: { },
        },
        goo : {
            subs: {
                hoo : { }
            }
        }
    }
});

cmd.subs.foo.executor = async ({}, {}, {}) => {

}

cmd.subs.goo.subs.hoo.executor = async ({}, {}, {}) => {

}
```
Sub commands are can be executed with the following syntax:  
`ping foo` or `ping goo hoo`

# Sub command settings

Sub commands can also define command settings (see [Command Settings](#command-settings)). The value of undefined sub command settings are based on parent command settings instead of the default value. You can overwrite this behaviour by adding `inherit: false` to the sub command.

```ts
const cmd = makeCommand("ping", {
    description: "A test command.",
    guildOnly: true,
    subs: {
        foo : {
            description: "",
            guildOnly: false,
            args: { },
            flags: { },
        },
        goo : {
            subs: {
                hoo : { inherit: false }
            }
        }
    }
});
```

In the example above, `ping` and `goo` are guild only; `foo` and `hoo` are not.