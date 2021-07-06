## Data we need
* 2D array of rooms to act as our level schema (the current output of the DungeonGenerator script)
* The location of the first room, so that we can spawn the player (currently a private value in DungeonGenerator)
* A way to define what sort of theme the level will have
* A way to define the probability of specific room types (loot, healing, etc)
* A place to store any other properties we may need for the level (ex. enemy spawn rates and types, which boss will be at the end if any)


## Proposal
* A DungeonInitializer gameobject in the scene that builds the level in the Start() method. From the 2D array, we have, it should be as simple as multiplying the indices by 15 (the dimensions of our rooms) and spawning them at that location.
* Creation of a config file (.ini, maybe .json?) to contain the currently hardcoded inputs of DungeonGenerator (minRooms should be enough, from that we can calculate the starting room location), and all the level-specific configs.
* Dungeon scene should be created programatically at runtime. Each level is its own scene.


## Concerns
* Failsafes: What to do if DungeonGenerator fails? We have a bug there that we absolutely have to fix, but it'd be nice to also have a second layer of protection here.