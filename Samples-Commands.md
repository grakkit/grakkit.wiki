## [Home](Home) | [How To](HowTo) | [How It Works](HowItWorks) | Samples | [Readme Dump](ReadmeDump)
[Index](Samples) | [Events](Samples-Events) | Commands | [Data](Samples-Data)

# Code
```javascript
// smite a player
// inspired by essentials
// permission node: (example.command.smite)
core.command({
   name: 'smite',
   // permission required
   permission: 'example.command.smite',
   // error that displays if you don't have permissions
   error: '§cWho do you think you are? Thor?',
   execute: (player, target) => {
      if (target) {
         target = server.getPlayer(target);
         if (target) {
            target.getWorld().strikeLightning(target.getLocation());
            core.send(player, '§6Your target has been smitten.');
         } else {
            core.send(player, '§cThat player is offline or does not exist!');
         }
      } else {
         core.send(player, '§cUsage: /smite <target>');
      }
   },
   tabComplete: (player, ...args) => {
      if (args.length < 2) {
         const players = [ ...server.getOnlinePlayers() ].map((player) => player.getName());
         return players.filter((name) => name.includes(args[0]));
      }
   }
});

// urban dictionary definition grabber
// permission node: (none)
core.command({
   name: 'urban',
   execute: (player, term) => {
      if (term) {
         player.sendMessage('§7Searching...');
         try {
            const response = core.fetch(`https://api.urbandictionary.com/v0/define?term=${term}`);
            const json = response.json();
            if (json) {
               const entry = json.list[0];
               if (entry) {
                  core.send(player, `§6${entry.definition.split('\r\n')[0].replace(/[\[\]]/g, '')}`);
               } else {
                  core.send(player, '§cThat word does not have a definition!');
               }
            } else {
               core.send(player, '§cAn error occured in the urban dictionary database!');
            }
         } catch (error) {
            core.send(player, `§cAn error (HTTP ${error}) occured!`);
         }
      } else {
         core.send(player, '§cUsage: /urban <word>');
      }
   }
});
```