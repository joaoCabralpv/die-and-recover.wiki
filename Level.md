# Level 
**Inherits [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html#class-node2d)**

**Location [/nodes/level.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/level.gd**

A level, it handles a lot of different things

# Signals
## signal change_scene(ScenePath:String)
Emitted when the level is exited, it is connected to the [`Root`](https://github.com/joaoCabralpv/die-and-recover/wiki/Root) node

<details> <summary> <h1> Variables </h1> </summary>

## var PlayerArray: Array[Character]
Stores all the characters in the level
## var DeadPlayerArray: Array[Character]
Stores all the dead characters
## var SelectedPlayerIndex: int
Index of the selected player on [`PlayerArray`](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#var-playerarray-arraycharacter)
## var GreenFlagArray: Array[Goal]
Stores all the green flags in the level
## var RedFlagArray: Array[Goal]
Stores all the red flags in the level
## var RecoveryCenterArray: Array[Recovery]
Stores all the recovery centers in the level
## var camera:LimitCamera
Stores the LimitCamera in the level if it has one
## var has_camera:bool
Ture if the level has a LimitCamera
## @export var unlock_when_completed:String
Name of the level this level unlocks when completed

</details>


<details> <summary> <h1> Functions </h1> </summary>

## `func select_player()`
Sets the first [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) in the [PlayerArray](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#var-selectedplayerindex-int) and prints the [PlayerArray](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#var-selectedplayerindex-int) to the console
## `func setup_goals(goal:Goal)`
Pushes the `goal` passed to the corresponding array according to it's [type](https://github.com/joaoCabralpv/die-and-recover/wiki/Goal#export-var-typetypesgoaltype) 

Ex: A goal where it's type is Green would de pushed to the GreenFlagArray while a goal where it's type is Red would go to RedFlagArray

## `func setup_objects()`
Setups various objects by pushing thing into array or by connecting signals

## `func _ready()`
Executed when the level starts 

Calls `setup_objects()` and `select_player()`

## `func _kill_player(object)`
Kills `object if it is a [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter)

## `func _recover_player(player:Character)`
Recovers `player`

## `func check_typing_hprc() -> bool`
returns true if a hprc is being used

## `func swap_character()`
Swaps the selected player to the next alive player on `CharacterArray`

## `func check_goals() -> bool
Checks if all check_[goal type](Ex:`check_green_flags()`) functions return true 

## `func check_green_flags() -> bool`
Returns ture if there are no green flags in the level or if at least one green flag is colliding with a character

## `func check_red_flags() -> bool`
Returns ture if there are no red flags in the level or if all read flags are colliding with a character

## `func update_camera()`
Changes the camera position to the selected players position

## `func _process(_delta)`
Calls `swap_characters` when `swap` action is triggered, there are player in the level and an hprc is not being used

Unlocks the level in `unlock_when_completed` and changes the scene to the level menu if `check_goals` is true

Call `update_camera()` if the level has a camera

</details>

