## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Index](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | Custom Commands | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Web Requests](https://github.com/hb432/grakkit/wiki/Web-Requests) | [Async Code](https://github.com/hb432/grakkit/wiki/Async-Code) | [Data Storage](https://github.com/hb432/grakkit/wiki/Data-Storage) | [Using Javadocs](https://github.com/hb432/grakkit/wiki/Using-Javadocs) | [Tweaking](https://github.com/hb432/grakkit/wiki/Tweaking)

### Important!
Single-Line comments in JavaScript do not parse properly in Grakkit. We're looking into this issue and will remove this section once a solution is found.

# Custom Commands
There are two types of custom commands: Registered (sync) and Unregistered (async). A registered command can provide tab-completions, while an unregistered command can't.

Files in the scripts folder are an ideal location to add custom commands, as they will be registered to the server. Modules can do this as well... if they're required from a file in the scripts folder. Basically, the custom command code execution must somehow be connected to the scripts folder.

# Example Code
This script will add the `/smite` command (inspired by essentials):
```javascript
core.command({
   name: 'smite',
   usage: '/smite <target>',
   execute: (player, target) => {
      if (target) {
         const instance = server.getPlayer(target);
         if (instance && instance.online) {
            instance.world.strikeLightning(instance.location);
            player.sendMessage('\u00a76Your target has been smitten.');
         } else {
            player.sendMessage('\u00a7cThat player is offline or does not exist!');
         }
      } else {
         player.sendMessage('\u00a7cYou must specify a target! Usage: \u00a7f/smite <target>');
      }
   },
   tabComplete: (player) => {
      return [ ...server.onlinePlayers ].map(player => player.name);
   }
});
```

This script adds 4 new commands for switching gamemodes (`/gms`, `/gmc`, `/gma`, `/gmsp`):
```javascript
global.gameModes = org.bukkit.GameMode;
core.command({ name: 'gms', execute: player => player.gameMode = gameModes.SURVIVAL });
core.command({ name: 'gmc', execute: player => player.gameMode = gameModes.CREATIVE });
core.command({ name: 'gma', execute: player => player.gameMode = gameModes.ADVENTURE });
core.command({ name: 'gmsp', execute: player => player.gameMode = gameModes.SPECTATOR });
```