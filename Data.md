## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Basics](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Commands](https://github.com/hb432/grakkit/wiki/Commands) | [Events](https://github.com/hb432/grakkit/wiki/Events) | Data

For the sake of convinence, let's refer to refreshes, reloads, and restarts as "re-anythings."

Let's say you want to store some data, and be able to access that data across a re-anything. The data function accepts a path-like string, such as the following:
```javascript
const data = core.data('example/data/path');
```
This new `data` object will now persist beyond re-anythings. There is a limit to what data can actually be saved this way. For example, a function will not save properly, and nor will any java-related objects, like `self` or `server`.

What you can store with it is JS objects, arrays, strings, numbers, booleans, null, and undefined. These values are pretty garunteed to survive a re-anything. If you create a circular reference, like `data.data = data`, the script will automatically convert these references into a null value. Even something like `data.data = { data: [ { x: [ data, { y: data } ] } ] }` will not trick the script into parsing these circular values.

In the following example, persistent data is used to keep track of how many times the server re-anythings. When the value updates, it is logged to the console.
```javascript
// get and update data
const data = core.data('example/re-anythings');
data.count = (data.count || 0) + 1;

// show message
console.log(`The server has reloaded ${data.count} time${data.count === 1 ? '' : 's'}!`);
```

Another example. In this one, we use the `grakkit/jx` library to parse and serialize inventories. When a player logs out, their inventory is saved to a JSON file. If you refresh the server, then edit the content of this file, you can effectively edit their inventory. When they log in, the data is loaded back into their inventory.
```javascript
// detect player join
const $ = core.import('grakkit/jx');

// detect player join
$('*playerJoin').do((event) => {

   // get player
   const player = $(event.getPlayer());

   // get data by their UUID
   const data = core.data(`player/${player.uuid()}/inventory`);

   // load inventory from data
   player.inventory($(data.items) || []);
});

// detect player quit
$('*playerQuit').do((event) => {

   // get player
   const player = $(event.getPlayer());

   // get data by their UUID
   const data = core.data(`player/${player.uuid()}/inventory`);

   // save inventory to data
   data.items = player.inventory().serialize();
});
```