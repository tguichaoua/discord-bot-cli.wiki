# Installation
From your node project, run the following command to install the module : `npm i discord-bot-cli`  
You must have also have <a href="https://www.npmjs.com/package/discord.js">`discord.js`</a> installed.

# Setup
If you use typescript, you must enable the `strict` flag to resolve properly types.
### tsconfig.json
```json
{
    "compilerOptions": {
        "strict": true
    }
}
```


To be able to create template file for command or localization, you need to add some script to `package.json`
### package.json
```jsonc
{
    // ...
    "scripts": {
        "cmd": "dbc cmd -l ts", // add this script if you use typescript
        "cmd": "dbc cmd -l js", // use this one if you use javascript
        "loc": "dbc loc"
    }
    // ...
}
```
Scripts' name are up to you.  
If you want to create a command file run `npm run cmd -- path/to/folder/commandName`.  
To create a localization file run `npm run loc -- path/to/folder/filenameWithoutExtension`.

If folders not exist, they are created.

### Examples
`npm run cmd -- src/commands/ping` : create a file named `ping.cmd.ts` located in `/src/commands/` containing template for command.  
`npm run loc -- src/localization/french` : create a file named `french.json` located in `/src/localization/` containing template for localization.