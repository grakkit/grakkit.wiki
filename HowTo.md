## [Home](Home) | How To | [How It Works](HowItWorks) | [Samples](Samples) | [Readme Dump](ReadmeDump)
Index | [Start Your Environment](HowTo-Start-Environment) | [Events](HowTo-Events) | [Write Code](HowTo-Code)

**Preface:** This page contains information on how to do specific things within grakkit. **This is a work in progress and will be improved with time.**

# How To...

### ...Import Java classes
```js
const ItemStack = core.type('org.bukkit.inventory.ItemStack');
const WorldCreator = core.type('org.bukkit.WorldCreator');
```

### ...Get a reference to the Bukkit server
```js
// the "server" variable is defined in the global scope
const server = global.server;
```
**or**
```js
const Bukkit = core.type('org.bukkit.Bukkit');
const server = Bukkit.getServer();
```

### ...Get a reference to grakkit's plugin instance
```js
const plugin = core.plugin;
```
**or**
```js
const plugin = core.manager.getPlugin('grakkit');
```
**or**
```js
const manager = server.getPluginManager();
const plugin = manager.getPlugin('grakkit');
```

# With an event listener...
```js
core.event('org.bukkit.player.PlayerJoinEvent', (event) => { ... })
```

### ...Get a player's current world
```js
const player = event.getPlayer(); // type: Player
const location = player.getLocation(); // type: Location
const world = location.getWorld(); // type: World
const name = world.getName(); // type: String
```

### ...Get a player's current coordinates
```js
const player = event.getPlayer();
const location = player.getLocation();
const x = location.getX();
const y = location.getY();
const z = location.getZ();
```

# Useful Scripts To...

### ...Auto-evaluate all scripts in a folder recursively
```js
const folder = core.root.file('/example').dir();
core.chain(folder, (folder, walk) => {
   if (folder.io.isDirectory()) {
      folder.execute();
      folder.children.forEach(walk);
   }
});
```

### ...Extend a Java class and override its methods
```js
const JavaPlugin = core.type('org.bukkit.plugin.java.JavaPlugin');
const CustomPlugin = Java.extend(JavaPlugin, {
   onEnable: () => {
      console.log('Plugin has been loaded!');
   },
   onDisable: () => {
      console.log('Plugin has been un-loaded!');
   }
});
```

### Class derivation, subclassing, inheritance, etc
There are effectively infinite ways to code, access objects, and invoke methods. I think it's helpful to point out that we can use the method of an extended type on a derived type. For example, the Witch interface derives from RangedEntity, so we can use witch.setChargingAttack(true). Since RangedEntity itself derives from LivingEntity, we can also use witch.getRemainingAir(). To avoid questions like "I know how to get air for a Witch but how do I get air for a Dolphin?" we should always guide developers toward documentation, to see that both Witch and Dolphin are LivingEntity types, and all of these have the same common features.

Example: https://papermc.io/javadocs/paper/1.16/org/bukkit/entity/LivingEntity.html
