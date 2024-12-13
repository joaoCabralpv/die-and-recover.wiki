# Types
**Inherits [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)**

**Location [autoloads/types.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/autoloads/types.gd)**

Types is an autoload that stores types the can be accessed by all nodes.

# Enums
## `GoalType`
`GoalType` is an enum that represents the type of goal that a goal is.

For a level to be completed, all present GoalTypes have to be satisfied.

* To satisfy `GoalType.Green`, at least one of the goals with the corresponding type must be colliding with a Character.
* To satisfy `GoalType.Red`, all goals with the corresponding type must be colliding with a Character.