## [Home](https://github.com/grakkit/grakkit/wiki) | How To | [How It Works](https://github.com/grakkit/grakkit/wiki/HowItWorks-Basics)

Basics | [Events](https://github.com/hb432/grakkit/wiki/HowTo-Events)

# How To ....

## Preface!

Right now this is a WORK-IN-PROGRESS dumping ground of content that will be moved into other files, documented, etc.

This is not intended for a commit upstream.


## Get a Java Static Class reference

```ts
const FileOutputStream = Java.type('java.io.FileOutputStream');
const URL = Java.type('java.net.URL');
const Bukkit = Java.type('org.bukkit.Bukkit');
```


### Get the Bukkit Server

```ts
const Bukkit = Java.type('org.bukkit.Bukkit');
const server = Bukkit.getServer(); // static method
```

### Get a reference to the current plugin

```ts
const manager = server.getPluginManager();
const plugin = manager.getPlugin('grakkit');
```
or
```ts
const plugin = core.plugin;
```

## With an Event:

```ts
core.event('namespace.EventName', (event) => { ... }
```

### Get Player World

```ts
const player = event.getPlayer(); // type Player
const location = player.getLocation(); // type Location
const world = location.getWorld(); // type World
```

### Get Player Coordinates


```ts
const player = event.getPlayer();
const location = player.getLocation();
const x = location.getX(); // type Number
const y = location.getY();
const z = location.getZ();
```

### Auto-evaluate all scripts in a folder
Put this at the end of user.js

```ts
const walk = (io) => {
   if (io.isDirectory()) {
      [ ...io.listFiles() ].forEach(walk);
   } else {
      const path = io.getPath();
      console.log(`evaluating... ${path}`);
      core.file(path).parse();
   }
};

walk(core.file(core.root, 'scripts').dir());
```




## Class derivation, subclassing, inheritance, etc

There are a million ways to use code, access objects, and invoke methods. I think it's helpful to point out once in a while that we can use the method of an extended type on a derived type. For example, the Witch interface derives from RangedEntity, so we can use witch.setChargingAttack(true). And RangedEntity derives from LivingEntity, so we can use witch.getRemainingAir(). To avoid questions like "I know how to get air for a Witch but how do I get air for a Dolphin?" we should always guide developers toward docs, to see that both Witch and Dolphin are LivingEntity types, and all of these have the same common features.

Example: https://thekinrar.fr/papyrus/apidocs/index.html?org/bukkit/entity/LivingEntity.html
