## [Home](Home) | [How To](HowTo) | [How It Works](HowItWorks) | Samples | [Readme Dump](ReadmeDump)
[Index](Samples) | [Events](Samples-Events) | [Commands](Samples-Commands) | Data

# Code
```javascript
const $ = core.import('@grakkit/jx');

// detect player join
$('*playerJoin').do((event) => {

   // get player data
   const player = $(event.getPlayer());
   const data = core.data(`player/${player.uuid()}/inventory`);

   // load inventory
   data.items && player.inventory($(data.items));
});

// detect player quit
$('*playerQuit').do((event) => {

   // get player data
   const player = $(event.getPlayer());
   const data = core.data(`player/${player.uuid()}/inventory`);

   // save inventory
   data.items = player.inventory().serialize();
});
```