# Character
**Inherits [CharacterBody2D](https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html)**

**Location [/nodes/character.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/character.gd)**

Character is a custom type that is used for all playable characters it handles movement dying and recovering.

# Variables 
## `@export var walking_speed`
Character's walling speed

## `@export var jump_speed`
Character's jump_speed

## `var gravity`
Character´s gravitational acceleration, by default it is set to [`Gravity.gravity`](https://github.com/joaoCabralpv/die-and-recover/wiki/Gravity)

## `var selected :bool`
True if the character is selected
If the character is selected it can be controlled by the player  

## `var is_dead`
True if the character is dead

## `var in_hprc :bool`
True if the character is using the hprc

If the character is in the hprc, it can't move

# Functions
## `func input()`
Changes the velocity based on the player input

This function is only run if `selected` is true

## `func move()`
Handles movent using [`move_and_slide`](https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html#class-characterbody2d-method-move-and-slide)

## `func extra()`
Returns immediately by default, used to add extra functionality for a specific character

## `func _process(_delta)`
Is called every frame

calls `input()` if character is selected, alive and not using a hprc, then calls `move()` and extra()`

## `func select()`
Sets selected to ture

## `func unselect()`
Sets selected to false

## `func kill()`
Kills the player by setting `is_dead` to true, disabling collision and making the character invisible

## `func recover()`
Recovers the player by setting `is_dead` to false, enabeling collison and making the character visible