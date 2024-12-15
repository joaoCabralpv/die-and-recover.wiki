# LevelMenuButton
**Inherits [Button](https://docs.godotengine.org/en/stable/classes/class_button.html)**

**Location [/nodes/level_menu_button.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/level_menu_button.gd)**

Not to be confused with [LevelButton](https://github.com/joaoCabralpv/die-and-recover/wiki/LevelButton),a LevelMenuButton is used on `level_menu`, clicking a LevelMenuButton loads the corresponding level

# Signals
## `signal level_selected(LevelPath:String)`
Emitted when when the button is cliked. The LevelPath is the path to the level it loads, stored in [`@export var LevelPath: String`]()

# Variables
## `@export var LevelPath: String`
The path to the level the button loads when clicked

# Functions 
## func _ready()
Disables the button if the [`UnlockedLevels.AllUnlocked`](https://github.com/joaoCabralpv/die-and-recover/wiki/UnlockedLevels#allunlocked) is true or the button's text is in [`UnlockedLevels._UnlockedLevels`](https://github.com/joaoCabralpv/die-and-recover/wiki/UnlockedLevels#_unlockedlevels-arraystring)

## func _pressed()
Emits [`signal level_selected(LevelPath:String)`](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#signal-level_selectedlevelpathstring) with [`LevelPath`](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#export-var-levelpath-string)