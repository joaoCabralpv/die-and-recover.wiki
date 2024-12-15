# LevelButton
**Inherits [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html)**

**Location [/nodes/level_button.gd](https://github.com/joaoCabralpv/die-and-recover/blob/master/nodes/level_button.gd)**

A button that can be placed in levels and be pressed by characters

# Signals
## `signal pressed`
This signal is emitted when a [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) collides with the button and there are no other characters already colliding with the button
## `signal released`
This signal is emitted when all [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) leave the button

# Variables
## `var characters_colliding: int`
The number of characters that are colliding with the button

# Functions
## `func _on_body_entered(body)`
Emits [`signal pressed`](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#signal-pressed) when a [Character](https://github.com/
joaoCabralpv/die-and-recover/wiki/Cahracter) collides with the button and there are no other characters already colliding with the button

## `func _on_body_exited(body)`
Emits [`signal released`](https://github.com/joaoCabralpv/die-and-recover/wiki/_new#signal-released) when all [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) leave the button