## [Home](https://github.com/hb432/grakkit/wiki) | Grakkit | [Modules](https://github.com/hb432/grakkit/wiki/Modules)

[Basics](https://github.com/hb432/grakkit/wiki/Grakkit) | [Scripts](https://github.com/hb432/grakkit/wiki/Scripts) | Commands | [Events](https://github.com/hb432/grakkit/wiki/Events) | [Data](https://github.com/hb432/grakkit/wiki/Data)

# Custom Commands
There are two types of custom commands: Registered (sync) and Unregistered (async). A registered command can provide tab-completions, while an unregistered command can't.

The user script is an ideal location to add custom commands, as they will be registered to the server. Modules can do this as well... if they're imported from the user script. Basically, the custom command code execution must somehow be connected to the user script.

# Examples
This script will add the `/smite` command (inspired by essentials):
```javascript
core.command({
   name: 'smite',
   usage: '/smite <target>',
   permission: 'example.command.smite',
   execute: (player, target) => {
      if (target) {
         const instance = server.getPlayer(target);
         if (instance && instance.isOnline()) {
            instance.getWorld().strikeLightning(instance.getLocation());
            player.sendMessage('\u00a76Your target has been smitten.');
         } else {
            player.sendMessage('\u00a7cThat player is offline or does not exist!');
         }
      } else {
         player.sendMessage('\u00a7cYou must specify a target! Usage: \u00a7f/smite <target>');
      }
   },
   tabComplete: (player, target) => {
      return core.from(target, [ ...server.getOnlinePlayers() ].map((player) => player.getName()));
   }
})
```

This script adds 4 new commands for switching gamemodes (`/gms`, `/gmc`, `/gma`, `/gmsp`):
```javascript
const modes = Java.type('org.bukkit.GameMode');
core.command({
   name: 'gms',
   permission: 'example.command.gms',
   execute: (player) => {
      player.setGameMode(modes.SURVIVAL);
      player.sendMessage('\u00a77You are now in \u00a7fsurvival \u00a77mode.');
   }
});
core.command({
   name: 'gmc',
   permission: 'example.command.gmc',
   execute: (player) => {
      player.setGameMode(modes.CREATIVE);
      player.sendMessage('\u00a77You are now in \u00a7fcreative \u00a77mode.');
   }
});
core.command({
   name: 'gma',
   permission: 'example.command.gma',
   execute: (player) => {
      player.setGameMode(modes.ADVENTURE);
      player.sendMessage('\u00a77You are now in \u00a7fadventure \u00a77mode.');
   }
});
core.command({
   name: 'gmsp',
   permission: 'example.command.gmsp',
   execute: (player) => {
      player.setGameMode(modes.SPECTATOR);
      player.sendMessage('\u00a77You are now in \u00a7fspectator \u00a77mode.');
   }
});
```

# The Urban Dictionary command you never knew you wanted.
```javascript
core.command({
   name: 'urban',
   execute: (player, term) => {
      if (term) {
         player.sendMessage('[Urban] \u00a77Searching...');
         core.fetch(`https://api.urbandictionary.com/v0/define?term=${term}`, (response, error) => {
            if (response) {
               const json = response.json();
               if (json) {
                  const entry = json.list[0];
                  if (entry) {
                     player.sendMessage(`[Urban] \u00a77${entry.definition.split('\r\n')[0].replace(/[\[\]]/g, '')}`);
                  } else {
                     player.sendMessage(`[Urban] \u00a7cNo definition available!`);
                  }
               } else {
                  player.sendMessage('[Urban] \u00a7cAn API error occured!');
               }
            } else {
               player.sendMessage(`[Urban] \u00a7cAn error (HTTP ${error}) occurred!`);
            }
         });
      } else {
         player.sendMessage('[Urban] \u00a7cYou must provide a search term!');
      }
   }
})
```