## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Basics](https://github.com/hb432/grakkit/wiki/Grakkit) | Scripts | [Commands](https://github.com/hb432/grakkit/wiki/Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Data](https://github.com/hb432/grakkit/wiki/Data)

# The User Script
When Grakkit first initializes, a user script called `user.js` is created inside `plugins/grakkit`. This file is evaluated synchronously during a start, restart, reload, or refresh, and is generally where you'd want to put custom code.

Anyways, you can use ES import/export syntax to load other files from this user script, or you can just code everything in one file... I mean, it's up to you. To change the location of this script, you can use `/grakkit script <name>` and the script file will be moved. If you delete or rename the script file, it will be re-generated at its original location.

This user script generally contains a TypeScript import at the top for modules which export definitions. This can be deleted without losing any functionality in your code, but some code editors, mainly vscode, use this to provide better IntelliSense completions.