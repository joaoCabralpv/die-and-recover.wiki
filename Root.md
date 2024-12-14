# Root
**Inherits [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)**

**Location [/scenes/root_scene](https://github.com/joaoCabralpv/die-and-recover/tree/master/scenes/root_scene)**

The root node is the parent most other nodes(except autoloads and the root node from godot)
This nodes handles creating and destroying scenes like levels and menus

# Fuctions
## `func _ready():`
Prints the startup message to the console and calls change_scene on the main menu scene

## `func change_scene(scenePath:String):`
* Removes and frees all children in the root node
* Instantiates a new scene indicated by the scenePath variable
* Connects the `change_scene` signal to itself so the scene can be changed again