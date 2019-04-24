This mod has quite a few classes, which can be quite confusing if you're not acclimatised (or acclimatized over the pond) to the code base. Here's a list of some important ones, and what they do in a nutshell.

* LegacyWorldSavedData - manages the save data for legacies
* LegacyLoader - reads data from LegacyWorldSavedData, loads legacies, and grants the player legacies if necessary
* ModItems - registers all the items
* ModBlocks - registers all the blocks
* KeyInputHandler - registers all the controls
* LorienLegacies - the main class of the mod. Registers with Forge and sets up a few things like initialisation (initialization in American English - my spell checker keeps saying I'm wrong).
* LegacyManager - updates all the legacies once per tick and manages toggling them
* OreGen (in _worldgen_ package) - makes Loralite Ore generate naturally in the world
