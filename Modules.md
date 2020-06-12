## [Home](https://github.com/hb432/grakkit/wiki) | [Grakkit](https://github.com/hb432/grakkit/wiki/Grakkit) | Modules

Basics | [Create Your Own](https://github.com/hb432/grakkit/wiki/Create-Your-Own) | [Pro Tips](https://github.com/hb432/grakkit/wiki/Pro-Tips)

# Say Hello To Modules

The module system is what sets Grakkit apart. Modules can be installed and updated from GitHub, and can be uploaded and downloaded by anybody. To install a module to your server, simply use `/grakkit add <repo>`. If you wanted to download the module hosted at [https://github.com/grakkit/example](https://github.com/grakkit/example) for example, you'd use `/grakkit add grakkit/example` to download it to the server.

Once you've downloaded a module, you can import it with `core.import(<repo>)`. Following up the example above, you'd use `core.import('grakkit/example')` to import that module. The `core.import` method is functionally the same as `require` -- it returns the "exports" of the imported file. The export method however is completely different than CommonJS, but we'll get into that in the "Create Your Own" page.

While modules do not automatically update to their latest release, you can manually update a module with `/module update <repo>`. Again, following the example, you'd use `/module update grakkit/example` to update that module. There's also an option to update all installed modules, with `/module update *`.

In any case, if the repository you're adding or updating a module from doesn't have any releases in your current channel, it will display an error telling you as such. Speaking of channels...

First, there's the default channel -- main. The `main` channel will only allow the download of full, standard releases. Then there's the `dev` channel, which opens up support to pre-releases, and finally, the `unsafe` channel, which let `drafts` into the picture as well. To set your release channel, use `/module channel <name>` -- with `<name>` being one of `main`, `dev`, or `unsafe`.

If you've had enough of a module or no longer find it useful, then use `/module remove <repo>` to delete it. One last time -- in this example, you'd use `/module remove grakkit/example`. You get the point by now. Also, `/module remove *` is a thing.

Oh, and to see a list of all installed modules, use `/module list`.