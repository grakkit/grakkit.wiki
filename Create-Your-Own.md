## [Home](https://github.com/hb432/grakkit/wiki) | [Grakkit](https://github.com/hb432/grakkit/wiki/Grakkit) | Modules

[Basics](https://github.com/hb432/grakkit/wiki/Modules) | Create Your Own | [Pro Tips](https://github.com/hb432/grakkit/wiki/Pro-Tips)


# A whole new PACKAGE MANAGER!?
Not quite, but in a way, yes. The `/module` command is technically a system that manages installed modules, but we use a third party to host the code -- GitHub. The site you're likely on right now. Still, it's better than nothing.

Creating your own module is just as simple as using one. You'll need 2 files, a `package.json` and a `main` file. The main file is just a JS file that the `package.json` points to as the module's entry point. If you need an example of this file structure, check out [https://github.com/grakkit/example](https://github.com/grakkit/example) -- we made the repository just for that purpose.

Once you're ready to release your module, well, you'll do just that. Create a release on the GitHub repository you're using to host your module, and it will become addable from within any grakkit-enabled server. If you have incomplete work, but still want to safely release your module for people who know what they're getting into, you can release it as a pre-release. This means only those with the `dev` or `unsafe` release channels will be able to use it.

# What about require? And module exports?
Require? Module exports? Fuck 'em. They can burn in the pits of hell. But to address the question, no, we don't have a `require` function or `module.exports`. Instead, we have the `core.import` and (contextual) `core.export` functions.

You can use `core.import(<repo>)` to "require" a module from anywhere. It works in exactly the same way, with no syntactical difference at all.

As for the `module.exports` alternative, there's `core.export(data)` (as opposed to `module.exports = data`) for use within the `main` file of a module. The interesting thing about `core.export` is that it's only available in-module, when a module is being evaluated by `core.import`.

Now, since we support ES import/export syntax, you might be thinking "why not just use ES?" -- a very good question. However, there's a very good answer. It's much simpler to type `const jx = core.import('grakkit/jx')` than it is to type `import * as jx from './../modules/grakkit/jx/index.js'` -- and that's just from within a top-level script. Imagine how complicated things get when other modules get involved!

When it comes to where ES import/export can be used, well, inter-module imports and exports (for example, a `util.js` type file being imported to the `main` file) are perfect for ES syntax. In fact, the only times you shouldn't use it is first, to export the module itself, where `core.export` is required, and second, to import another module with `core.import`. Apart from that, it's ES syntax all the way.