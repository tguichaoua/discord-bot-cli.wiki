# Parser
> Since 7.0.0

## Introduction
To convert command arguments as string into usable value, `discord-bot-cli` use a system of parser. This system exploit the TypeScript type safety to ensure that argument are correctly used.

To do so, every parser inherit from the abstract class `Parser<T>`, where `T` is the type of the parsed argument.

It's also possible to extend by creating your own parser (see [Create A Custom Parser](https://github.com/tguichaoua/discord-bot-cli/wiki/Create-A-Custom-Parser)).

## Build-in parsers
Build-in parsers can be acceded via the `Parsers` object. They covers commun type (`string`, `integer`, `float` and `boolean`) and discord related types (`User`, `Role`, `Channel`).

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

cmd.executor = async ({a, b, c, d, e, f, g}) => {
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
        a: { parser: Parsers.union(Parsers.float, Parsers.string) },
        b: { parser: Parsers.union(Parsers.user, Parsers.channel(), Parsers.role) },
    },
});

cmd.executor = async ({a, b, c, d, e, f, g}) => {
    // a : number | string
    // b : User | Channel | Role
};
```

**Note**: since union try to parse the value using the parsers in the same order as provided, `Parsers.union(Parsers.float, Parser.string)` and `Parsers.union(Parsers.string, Parser.float)` will not return the same result. The former will firstly try to parse the value as a `number` and will return the value as `string` if fail. But the latter will always return the value as `string`, even if the value can be parse as `number`.

### Discriminnated Union
> 🚧 Section not ready yet.

## Post condition
> 🚧 Section not ready yet.

It's possible to add post conditions to parser. These conditions are predicates that is executed on the parsed value, and if they fails, the parsing of the value fail too.

A type guard can also be used. In this case, the type of the parser is also changed to match the type of the type guard.

```ts
import { makeCommand, Parsers } from "discord-bot-cli";

const WeekDays = ["monday", "thuesday", "wednesday", "thursday", "friday", "saturday", "sunday"] as const;
type WeekDay = typeof WeekDays[number]; // "monday" | "thuesday" | "wednesday" | "thursday" | "friday" | "saturday" | "sunday"

function isWeekDay(s: string): s is WeekDay {
    return (WeekDays as readonly string[]).includes(s);
}

const cmd = makeCommand("foo", {
    args: {
        a: { parser: Parsers.string.if(s => s.length > 5) },
        b: { parser: Parsers.string.if(isWeekDay) },
    },
});

cmd.executor = async ({ a, b }) => {
    // a : string
    // b : WeekDay
};
```

### Error on condition fail
The `if` method can also accepts a second argument. This argument is a function that take the value that fail the predicate and must return a `ParseError` object. (see [Parse Errors](#))

```ts
import { InvalidStringValueParseError, makeCommand, Parsers } from "discord-bot-cli";

const WeekDays = ["monday", "thuesday", "wednesday", "thursday", "friday", "saturday", "sunday"] as const;
type WeekDay = typeof WeekDays[number]; // "monday" | "thuesday" | "wednesday" | "thursday" | "friday" | "saturday" | "sunday"

function isWeekDay(s: string): s is WeekDay {
    return (WeekDays as readonly string[]).includes(s);
}

const cmd = makeCommand("foo", {
    args: {
        weekDay: { parser: Parsers.string.if(isWeekDay, s => new InvalidStringValueParseError(s, WeekDays)) },
    },
});

cmd.executor = async ({ weekDay }) => {
    // weekDay : WeekDay
};
```



## Transformation

The `map` method can be used to apply a transformation on the parsed value.

```ts
import { makeCommand, Parsers } from "discord-bot-cli";

const choices = ["cat", "dog", "rabbit"] as const;

const cmd = makeCommand("foo", {
    args: {
        choice: { parser: Parsers.integer.if(i => i >= 0 && i < choices.length).map(i => choices[i]) },
    },
});

cmd.executor = async ({ choice }) => {
    // choice : "cat" | "dog" | "rabbit"
};
```
