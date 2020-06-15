
### Step 1: Initiate NPM project

- Create a folder for your project.
- Open a Command-line interpreter inside the folder.
- Type `npm init -y` to create the `package.json` file and fill it up.
- Install `discord.js` and `discord-bot-cli`: `npm i discord.js discord-bot-cli`.
- If you use typescript install dev dependencies: `npm i typescript @types/nodes @types/ws -D`
- Setup npm scripts in `package.json`: 
```json
"scripts": {
    "cmd": "dbc cmd -l ts",
    "loc": "dbc loc",
    "tsc": "tsc",
    "build": "tsc",
    "prestart": "npm run build",
    "start": "node dist/index.js"
}
```
- Create the `tsconfig.json` file: `npm run tsc -- --init` and fill it up.  
Set at least the following settings: 
```jsonc
{
    "compilerOptions": {
        // ...
        "outDir": "./dist",
        "rootDir": "./src",
        // ...
    },
    "exclude": [
        "node_modules",
        "dist"
    ]
}
```

> **Note**: In the next of this tutorial I'll use typescript.

### Step 2: folder hierarchy

