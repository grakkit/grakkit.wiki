## [Home](Home) | How To | [How It Works](HowItWorks)
[Index](HowTo) | [Start The Server](HowTo-Start) | Events | [Write Code](HowTo-Code)

A game event is handled by an event listener. Event listeners are just that -- they listen for in-game events, like player deaths, entity spawns, etc. -- and execute code if and when those events take place. In Grakkit, we create an event handler simply by calling a function that includes the name of the event to be handled, and a function with the code to be executed when the event occurs.

For example, you could log useful information about a player to the console when they connect to the server:
```js
core.event('org.bukkit.event.player.PlayerJoinEvent', (event) => {
   const player = event.getPlayer();
   const location = player.getLocation();
   const world = location.getWorld().getName();
   const lines = [
      '-----------------------------------',
      `Name: ${player.getName()}`,
      `IP Address: ${player.getAddress().getHostName()}`,
      `Game Mode: ${player.getGameMode().toString()}`,
      `Location: { x: ${location.getX()}, y: ${location.getY()}, z: ${location.getZ()}, world: ${world} }`,
      `Health: ${player.getHealth()}/${player.getMaxHealth()}`,
      `Is Flying: ${player.isFlying() ? 'Yes' : 'No'}`,
      '-----------------------------------'
   ];
   lines.forEach((line) => console.log(line));
});
```

The important detail to know here is that your code starts by calling the `event` method on the Grakkit `core` object.
- For the first parameter, pass in a string that is the fully qualified class name for the desired event. All supported events are found in `dict\events.d.ts`.
- The second parameter is a function which is to be executed when the event fires (occurs). All events are passed an event object that corresponds to the class name. In the above example, the 'org.bukkit.event.player.PlayerJoinEvent' is being handled, and the `event` object will be an instance of `org.bukkit.event.player.PlayerJoinEvent`.
- To know what you can do with the **PlayerJoinEvent**, see the [Javadoc](https://papermc.io/javadocs/paper/1.16/org/bukkit/event/player/PlayerJoinEvent.html).

Reading Javadocs is a whole world of its own, but suffice it to say, `PlayerJoinEvent` extends `PlayerEvent`, which itself has the `.getPlayer()` method. By extension, you might say, the `PlayerJoinEvent` will also have this method, in addition to any method specifically defined on that class, like `.setJoinMessage()` for example.

The following event listener (with `/gamerule keepInventory true`) will allow players retain a certain percentage of their items upon death, with items to drop being chosen at random.
```js
// percentage of items to retain
const percentage = 30;

// detect player respawn
core.event('org.bukkit.event.player.PlayerRespawnEvent', (event) => {

   // get player & their inventory
   const player = event.getPlayer();
   const inventory = player.getInventory();

   // set contents
   inventory.setContents(

      // get contents, randomly drop items,
      // and replace dropped items with null to avoid duping
      [ ...inventory.getContents() ].map((item) => {

         // calculate chance
         if (percentage / 100 > Math.random()) {
            return item;
         } else {

            // drop item
            item && player.getWorld().dropItemNaturally(player.getLocation(), item);
            return null;
         }
      })
   );
});
```