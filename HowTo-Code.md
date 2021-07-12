## [Home](Home) | How To | [How It Works](HowItWorks) | [Samples](Samples) | [Readme Dump](ReadmeDump)
[Index](HowTo) | [Start Your Environment](HowTo-Start-Environment) | [Events](HowTo-Events) | Write Code

# Intro
There is a simple answer to the question of "How do I write code and use it with Grakkit in Minecraft?" While there are nine detail items here, the process is simple - this information is only numbered for reference.

# Make Sure To...
1) See [Start Your Environment](HowTo-Start-Environment) to ensure everything installed correctly.
1) Start Minecraft using the same options as you would for any other Vanilla/Spigot/Paper server. We don't want to recommend Java options here. You can find examples elsewhere.
1) The Minecraft Console will show lines like this:  
      [09:59:47] [Server thread/INFO]: [grakkit] Enabling grakkit v1.1.2  
      [09:59:49] [Server thread/INFO]: Downloading official module list...  
      [09:59:49] [Server thread/INFO]: Evaluating... plugins/grakkit/user.js  
      Since user.js is new with no customizations, only the default Grakkit functionality is available.  
1) Launch the game, connect to this server, and create a new world of any type. An Easy/Creative world is recommended to avoid having to fight for your life while you are experimenting with code.

# Main Steps
1) Like any other command, start typing "/grakkit". The first and second entries are the same, "grakkit" and "grakkit:grakkit". Ignore grakkit:js and grakkit:module.  
Tab over this to see a tab list, currently "refresh" and "update". The Refresh option causes a reload of all Grakkit scripts. Use this after making a code change.
1) The other command options are those which have been added by scripts using:  
      ```ts
      core.command({
        name: 'foo',
        execute: ...
      ```
      In this example, when starting to type "/gra", you would see "grakkit:foo" as one of the available commands.  
1) Edit the user.js file and add your own code. Yes, that's a big deal. For now, just copy/paste an example, like the "urban" command that gets a definition from the Urban Dictionary.
1) Use the /grakkit refresh command to reload all scripts, starting with user.js. You should see the new command in the /grakkit list.
1) You are now executing custom code in your Grakkit development environment. Your code should always start in user.js. Because of a technical detail, only files in the primary grakkit plugin folder use all of the Visual Studio Code features that help with this kind of development. After you get code working in user.js, move (not copy) it out to the /scripts folder. Any file name is fine. Files are dynamically loaded. For the "urban" command, you might create ".\scripts\urban.js". Use "/grakkit refresh", and you should still see the command or other functionality working.

# Conclusion
That's it! Your pattern is to code and test in user.js, use "refresh" to get the game to refresh your modified scripts, and move final code out to the scripts folder. To edit, move the code back into user.js, change, then move it out again.

<!--
When it comes to writing code with Grakkit, the answer is really as simple as "open `user.js` and start writing." However, this doesn't explain all the pre-requisites, best practices, useful tips, etc.

Before you jump straight in, make sure the you've followed the following instructions.
1) See [Start The Server](HowTo-Start) to ensure everything has been installed correctly.
1) Once you're on the server, you will need to be opped to access grakkit's commands.
1) Open the chat prompt, and start typing `/grakkit`. The first and second tab-completions will be `/grakkit` and `/grakkit:grakkit` -- These two commands are the same. Ignore `/grakkit:js` and `/grakkit:module` for now.
1) Press the spacebar, and you will see three options: `refresh`, `toggle`, and `update`. The `refresh` option reloads the grakkit environment, and can be used to update your scripts after having edited them.
1) With `/grakkit refresh` in mind, begin editing the `user.js` file, located within `plugins/grakkit` from your server's root directory, and begin adding your own code. If you're not sure what to do, try copying an example from the [Commands](Samples-Commands) sample page. In this case, we recommend the `/urban` command.
1) Once your editing is complete, use `/grakkit refresh` as mentioned previously to reload your script. Given you followed the above example, you should see `/urban` as a new command on the server. If it's not working, you may have to use `/reload` to register your new command.

Whatever the case may be... that's it! Your pattern will be to write and test code in `user.js`, and use `/grakkit refresh` to get the game to refresh your modified scripts. Continue reading for some extra tips and tricks.

When it comes to tips, the most important one is that you are not limited to just one file. Using `user.js` works just fine, but don't hesitate to add code to the `scripts` folder. Any `.js` files in that folder will be executed after `user.js`. This does not include subfolders.

In editing, you may find yourself getting lost with the vast amount of API's, objects, etc. Well, with [VSCode](https://code.visualstudio.com/), that problem becomes a thing of the past. In the `user.js` file are two lines which come by default. These two lines tell VSCode everything it needs to know about Grakkit, and you will have IntelliSense tab completions for just about everything in the game.
-->