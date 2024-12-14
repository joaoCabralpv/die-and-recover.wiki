# Door
**Inherits [StaticBody2D](https://docs.godotengine.org/en/stable/classes/class_staticbody2d.html)**
**Location [/nodes/door.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/door.gd)**

A door can open and close vertically at a speed set by `@export var speed`

# Enums
## `State`
* `Open` The door is opening
* `Close` The door is closing

# Variables
## `var state:State` 
Stores the current door state
## `@export var speed`
Opening and closing speed

# Function
## `func open()`
Sets `state` to `State.Open`
## `func close()`
Sets the state to `State.Stop`
## `func _process(delta)`
Opens or closes the door by changing [scale.y](https://docs.godotengine.org/en/4.3/classes/class_node2d.html#class-node2d-property-scale)

