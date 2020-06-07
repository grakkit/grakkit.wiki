## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Index](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Custom Commands](https://github.com/hb432/grakkit/wiki/Custom-Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | Web Requests | [Async Code](https://github.com/hb432/grakkit/wiki/Async-Code) | [Data Storage](https://github.com/hb432/grakkit/wiki/Persistent-Data-Storage) | [Using Javadocs](https://github.com/hb432/grakkit/wiki/Using-Javadocs) | [Tweaking](https://github.com/hb432/grakkit/wiki/Tweaking)

# Fetch
The `core.fetch` function can be used to make web requests. This function returns a `Promise` object, which you can then listen for to get a response. Web requests are limited to GET as of right now, and in the future, we will be adding support for an `options` object as input to the function.

# Example
This one will log the server's IP address to the console:
```javascript
core.fetch('http://api.ipify.org').then(output => console.log(output.response()));
```

Urban Dictionary command in minecraft? No problem.
```javascript
core.command({
   name: 'urban',
   usage: '/urban <term>',
   execute: (player, term) => {
      if (term) {
         core.fetch(`https://api.urbandictionary.com/v0/define?term=${term}`).then((output) => {
            const response = JSON.parse(output.response());
            const entry = response.list[0];
            if (entry) {
               player.sendMessage(`[Urban] \u00a77${entry.definition.split('\r\n')[0].replace(/[\[\]]/g, '')}`);
            } else {
               player.sendMessage(`[Urban] \u00a7cNo definition available!`);
            }
         }).catch((error) => {
               player.sendMessage(`[Urban] \u00a7cAn error (HTTP ${error}) occurred attempting to fetch the definition for that term.`);
         });
      } else {
         player.sendMessage('[Urban] \u00a7cYou must provide a search term!');
      }
   }
});
```