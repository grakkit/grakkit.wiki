## [Home](Home) | [How To](HowTo) | How It Works | [Samples](Samples) | [Readme Dump](ReadmeDump)
[Index](HowItWorks) | Environment | [TypeScript](HowItWorks-TypeScript)

# How Grakkit Does What It Does

## The Minecraft Plugin
As seen in the [Java source](https://github.com/grakkit/grakkit/blob/master/src/main/java/grakkit/main.java), Grakkit starts as just another plugin. This plugin reads the index.js file, initializes a JavaScript interpreter, then loads and executes the script.

A bootstrap process is used here and later, where files that are not available locally are downloaded from the GitHub repo. So the first time the plugin is loaded, index.js is not present, it is downloaded, and then read.

## index.js
As the `main` class in the Java plugin is the place where everything starts, index.js is a single function that initializes the environment. The primary object in this environment is the `core` variable. This object is defined, followed by a single line, `core.init()`.

The `init()` function executes functions defined in core, to build the environment. It then downloads and loads other key files, primarily the TypeScript prototypes that serve the first goal to enhance the development experience.

The `init()` function also loads a user.js file (initializing it if it doesn't exist).

## user.js
This is where all of our JavaScript plugins for Minecraft begin. Grakkit loads itself, then it loads and executes user.js. From there our code can load other scripts and assets to enhance game play.

## Start with the Source of the Datatypes
JavaDocs are scraped from the [Paper repo](https://papermc.io/javadocs/paper/1.16/overview-summary.html) and the text is converted into TypeScript code.

Since the text in those JavaDocs does not include implementation code, the code generated in the .ts files does not describe an implementation. The new TypeScript code only provides prototypes to facilitate development.

The generated code is saved in the ***dicts*** folder, in ***classes.d.ts***, ***types.d.ts***, and ***events.d.ts***. These files are then imported by the ***core*** object.

For more info about TypeScript, check out the [TypeScript](HowItWorks-TypeScript) page.

# Plugin Development Starts With user.js
In user.js we see these lines:

```ts
/** @type {import('./dict/classes').Server} */
const server = global.server;
```

That tells the development environment that the ***server*** variable is structured according to a definition in a file in the **dict** folder. While not explicit/obvious, the filename is **classes.d.ts**. Buried within that file, we find this line:

```ts
export interface Server extends PluginMessageRecipient {
```

***Server*** is not a class, it's an interface, a definition that must be implemented elsewhere. With the ***server*** variable defined as "type Server", we can type "`server.`" in the editor and we will get a dropdown list of all of the features described for the ***Server*** interface.

For example : type `server.` to see the ***addRecipe*** method at the top of the list. Complete `server.addRecipe()` to see that this function accepts a single parameter of type ***Recipe*** and it returns a value of type Boolean.

The ***server*** object that we're operating on came from the ***global*** object. Again:

```ts
const server = global.server;
```

OK, where did ***global*** come from? In ***index.js*** there is a line:

```ts
const global = globalThis;
```

And... ***globalThis*** is ***this***. It's the script itself, described [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis)

To put this all together:
- The file ***index.js*** starts with a function that is loaded and executed by the Grakkit Java plugin.
- ***index.js*** defines objects ***global***, ***server***, and others.
- In index.js, the ***core*** object is defined, and includes an ***init*** function, which reads or creates user.js.
- user.js is then imported (executed).

Because the context of ***index.js*** is available to ***user.js***, JavaScript does not need ***user.js*** to redefine ***core***, ***server*** or anything else. The definitions are in ***user.js*** purely for the development environment (VS Code) for the coding experience. We could use ***core*** in user.js without defining it, and JavaScript will recognize and execute everything properly. But without the explicit cues, the development environment does not know what kind of objects those variables represent, and could not offer type-specific suggestions.