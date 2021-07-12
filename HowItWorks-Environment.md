## [Home](Home) | [How To](HowTo) | How It Works | [Samples](Samples) | [Readme Dump](ReadmeDump)
[Index](HowItWorks) | Environment | [TypeScript](HowItWorks-TypeScript)

# How Grakkit Does What It Does

## The Minecraft Plugin
As seen in the [Java source](https://github.com/grakkit/grakkit/blob/master/src/main/java/grakkit/main.java), Grakkit starts as just another plugin. This plugin reads the index.js file, initializes a JavaScript interpreter, then loads and executes the script.

## index.js
index.js is like the Javascript version of a Java plugin's main class. It's where all development begins.
This is the first file executed when Grakkit enables or re-evaluates scripts using `/js core.reload()`.

## How we get Bukkit/Spigot/Paper's APIs tab-completable
JavaDocs are scraped from the [Paper repo](https://papermc.io/javadocs/paper/1.16/overview-summary.html) and the text is converted into TypeScript code, interpretable by [Visual Studio IntelliCode](https://visualstudio.microsoft.com/services/intellicode/).

Since the text in those JavaDocs does not include implementation code, the code generated in the .ts files does not describe an implementation. The new TypeScript code only provides prototypes to facilitate development.

Basically, while plugin development in JS still possible without tab-completable types, they make it a whole lot easier.

*For more info about TypeScript, check out the [TypeScript](HowItWorks-TypeScript) page.*