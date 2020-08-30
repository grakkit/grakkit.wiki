## [Home](https://github.com/grakkit/grakkit/wiki) | [How To](https://github.com/grakkit/grakkit/wiki/HowTo-Basics) | How It Works

Basics | [Events](https://github.com/hb432/grakkit/wiki/HowItWorks-Events)

# What is Grakkit?

Grakkit has at least two primary goals.

It starts as a tool to facilitate JavaScript development for Minecraft. It does this by exporting typed TypeScript definitions which are used by VS Code. This is purely for the convenience of the developer. We do not "need" this functionality, but without it, development is very difficult because we need to manually ensure that we properly reference details in strongly typed Java objects from our un-typed JavaScript code. With this functionality, coding in JavaScript becomes very easy, so that we can spend valuable time building details into Minecraft plugins, rather than wasting time by fumbling with datatype issues.

With the development tool firmly in place, Grakkit then adds a Framework, with components intended to be used in plugins to implement functionality in Minecraft.

# How Does Grakkit Work?

You don't need to understand Grakkit internals to use it. Just install it and start coding your plugins. But understanding how Grakkit works helps to demystify the development experience. This will help you to write better plugins with fewer errors, to debug your code more easily, and of course this leads to contributing the Grakkit project itself.

Let's start here with a high level view of how Grakkit and JavaScript fit with Minecraft.

We'll follow with an explanation of how the code flows on execution. The development environment is actually created on the first in-game load/execution of the Grakkit plugin.

From there we'll have the files in place to explain how Grakkit works with Visual Studio Code to enhance the development experience.

## Executing JavaScript within Java

The ability to execute JavaScript within Java was originally built-in to Java itself, with a component called Rhino, later renamed as Nashorn. Nashorn was eventually deprecated as being too difficult to continue being maintained as a core Java component. Replacement solutions were left to the developer community. The GraalVM project stepped up, allowing JavaScript and other languages to run within the Java Virtual Machine.

Minecraft runs in the JavaVM, and the JavaVM is built-in to GraalVM. Because the JavaVM core is the same runtime environment that we normally use, we can run Minecraft within GraalVM with exactly the same command-line and options used to start Minecraft itself.

When Minecraft starts within GraalVM, it has what it needs to run, <u>plus</u> support for JavaScript and other languages. The Grakkit plugin makes use of this added functionality, loading and executing index.js as described below.

## GraalVM and Visual Studio Code

As noted above, the primary goal of Grakkit is to faciliate development within VS Code. VS Code supports multi-language "polyglot" development through extensions that recognize when one language is being used within another. The [GraalVM Extension for VS Code](https://www.graalvm.org/tools/vscode-extension/) is not required, but can also be used to enhance the experience.

## Grakkit : The Minecraft Plugin

As seen in the [Java source](https://github.com/grakkit/grakkit/blob/master/src/main/java/grakkit/main.java), Grakkit starts as just another plugin. This plugin reads the index.js file, initializes a JavaScript interpreter, then loads and executes the script.

A bootstrap process is used here and later, where files that are not available locally are downloaded from the GitHub repo. So the first time the plugin is loaded, index.js is not present, it is downloaded, and then read.

## index.js

As the `main` class in the Java plugin is the place where everything starts, index.js is a single function that initializes the environment. The primary object in this environment is the `core` variable. This object is defined, followed by a single line, `core.init()`.

The `init()` function executes functions defined in core, to build the environment. It then downloads and loads other key files, primarily the TypeScript prototypes that serve the first goal to enhance the development experience.

The `init()` function also loads a user.js file (initializing it if it doesn't exist).

## user.js

This is where all of our JavaScript plugins for Minecraft begin. Grakkit loads itself, then it loads and executes user.js. From there our code can load other scripts and assets to enhance game play.

# How Grakkit Does What It Does

Let's now look at the details of what Grakkit does in Visual Studio Code to facilitate syntax highlighting and code completion.

## Start with the Source of the Datatypes

JavaDocs are scraped from the [Paper repo](https://papermc.io/javadocs/paper/1.16/overview-summary.html) and the text is converted into TypeScript code.

Since the text in those JavaDocs does not include implementation code, the code generated in the .ts files does not describe an implementation. The new TypeScript code only provides prototypes to facilitate development.

The generated code is saved in the ***dicts*** folder, in ***classes.d.ts***, ***types.d.ts***, and ***events.d.ts***. These files are then imported by the ***core*** object.

## How The TypeScript is Used : Walk-Through Example

Add this event handler to user.js. When any player in the game moves, the log shows a message.

```ts
core.event('org.bukkit.event.player.PlayerMoveEvent', (event) => {
      const player = event.getPlayer();
      console.log(`player moved: ${player.getName()}`);
})
```

Mouseover `(event)` to see `(parameter) event: PlayerMoveEvent`.  
(Don't confuse the `core.event`, `event` property on the `core` object, with the `event` parameter in the function.)  
How does it know the event parameter expected is of type PlayerMoveEvent?

<u>We</u> know the event type will be 'org.bukkit.event.player.PlayerMoveEvent'. That is, for the event 'org.bukkit.event.player.PlayerMoveEvent', the object passed to the event listener/handler is 'org.bukkit.event.player.PlayerMoveEvent'. For us there is always that one-for-one correspondence. But How does VS Code know that? The answer is more complicated.

When the ***core*** object is defined in index.js, it reads and imports the file ***core.d.ts***. As noted above, that file imports types from files ***types.d.ts*** and ***events.d.ts***. The interface for the ***core*** object is also defined. That interface includes a prototype for the ***event*** function:

```ts
event: typeof events.event;
```

Looking at this more closely: `event` is a property of the `core` object. In JavaScript a property can be an object/data or it can be a function. As a property can have a type, so can a function. In Object Oriented Programming (OOP), when a function supports multiple argument types, it's called "overloaded". When we use `core.event()`, there are over 300 types of events that can be handled. Each of these includes a string value as a name, and a 'listener', which is a function that accepts an event parameter.

The line above tells us the event function can be of type ***event***, which is defined in the ***events*** type. In ***events.d.ts*** we see one of these definitions, an "overload" :

```ts
static event (
      name: 'org.bukkit.event.player.PlayerMoveEvent',
      ...listeners: ((event: classes.PlayerMoveEvent) => {})[]
   ): void;
```

That can be translated as : When the ***name*** value for the event function is 'org.bukkit.event.player.PlayerMoveEvent', the value of ***listeners*** will be a function which, when the event occurs, will get an object of type ***classes.PlayerMoveEvent***.

Following that back now to answer to the original question: When `core.event()` has the ***name*** parameter set to 'org.bukkit.event.player.PlayerMoveEvent', that prototype overload says the ***event*** object will be of type PlayerMoveEvent.

Looking back at the event handler, we see `const player = event.getPlayer();`.  
How does it know the event has a getPlayer() method?

Look in ***classes.d.ts*** for the prototype of the PlayerMoveEvent (which is the object type of the ***event*** parameter). It starts with this:

```ts
export class PlayerMoveEvent extends PlayerEvent implements Cancellable
```

That PlayerMoveEvent class does not include a definition for getPlayer(). But the class extends ( = inherits = derives from) PlayerEvent.

```ts
export class PlayerEvent extends Event {
   constructor (who: Player);
   constructor (who: Player, async: boolean);
   getPlayer (): Player;
}
```

So PlayerEvent derives from the Event class. It includes everything defined for a generic Event, <u>and</u> it adds a ***getPlayer()*** function, which returns an object of type Player. Since PlayerMoveEvent derives from PlayerEvent, PlayerEvent has a ***getPlayer()*** function.

The final line of the event handler is:

```ts
console.log(`player moved: ${player.getName()}`);
```

We know the ***player*** variable is of type Player. This is also described in ***classes.p.ts*** as:

```ts
export interface Player extends HumanEntity, Conversable, OfflinePlayer, PluginMessageRecipient, NetworkClient {
```

The ***Player*** interface itself does not include an explicit definition for a getName() function, but once again, Player extends HumanEntity, and <u>that</u> prototype includes a definition for getName().

Remember that all of this is purely for the developer's convenience in the VS Code environment. The actual functionality is defined by the Bukkit API, implemented by Spigot, enahanced by Paper, and executed on the Minecraft core. 

# Plugin Development Starts With user.js

In user.js we see these lines:

```ts
/** @type {import('./dict/classes').Server} */
const server = global.server;
```

That tells the development environment that the ***server*** variable is structured according to a definition in a file in the **dict** folder. While not explicit/obvious, the filename is **classes.d.ts**. In that file (at the bottom) we see this line:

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