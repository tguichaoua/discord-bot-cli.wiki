# Parser
> Since 7.0.0

## Introduction
To convert command arguments as string into usable value, `discord-bot-cli` use a system of parser. This system exploit the TypeScript type safety to ensure that argument are correctly used.

To do so, every parser inherit from the abstract class `Parser<T>`, where `T` is the type of the parsed argument.

It's also possible to extend by creating your own parser (see [Create A Custom Parser](https://github.com/tguichaoua/discord-bot-cli/wiki/Create-A-Custom-Parser)).

## Build-in parsers
Build-in parser can be acceded via the `Parsers` object. They covers commun type (`string`, `integer`, `float` and `boolean`) and discord related types (`User`, `Role`, `Channel`).

```ts
import { makeCommand, Parsers  } from "discord-bot-cli";

const cmd = makeCommand("foo", {
    args: { 
        a: { parser: Parsers.string },
        b: { parser: Parsers.integer },
        c: { parser: Parsers.float },
        d: { parser: Parsers.boolean },
        e: { parser: Parsers.user },
        f: { parser: Parsers.role },
        g: { parser: Parsers.channel() },
    },
});

cmd.executor = async ({a, b, c, d, e, f, g}, _f, _) => {
    // a : string
    // b : number
    // c : number
    // d : boolean
    // e : User
    // f : Role
    // g : Channel
};
```

## Union
`Parsers.union(...parsers)` creates a parser whose type is an union of the types of the parsers passed as argument.

```ts
import { makeCommand, Parsers  } from "discord-bot-cli";

const cmd = makeCommand("foo", {
    args: { 
        a: { parser: Parsers.union(Parsers.float, Parser.string) },
        b: { parser: Parsers.union(Parsers.user, Parser.channel(), Parsers.role) },
    },
});

cmd.executor = async ({a, b, c, d, e, f, g}, _f, _) => {
    // a : number | string
    // b : User | Channel | Role
};
```

**Note**: since union try to parse the value using the parsers in the same order as provided, `Parsers.union(Parsers.float, Parser.string)` and `Parsers.union(Parsers.string, Parser.float)` will not return the same result. The former will firstly try to parse the value as a `number` and will return the value as `string` if fail. But the latter will always return the value as `string`, even if the value can be parse as `number`.

### Discriminnated Union
> 🚧 Section not ready yet.

## Post condition
> 🚧 Section not ready yet.

## Transformation
> 🚧 Section not ready yet.
