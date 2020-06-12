## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Basics](https://github.com/hb432/grakkit/wiki/Grakkit) | Scripts | [Commands](https://github.com/hb432/grakkit/wiki/Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Data](https://github.com/hb432/grakkit/wiki/Data)

# The Scripts Folder
When Grakkit first initializes, a `scripts` folder is created inside `plugins/grakkit`. Any files in the top level of this folder will be parsed as JavaScript when the plugin loads, in alphabetical order. (sorted by file name)

Since only the top-level scripts are evaluated, importing scripts from subfolders can be a great way to control when certain code is executed. And no, that wasn't a jab at ScriptCraft's plugins folder.