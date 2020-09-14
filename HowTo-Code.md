## [Home](Home) | How To | [How It Works](HowItWorks)
[Index](HowTo) | [Start The Server](HowTo-Start) | [Events](HowTo-Events) | Write Code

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