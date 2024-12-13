# UnlockedLevels

**Inherits [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)**

**Location [/autoloads/unlocked_levels.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/autoloads/unlocked_levels.gd)**

UnlockedLevels stores what levels are unlocked.

# Variables
## `_UnlockedLevels: Array[String]`
Stores which levels are unlocked
This variable shouldn't be accessed directly outside of this script

##  `AllUnlocked`
If this variable is true then all levels will be unlocked
**Note** this doesn't change `_UnlockedLevels` just makes the level all level buttons to be enabled

# Functions
## `func unlock_level(level:String):`
Pushes `level` to `_UnlockedLevels`