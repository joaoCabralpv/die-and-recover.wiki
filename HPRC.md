# HPRC
**Class [Recovery](https://github.com/joaoCabralpv/die-and-recover/wiki/Recovery)**

**Location [/scenes/hprc](https://github.com/joaoCabralpv/die-and-recover/tree/master/scenes/hprc)**

**Children HPRCKeyboard**

When the selected player is colliding with it, it opens the hprc keyboard menu, if a dead [Character's](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) name is typed, the character is recovers

# Signals
## `signal recover(player:Character)`
Emitted when the [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Cahracter) in `player` needs to be recovered

# Variables 
## `@onready var textInput:LineEdit = $HPRCKeyboard.get_child(0)`
The LineEdit on the HPRCKeyboard

This variable should NOT be writen to.

## `@onready var level:Level = $".."`
The [Level](https://github.com/joaoCabralpv/die-and-recover/wiki/Level) the HPRC is in

This variable should NOT be writen to.

## var PlayerArray:Array[Character]
The [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Character) that are currently colliding with the HPRC