> Since 7.0.0

## Log Level
There are 4 levels or log:

- `DEBUG` : used to debug the module.
- `INFO` : non important informations.
- `WARN` : informations that required attention.
- `ERROR` : an error happend.

## Filter logs
You can set the minimal log level to disable log with a lower level of importance.

```ts
import { Logs, LogLevel } from 'discord-bot-cli';

Logs.minLevel(LogLevel.DEBUG); // allow all logs
Logs.minLevel(LogLevel.INFO); // allow info, warn and error logs
Logs.minLevel(LogLevel.WARN); // allow warn and error logs
Logs.minLevel(LogLevel.ERROR); // allow only error logs
Logs.minLevel(LogLevel.OFF); // disable all logs
```

## Automatic / Manual Log

By default logs are not print in the console. You can either do it yourself : 
```ts
import { Logs } from 'discord-bot-cli';

Logs
    .on('error', s => console.error('Error : ', s))
    .on('warn', s => console.warn('Warning : ', s))
    .on('info', s => console.log('Info : ', s))
    .on('debug', s => console.log('Debug : ', s));

```
Or either let the module do it itself : 

```ts
import { Logs, LogLevel } from 'discord-bot-cli';

Logs.auto(true).minLevel(LogLevel.WARN); // the default min level is INFO

```