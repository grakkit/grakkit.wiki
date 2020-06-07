## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Index](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | [Custom Commands](https://github.com/hb432/grakkit/wiki/Custom-Commands) | Events | [Web Requests](https://github.com/hb432/grakkit/wiki/Web-Requests) | [Async Code](https://github.com/hb432/grakkit/wiki/Async-Code) | [Data Storage](https://github.com/hb432/grakkit/wiki/Data-Storage) | [Using Javadocs](https://github.com/hb432/grakkit/wiki/Using-Javadocs) | [Tweaking](https://github.com/hb432/grakkit/wiki/Tweaking)

### Important!
Single-Line comments in JavaScript do not parse properly in Grakkit. We're looking into this issue and will remove this section once a solution is found.

# Event Listeners
Event listeners are just that -- they listen for in-game events, like player deaths, entity spawns, etc. -- and execute code if and when those events take place. Event listeners are at the very heart of almost all custom server features.

# Examples
This one will log useful information about a player when they connect to the server.
```javascript
core.event('org.bukkit.event.player.PlayerJoinEvent', (event) => {
   const player = event.player;
   const location = player.location;
   const lines = [
      '-----------------------------------',
      `Name: ${player.name}`,
      `IP Address: ${player.address.hostName}`,
      `Game Mode: ${player.gameMode.toString().toLowerCase()}`,
      `Location: { x: ${location.x}, y: ${location.y}, z: ${location.z}, world: ${location.world.name} }`,
      `Health: ${player.health}/${player.maxHealth}`,
      '-----------------------------------'
   ];
   lines.forEach((line) => console.log(line));
});
```

This one will make it so that when you open a chest while sneaking, it opens your ender chest instead.
```javascript
core.event('org.bukkit.event.inventory.InventoryOpenEvent', (event) => {
   const player = event.player;
   const holder = event.inventory.holder;
   if (player.sneaking && holder && holder.type.toString() === 'CHEST') {
      event.cancelled = true;
      player.openInventory(player.enderChest);
   }
});
```