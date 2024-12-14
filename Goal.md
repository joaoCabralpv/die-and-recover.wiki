# Goal
**Inherits [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html**
**Location [/nodes/goal.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/goal.gd)**

A goal can is activated if it at least one [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) is colliding with it

# Variables
## `@export var Type:Types.GoalType`
The goal type. There are two goal types. 
For more information see [Types.GoalType](https://github.com/joaoCabralpv/die-and-recover/wiki/Types#goaltype)

## `var colliding:int`
The number of [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) that are currently colliding with this goal

# Functions 
## `func _on_body_entered(body)`
Called when a body enters the Goal and increments `colliding` if it's type is [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) 

## `func _on_body_entered(body)`
Called when a body exits the Goal and decrements `colliding` if it's type is [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) 
