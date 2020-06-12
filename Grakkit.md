## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

Basics | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Commands](https://github.com/hb432/grakkit/wiki/Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Data](https://github.com/hb432/grakkit/wiki/Data)

# Live Scripting In Minecraft (with `/js`)
Anyone who's spent at least 5 minutes working with JavaScript knows how much easier things become when you don't have to fully rely on the documentation -- and considering that the "documentation" we're working with here was meant for Java development, that fact rings especially true.

By typing `/js ` (note the space) the game will tab-complete available properties in the global context. You can then type these properties, add a `.` character, and see all of that object's sub-properties appear. The best part? You can then press enter to execute that code in real-time. No refresh of the script, no reload of the server, none of that. Just tab-complete, execute, and voila.

When using the `js` command, you have access to a special `self` variable which refers to the player running the command (aka you). This variable should not be used outside of the `js` command, as it only exists in that context, however it can be a great tool for testing out player-related code.

In summary, if you've ever used browser DevTools before, it's basically just that, but for Minecraft. And `self` is sorta like `$0` but not really.