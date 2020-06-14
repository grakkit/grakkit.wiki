## Home | [Grakkit](https://github.com/hb432/grakkit/wiki/Grakkit) | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Getting Started](https://github.com/hb432/grakkit/wiki) | [ScriptCraft](https://github.com/hb432/grakkit/wiki/ScriptCraft) | Javadocs

# What Are Javadocs?
Depending on your server, you may have Paper, Spigot, or Bukkit, each of which have their own API. Javadocs serve as a guide to this API.

While reading the docs is not for everyone, learning how to do so opens you up to a whole new level of control over your server. This page will attempt to teach you the basics.

Javadocs Links: [Paper](https://papermc.io/javadocs/paper/1.15/overview-summary.html) | [Spigot](https://hub.spigotmc.org/javadocs/spigot/overview-summary.html) | [Bukkit (Outdated)](https://jd.bukkit.org/index.html?overview-summary.html)

# Search
While Bukkit's Javadocs does not contain a search bar, Paper & Spigot's do. Search results are categorized into 3 groups: Packages, Types, and Members. Generally, packages aren't very useful, so let's focus on the other two.

# Types - Event Listeners
Types are the backbone of the API. They encompass classes, interfaces, and enums. Generally, your code starts with an event listener, which is a form of class -- like [EntityShootBowEvent](https://papermc.io/javadocs/paper/1.15/org/bukkit/event/entity/EntityShootBowEvent.html) for example. This event fires when a player or entity shoots a bow. Simple, right? Well, to run a script when this event happens, you will need the full class path of the event listener.

In this case, it's `org.bukkit.event.entity.EntityShootBowEvent` -- generally, this class path can be seen at the top of the event page, at the bottom of a cascading list of other class paths. In this example, you can see `java.lang.Object`, then `org.bukkit.event.Event`, then `org.bukkit.event.entity.EntityEvent`, and finally, `org.bukkit.event.entity.EntityShootBowEvent`. This last line of text is the "full path" of the event listener (and this goes for anything else in the API, especially enums and interface members) and you will need to remember this trick going forward.

Once you have the full path, you can input this -- as a string -- into `core.event`, along with a listener function. In the `EntityShootBowEvent` example, that code might look something like this:
```javascript
core.event('org.bukkit.event.entity.EntityShootBowEvent', (event) => {
   console.log(event.getEntity().getType().toString());
});
```
In this code, any time an entity shoots a bow, it will log that entity's type to the console. For a player, it would log `PLAYER`. For a skeleton, it would log `SKELETON`, and so on. The reason these types are in all caps is because they are part of the `org.bukkit.entity.EntityType` enum. Speaking of enums...

# Types - Enums
An enum is essentially just a list of values a certain thing can be. In the `EntityType` example, any time you call `entity.getType()`, it's going to be a value listed in the `EntityType` enum, because that enum dictates what types an entity can be. Unlike JavaScript, Java is a very strict language.

A prime example of this strictness can be found in the `world.spawnEntity` function. You can't just do `world.spawnEntity(location, 'creeper')`, because that second argument is just a string. The function demands that second argument be a member of the `EntityType` enum. The correct method would be this: `world.spawnEntity(location, org.bukkit.entity.EntityType.CREEPER)`

Note how the last element is in all caps. This is how enum members are formatted, to set them apart from everything else. Enum members have a special naming format which can be used to avoid having to constantly look up the name for a skeleton for example (which of course is `org.bukkit.entity.EntityType.SKELETON`).

So far, we've been using `EntityType` as an example. However, there are enums for just about everything in the game, from `PotionEffectType` to `Material`, and even `Environment` (which is another word for overworld, nether, end, etc.). The point is, with most functions tied to the API, you can't just input a string. It needs to be a member from the correct enum.

# Types - Interfaces (And Members)
An interface is... well, think of it this way. The `self` variable in the `/js` command refers to your player -- which is an object extended from the `org.bukkit.entity.Player` interface. If you type `self.` into the `/js` command, you'll see tab completions for all the functions and properties you can access from there, but it's not really explained what these do. For that, you'd have to head on over to the [javadocs page](https://papermc.io/javadocs/paper/1.15/org/bukkit/entity/Player.html) for that interface.

As you can see, there's so much more than you might think, just in this one interface alone. We've got functions for getting health, effects, armor, inventory contents, fly speed, hunger bar info, the player's clientside weather, their spectator target, heck, even their COMPASS TARGET can be seen. And to top it all off, most of these values can not only be retrieved, but you can also set them yourself. And that's just a single interface out of a wide array. You have near-unlimited control of everything, and this is where that "full potential" really begins to show itself.

As for members, a member is just a function or value attached to the interface. In the `Player` example, an example of a member would be `.setCompassTarget` -- that's a function you can call from any entity implementing the `Player` interface, which of course, is any player on the server. There are way too many options to cover here, so feel free to experiment around with the API.

# What Are The Limits?
I mean... if it exists in Minecraft, it can likely be modified, manipulated, queried, viewed, etc. Generally, if you know how to read and use Javadocs, you can theoretically do anything you can imagine.