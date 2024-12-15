# LimitCamera
**Inherits [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html)**
**Location [/nodes/limit_camera.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/limit_camera.gd)**

A LimitCamera is a Camera2D but with 4 [Node2Ds](https://docs.godotengine.org/en/stable/classes/class_node2d.html#class-node2d) as children (added separately) that are named top ,bottom ,left and right that mark that mark its [limits](https://docs.godotengine.org/en/stable/classes/class_camera2d.html#class-camera2d-property-limit-left) based on the nodes position

# Variables
## `var topNode:Node2D = null`
## `var bottomNode:Node2D = null`
## `var leftNode:Node2D = null`
## `var rightNode:Node2D = null`


## Functions
## `func _ready()`
Sets the camera limits based on the four children Node2Ds
