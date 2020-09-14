## [Home](Home) | [How To](HowTo) | How It Works | [Samples](Samples) | [Readme Dump](ReadmeDump)
Index | [Environment](HowItWorks-Environment) | [TypeScript](HowItWorks-TypeScript)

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