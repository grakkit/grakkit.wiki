## [Home](Home) | How To | [How It Works](HowItWorks) | [Samples](Samples) | [Readme Dump](ReadmeDump)
[Index](HowTo) | [Start Your Environment](HowTo-Start-Environment) | Events | [Write Code](HowTo-Code)

# Intro
A game event is handled by an event listener. Event listeners are just that -- they listen for in-game events, like player deaths, entity spawns, etc. -- and execute code if and when those events take place. In Grakkit, we create an event handler simply by calling a function that includes the name of the event to be handled, and a function with the code to be executed when the event occurs.

# Example 1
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

# Insight
The important detail to know here is that your code starts by calling the `event` method on the Grakkit `core` object.
- For the first parameter, pass in a string that is the "fully-qualified" class name for the desired event. (Fully-qualified includes the namespace. See the examples.) All supported events are found in the TypeScript file : `dict\events.d.ts`.
- The second parameter is a function which is to be executed when the event fires (occurs). All events are passed an event object that corresponds to the class name. In the above example, the 'org.bukkit.event.player.PlayerJoinEvent' is being handled, and the `event` object will be an instance of 'org.bukkit.event.player.**PlayerJoinEvent**'.
- To know what you can do with an object of type PlayerJoinEvent, see the Bukkit documentation (similar for Spigot and Paper. For example:  
https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerJoinEvent.html  
The PlayerJoinEvent class extends PlayerEvent, which has a getPlayer() method. This is how we know we can use event.getPlayer() in the example above. From the documentation we see the PlayerJoinEvent also includes a method specific to that class, setJoinMessage(String joinMessage). Use any method defined by the specific event, or by classes that are extended by the current event subclass.
- In summary, to handle an event, specify the event name using the namespace.class path, and check the docs to see the members of the event object that you will receive in your handler.

# Example 2
As another example, the following event listener will allow players "retain" a certain percentage of their items upon death, with items to drop being chosen at random. `/gamerule keepInventory` must be enabled for this to work properly. 
```js
const percentage = 30;
core.event('org.bukkit.event.player.PlayerRespawnEvent', (event) => {
   const player = event.getPlayer();
   const inventory = player.getInventory();
   inventory.setContents(
      [ ...inventory.getContents() ].map((item) => {
         if (percentage / 100 > Math.random()) {
            return item;
         } else {
            item && player.getWorld().dropItemNaturally(player.getLocation(), item);
            return null;
         }
      })
   );
});
```

# Extra Info
At this time, Grakkit does not allow creation of new events, and all events are handled at HIGH priority.

<!--
# Intro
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
const percentage = 30;
core.event('org.bukkit.event.player.PlayerRespawnEvent', (event) => {
   const player = event.getPlayer();
   const inventory = player.getInventory();
   inventory.setContents(
      [ ...inventory.getContents() ].map((item) => {
         if (percentage / 100 > Math.random()) {
            return item;
         } else {
            item && player.getWorld().dropItemNaturally(player.getLocation(), item);
            return null;
         }
      })
   );
});
```
-->