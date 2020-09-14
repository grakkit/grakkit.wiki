## [Home](Home) | How To | [How It Works](HowItWorks)
[Index](HowTo) | Start The Server | [Events](HowTo-Events) | [Write Code](HowTo-Code)

Starting a Minecraft server with GraalVM is no different than with Java. However, we hope the detail here clarifies exactly how this works for those who are getting started.

## Components
The components involved in starting your Minecraft server with Grakkit are as follows:

- GraalVM
- Minecraft Server JAR
- Grakkit Plugin
- Entry Points

## GraalVM
At first, GraalVM may seem like completely unique software. The truth is, GraalVM is just another implementation of the JVM, and comes with the same `java` executable you (likely) know and love.

After you run the installation script from the README, GraalVM will be installed. The key here is that your server start script will be using this new installation, instead of the standard Java installation.

## Minecraft Server JAR
You can find server builds for Paper (recommended) at [Paper Downloads](https://papermc.io/downloads), and builds for bukkit/spigot at [GetBukkit](https://getbukkit.org/).

When first creating a server, it's important to ensure your server build and start script are in the same folder. This folder can be anywhere, hell, it could even be `System32` (don't try this at home kids) but whatever the case may be, the README instructions will provide you with a good installation and start script that works from anywhere.

Please, for the love of (insert name here), don't actually install your server at System32 or any other system directory. It's best to put it in a subfolder, either on your Desktop or in your `Documents` folder.

## Grakkit Plugin
Like all other plugins, Grakkit works as a `.jar` file in your server's `plugins` folder. Given the `System32` example, this plugin would be located at `C:\Windows\System32\plugins\grakkit.jar`.

As the server starts, `grakkit.jar` is executed, and a folder called `grakkit` is created within the `plugins` folder, along with a ton of other files which make up what's known as the [Grakkit Environment](HowItWorks-Environment).

## Entry Points
Generally, the term "Entry Point" refers to a file with access to the environment, and it's no different with Grakkit. Your two main entry points will be `user.js`, a file within `plugins/grakkit`, and `scripts`, a folder within, well, `plugins/grakkit`. Again, following the `System32` example, this file and folder would be located within `C:\Windows\System32\plugins\grakkit`.

When the server starts, `user.js` is executed first, followed immediately by and `.js` files within the `scripts` folder. Those `.js` files do not include anything in a sub-directory of `scripts`.