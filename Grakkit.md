## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

Basics | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Commands](https://github.com/hb432/grakkit/wiki/Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Data](https://github.com/hb432/grakkit/wiki/Data)

# Live Scripting In Minecraft (with `/js`)
Anyone who's spent at least 5 minutes working with JavaScript knows how much easier things become when you don't have to fully rely on the documentation -- and considering that the "documentation" we're working with here was meant for Java development, that fact rings especially true.

By typing `/js ` (note the space) the game will tab-complete available properties in the global context. You can then type these properties, add a `.` character, and see all of that object's sub-properties appear. The best part? You can then press enter to execute that code in real-time. No refresh of the script, no reload of the server, none of that. Just tab-complete, execute, and voila.

When using the `js` command, you have access to a special `self` variable which refers to the player running the command (aka you). This variable should not be used outside of the `js` command, as it only exists in that context, however it can be a great tool for testing out player-related code.

In summary, if you've ever used browser DevTools before, it's basically just that, but for Minecraft. And `self` is sorta like `$0` but not really.

# A whole new PACKAGE MANAGER!?
Not quite, but in a way, yes. The `/module` command is technically a system that manages installed modules, but we use a third party to host the code -- GitHub. The site you're likely on right now. Still, it's better than nothing.

The basics of `/module` are pretty simple. There's `/module add <repo>` for installing new modules, `/module update <repo>` for updating existing modules, and `/module remove <repo>` for removing modules. When a module is installed or updated, its code is downloaded to the `plugins/grakkit/modules` directory.

If the repository you're downloading doesn't have any releases in your current channel, it will display an error telling you as such. Speaking of channels, let's talk about them.

First, there's the default channel -- main. The `main` channel will only allow the download of "full releases" -- aka, releases that are not marked as `draft` or `pre-release`. Then there's the `dev` channel, which opens up support to pre-releases, and finally, the `unsafe` channel, which allows the download of all releases, including drafts. The `/module channel <name>` command allows you to switch between these three channels.

To see a list of all currently installed modules, use `/module list`.

# What about require? And module exports?
Require? Module exports? Fuck 'em. They can burn in the pits of hell. But to address the question, no, we don't have a `require` function or `module.exports`. Instead, we have the `core.import` and (contextual) `core.export` functions.

You can use `core.import(<repo>)` to "require" a module from anywhere. It works in exactly the same way, with no syntactical difference at all.

As for the `module.exports` alternative, there's `core.export(data)` (as opposed to `module.exports = data`) for use within the `main` file of a module. The interesting thing about `core.export` is that it's only available in-module, when a module is being evaluated by `core.import`.

Now, since we support ES syntax, you might be thinking "why not just use ES?" -- a very good question. However, there's a very good answer. It's much simpler to type `const jx = core.import('grakkit/jx')` than it is to type `import * as jx from './../modules/grakkit/jx/index.js'` -- and the code is even more convoluted when in another module.