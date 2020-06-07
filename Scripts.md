## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Index](https://github.com/hb432/grakkit/wiki/Grakkit) | Scripts | [Custom Commands](https://github.com/hb432/grakkit/wiki/Custom-Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Web Requests](https://github.com/hb432/grakkit/wiki/Web-Requests) | [Async Code](https://github.com/hb432/grakkit/wiki/Async-Code) | [Data Storage](https://github.com/hb432/grakkit/wiki/Data-Storage) | [Using Javadocs](https://github.com/hb432/grakkit/wiki/Using-Javadocs) | [Tweaking](https://github.com/hb432/grakkit/wiki/Tweaking)

### Important!
Single-Line comments in JavaScript do not parse properly in Grakkit. We're looking into this issue and will remove this section once a solution is found.

# The Scripts Folder
When Grakkit first initializes, a scripts folder is created inside `/plugins/grakkit`. Any files in the top level of this folder will be parsed as JavaScript when the plugin loads, in alphabetical order (sorted by file name). Files within folders within the scripts folder can be required from the top level scripts, allowing you to more finely control how your code is executed.

Generally, this is where you'd put your "unique" code -- that is, code that doesn't belong in a module, code that's specific to your server and situation.