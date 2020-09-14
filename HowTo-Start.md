## [Home](Home) | How To | [How It Works](HowItWorks) | [Samples](Samples) | [Readme Dump](ReadmeDump)
[Index](HowTo) | Start The Server | [Events](HowTo-Events) | [Write Code](HowTo-Code)

## Intro
Starting the Minecraft server is no different with Grakkit and GraalVM than it is for any other Java application. However we hope the detail here clarifies exactly how this works for those who are getting started.

## Components
The components involved in starting your Minecraft server to use Grakkit are as follows:
- Java Virtual Machine
- Minecraft Server Executable
- Grakkit Plugin
- Grakkit Scripts

## Java Virtual Machine
All Java programs run within a container called the Java Virtual Machine. This JVM is started by executing the 'java' program. That program usually comes from from Oracle, but as noted in [HowItWorks](HowItWorks), the Java/JavaScript integration used in Grakkit comes from the JVM provideed in GraalVM. The GraalVM package includes the 'java' program that we need.

When you unzip GraalVM into your system, note the folder that contains it. For this example, let's call this C:\programs\GraalVM. In that folder is another folder, \bin. And java.exe is in bin.

So (don't type this yet, we're just getting started) to execute the GraalVM JVM at the Windows command-line, start with this command:

```
C:\programs\GraalVM\bin\java
```

There is no need to add .exe, that is assumed.  
For those who are aware of environment variables like JAVA_HOME and JAVA_PATH, there is no need to set anything.  
There is no conflict with your default Java installation, no cross-execution, no interruption of your other programs. This is completely isolated.

## Minecraft Server Executable
When we first create a server we must position to the folder that contains our Minecraft server software. So as an example, if the Minecraft server executable is in D:\games\minecraft, to start the server we need something like the following:

```
D:
cd \games\minecraft
C:\programs\GraalVM\bin\java -jar servername.jar --java_options....
```

## Grakkit Plugin
Like all other plugins, Grakkit starts with a .jar file under the Minecraft \plugins folder. In the current example that would be:  
D:\games\minecraft\plugins\grakkit.jar

When the server is started and the grakkit.jar is executed, a folder called 'grakkit' is created under plugins, and a 'scripts' folder is created for your custom JavaScript.

## Grakkit Scripts
Grakkit creates a default script, ***user.js***. This is your script that is always executed:
D:\games\minecraft\plugins\grakkit\user.js

After loading ***user.js***, other scripts that you create and get from others are loaded from the scripts folder:  
D:\games\minecraft\plugins\grakkit\scripts

<!--
## Intro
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
-->