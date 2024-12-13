# Unloked_levels

Unloked_levels stores what levels are unlocked.

# Variables
## `_UnlokedLevels: Array[String]`
Stores which levels are unlocked
This variable shouldn't be accessed directly outside of this script

##  `AllUnlocked`
If this variable is true then all levels will be unlocked
**Note** this doesn't change `_UnlokedLevels` just makes the level all level buttons to be enabled

# Functions
## `func unlock_level(level:String):`
Pushes `level` to `_UnlokedLevels`