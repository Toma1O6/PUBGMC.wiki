# Battle Royale mode
Your target is to be the last team alive. Compete against other players and/or AI in progressively shrinking playzone and find out who is the best.

## Selection
Select this game type using `/game select pubgmc:battle_royale` command

## Configuration
Default configuration file: `/pubgmc/game_configs/pubgmc_battle_royale.json`

## Configuration schema
- worldConfiguration: `{map}`
  - doDaylightCycle: `boolean`, default `false` - Whether daylight cycle will progress in your game
  - dayTime: `int <0;23999>`, default `5000` - Time of day at the start of game
  - doWeatherCycle: `boolean`, default `false` - Whether dynamic weather cycle can be used
  - weatherType: `WeatherType [CLEAR,RAIN,THUNDER]`, default `CLEAR` - Which weather type will be selected at start of game
  - weatherDuration: `int <0;1 000 000>`, default `1 000 000` - How long will selected weather be active
- automaticGameJoining: `boolean`, default `true` - Players are automatically added into game on game initialization
- teamSize: `int <1;...>`, default `4` - Max member count in single team
- planeSpeed: `float <0.1;10.0>, default `1.0` - Plane speed multiplier, lower value means slower plane travel, useful for large maps
- planeFlightDelay: `int <0;...>`, default `100` - How long will plane wait before moving, can help to ensure that all players are correctly loaded
- planeFlightHeight: `int <15;270>`, default `256` - At which Y coordinate the plane will fly
- playzoneGenerationDelay: `int <0;...>`, default `2400` - Time before first playzone is generated
- entityCount: `int <1;...>`, default `64` - Max entity count allowed for the game including both players and AIs
- allowAi: `boolean`, default `true` - If missing player slots can be filled with AI entities
- allowAiCompanions: `boolean`, default `true` - If missing player slots within teams can be filled with AI entities
- aiSpawnInterval: `int <100;...>`, default `300` - Delay between single AI team spawns. Multiplied by team size, so for 4-member team the value will be 1200
- initialAiSpawnDelay: `int <0;...>`, default `1200` - Delay before first AI team is spawned
- displayChatDeathMessages: `boolean`, default `false` - Player deaths will be displayed in chat
- zonePhases: `[list{map}]`
  - shrinkScale: `float <0.0;1.0>`, default `0.5` - How much will current playzone shrink - 0.5 = 50% of current size
  - damage: `float <0.0;...>`, default `2.0` - How much damage will be applied when entity is outside playzone
  - damageInterval: `int <-1;...>`, default `20` - How often will be the damage amount applied
  - shrinkTime: `int <0;...>`, default `600` - How long will the shrink phase take
  - shrinkDelay: `int <0;...>`, default `600` - How long will the playzone wait before starting to shrink
  - airdropTrigger: `AirdropTrigger [NONE, ANY, ON_SHRINK_START, ON_SHRINK_END]`, default `ON_SHRINK_END` - When will the airdrop spawn be triggered within this playzone phase

### Schema changelog
#### 1.10.2
- Added `displayChatDeathMessages`

#### 1.10.1
- Added `planeFlightDelay`
- Added `zonePhases.airdropTrigger`
