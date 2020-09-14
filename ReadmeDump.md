## [Home](Home) | [How To](HowTo) | [How It Works](HowItWorks) | [Samples](Samples) | Readme Dump

# Basics

## The User Script
Once you've installed the plugin, a `user.js` file will be created within `plugins/grakkit`. This file is your entry point to the world of JavaScript in Minecraft. You can use ES import/export syntax to bring other files into the mix. This file is executed during a refresh, reload, or restart.

## IntelliSense Support
The first time you boot up the server, typescript definition files will be downloaded. These files are used to bring full IntelliSense support, tested with VS code. Using `server`, `core.event`, and `core.type` as your entry points, your code will tab-complete valid methods for bukkit, spigot, and paper classes.

If you're unfamiliar with the server API, experiment around with whatever you can find here, see what does what. A few great places to start are `server.getOnlinePlayers()`, `server.getWorld('world')`, and `server.selectEntities(server.getConsoleSender(), '@e')`.

## The Scripts Folder
Any files in the top level of this folder will be executed directly after the user script. This makes it easy to import files from elsewhere by just dropping them in this folder.

## Custom Commands
Commands are created and registered with the `core.command` function. Feel free to use the examples below to get started with your own commands.

*Note: Commands will only show tab-completions if they are registered synchronously when the plugin loads.*
```
examples moved to samples/commands
```

## Event Listeners
Event listeners are just that -- they listen for in-game events, like player deaths, entity spawns, etc. -- and execute code if and when those events take place.

For example, you could log useful information about a player to the console when they connect to the server:
```
examples moved to samples/events
```

## Persistent Data Storage
Let's say you want to store some data, and be able to access that data across a refresh, reload, or restart. The data function accepts a path-like string, such as the following:
```javascript
const data = core.data('example/data/path');
```
That `data` object is now linked to that path. When you refresh, reload, or restart the server, any data assigned to the object will be saved to a JSON file. If the data includes any circular references, they will be parsed out. If your data contains any value that is not an array, object, string, number, boolean, null, or undefined, it will also be parsed out.

In the following example, **the `grakkit/jx` module is used** to store a player's inventory with JSON while they're offline. When they log in, the stored data is parsed back into their inventory.

```
examples moved to samples/data
```

# Modules

## Using Modules
Modules are the secret sauce of Grakkit. To add a module, use `/module add <repo>`. If needs be, you can update a module to the latest version with `/module update <repo>` or update all installed modules with `/module update *`. To remove a module, use `/module remove <repo>`.

Once you've added a module, you can use `core.import('@<repo>')` to import it.

## Create Your Own
Modules are hosted on GitHub. You can fork [this repository](https://github.com/grakkit/example) to get a head start, or follow the example below.

In your `index.js` file, use the `core.export` function to export your module, like so:
```javascript
core.export('hello world');
```
Given the above code is hosted at the `grakkit/test` repository, the following will be true:
```javascript
core.import('@grakkit/test') === 'hello world';
```

Now, the `core.export` function is ONLY used to export your module. In-module file loading is done with ES module syntax. Let's say you have another file in the same folder as `index.js`, for example, `crypto.js`:
```javascript
const SecureRandom = Java.type('java.security.SecureRandom');
const crypto = new SecureRandom();

export const random = () => {
   return (crypto.nextInt() + 2147483648) / 4294967296;
}
```
Given the above, you can use the following to import and call the `random` function from within the `index.js` file:
```javascript
import { random } from './crypto.js';

console.log(`A cryptographically-secure random number: ${random()}`);
```

JSON can also be imported this way. Just format your JSON file like this:
```json
export default {
   "a": "x",
   "b": [
      "y"
   ],
   "c": {
      "z": "?"
   }
}
```

And import like so:
```javascript
import test from './example.json';

console.log(`Imported JSON: ${test}`);
```