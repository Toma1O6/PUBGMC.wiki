In version 1.9.0 the game system got complete rewrite and everything has been changed when compared to the old version.

> Currently there is no GUI available for game management, so everything has to be setup via commands and this wiki targets only the command method. This may change in future versions

## Basics
Every game type basically requires 2 main things:
1. Lobby
2. Game Map


### Lobby
Lobby is location somewhere on map which is used as gathering point when starting/ending game. Players are immune to damage within lobby.

Creation/Change of game lobby is handled by `/game lobby <xCenter> <yCenter> <zCenter> <radius>`

### Game map
Game maps are playable areas for all games. Every map has to have unique name for identification and maps cannot overlap each other! Maps also hold various game point such as spawns, points of interest, capture zones and more.

There are 2 ways to create new game map, both via command:
- `/game map create <mapName> center <centerX> <centerZ> <radius>` - By registering map center
- `/game map create <mapName> corners <corner1x> <corner1z> <corner2x> <corner2z>` - By registering 2 known edges as map corners

#### POI Creation
Various game map point such as spawners, capture zones can be created and managed via creative mode items (from Map Accessories)

***

Once you have lobby and atleast one map, you can select your desired game mode using `/game select <gameType>` (you can always use tab for autocompletion).

### Game Initialization
After finishing each game (or selecting new game type) you need to initialize new instance before you will be able to play. That is done using simple `/game init` command. This should teleport everyone to lobby, offer for example loadout selection and let you know, that game is ready for starting.

After game initialization players should be able to invite friends to teams, select their desired teams etc. So always give players atleast 1 minute (optional) to invite their friends and setup everything.

### Game Starting
If you are ready for playing, run `/game start <mapName>` command and enjoy. It is possible that the game mode will require some specific setup for map, but it will let you know.