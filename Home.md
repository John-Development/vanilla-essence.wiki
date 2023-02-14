# Features:
This mod adds some features to basic minecraft mechanics to make vanilla a greater experience.

It is important to note that this mod is meant to work in server side, so players don't need to install it in their clients to play in a server with this mod.

Current features:
- **Better beacons**: Beacons now will cover a bigger radius depending on the materials they are built and the item it is activated with. The idea and values were taken from [this reddit post](https://www.reddit.com/r/minecraftsuggestions/comments/i7e1vx/beacons_being_buffed_by_different_materials/), in which you can find more information about how it works.
- **End crystal spawnproof area**: End crystals will spawnproof their area around in a radius of 32 blocks in the four cardinal directions and 64 blocks above the crystal (by default). This feature is the same as the mod [Mob proof crystals](https://www.curseforge.com/minecraft/mc-mods/mob-proof-crystals). The original idea of this feature was made by [ethnographie](https://www.planetminecraft.com/member/ethnographie/) and you can find the original datapack [here](https://www.planetminecraft.com/data-pack/mob-proof-crystals/).
- **Renewable sand**: Husks can drop sand when killed by player (affected by looting).
- **Scaffolding building extension** (**Currently not implemented**): When placing scaffolding in the air, the limit of scaffolding placed can be extended.
- **Villager restock**: Villages can restock more (or less) times a day and more (or less) often.0
- **Lure atraction**: Any usable item can now be enchanted with Lure. Items equipped that are enchated with Lure (except for the phishing rod) will atract items around the player as with experience orbs. Each Lure enchantment level will increase the speed and the radius of the effect.
- **Redstone powered jukeboxes**: Jukeboxes have the ability to be powered with redstone. Disks can be inserted from above with hoppers and droppers and removed with hoppers and redstone signals.
- **Copper oxidation**: Copper can be instantly oxidized one step by throwing a splash bottle of watter. This only works for copper blocks (none of the cut variants included).
- **One level renaming**: The cost to rename anything with an anvil will always be 1xp level.
- **Invinite enchanting**: The maximun xp level cost for any anvil operation wil be 39, meaning that any normally _too expensive_ operation is not that expensive anymore.

# Configuration:

## Description:
- **beacons-enabled**: Enables/Disables the beacon modification option.
- **crystal-enabled**: Enables/Disables the end crystal mob proof option. 
- **crystal-lower-limit-distance**: This option specifies the bottom distance between the affected area and the block where the end crystal is located (one above the obsidian). By default it is set to 1 so that the last layer affected is the one below the end crystal (the obsidian one).
If you set it to 16, the area wil be lowered 16 blocks from the crystal. This will not expand the affected area, just move it in the Y coord.
- **crystal-name**: This option is meant to be used when you want to make only certain crystals to be able to spawnproof. Basically leaving it blank will make every crystal to be spawnproofing. Writing some word (or words) like "spawnproof" (spaces also allowed) will force players to rename crystals with a nametag named "spawnproof" to make them spawnproof their surroundings.
- **crystal-radius**: The radius of the crystal area.
- **magnetic-lure-enabled**: Enables/Disables the magnetic lure feature.
- **oxidation-enabled**: Enables/Disables the splash copper oxidation.
- **redstoned-jukeboxes-enabled**: Enables/Disables the redstone powered jukeboxes feature.
- **sand-enabled**: Enables/Disables the sand drop of husks.
- **scaff-enabled** (**Currently not implemented**): Enables/Disables the scaffolding building limit modification.
- **scaff-limit** (**Currently not implemented**): Sets the max number of scaffolding blocks that can be placed in the air before they get affected by gravity.
- **vill-enabled**: Enables/Disables the villager restocking modification.
- **vill-daily-restocks**: Sets the number of daily restocks each villager can do of each trade.
- **vill-time-between-restocks**: Sets the number of game ticks that villager will take to succed doing a restock.
- **one-lvl-renaming-enabled**: Enables/Disables the one lvl renaming modification.
- **infinite-enchanting-enabled**: Enables/Disables the one infinite enchanting modification.

## Default config
There is an option to set the default options for new worlds created using the `default` flag in each command.

Eg: 
- `/gamerule betterBeacons true` will only change the current world value.
- `/gamerule default betterBeacons true` will set the value for every **NEW** world created. Old worlds will keep their specific config that can be changed with the previous command.

# Commands:
Every option can be changed via in-game commands. The commands are listed below:
- /gamerule betterBeacons _value_
- /gamerule doEndCrystalsLimitSpawn _value radius lowDistance name_
- /gamerule doHusksDropSand _value_
- /gamerule scaffoldingHangLimit _length_ (**Currently not implemented**)
- /gamerule dailyVillagerRestocks _dailyRestocks timeBetweenRestocks_
- /gamerule magneticLure _value_ 
     <br> *this will require a game restart in order to take effect
- /gamerule redstonedJukeboxes _value_
- /gamerule splashOxidize _value_
- /gamerule oneLvlRenaming _value_
- /gamerule infiniteEnchanting _value_
