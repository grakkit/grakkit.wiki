## [Home](Home) | How To | [How It Works](HowItWorks)
[Index](HowTo) | Start The Server | [Events](HowTo-Events) | [Write Code](HowTo-Code)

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
