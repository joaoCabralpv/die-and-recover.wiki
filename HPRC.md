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

## `var PlayerArray:Array[Character]`
The [Characters](https://github.com/joaoCabralpv/die-and-recover/wiki/Character) that are currently colliding with the HPRC

# Functions
## `func _on_area_2d_body_entered(body)`
Pushes `body` to [`PlayerArray`](https://github.com/joaoCabralpv/die-and-recover/wiki/HPRC/_edit#var-playerarrayarraycharacter) if it is a  [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Character)

## `func _on_area_2d_body_exited(body)`
Erases `body` to [PlayerArray](https://github.com/joaoCabralpv/die-and-recover/wiki/HPRC/_edit#var-playerarrayarraycharacter) if it is a  [Character](https://github.com/joaoCabralpv/die-and-recover/wiki/Character)

## `hprc_handler()`
Makes the HPRC keyboard visible, sets [`typingName`](https://github.com/joaoCabralpv/die-and-recover/wiki/Recovery#var-typingnamebool) to true and sets [`in_hprc`](https://github.com/joaoCabralpv/die-and-recover/wiki/Character#var-in_hprc-bool) in all [`Characters`](https://github.com/joaoCabralpv/die-and-recover/wiki/Character) in [`CharacterArray`](https://github.com/joaoCabralpv/die-and-recover/wiki/HPRC/_edit#var-playerarrayarraycharacter) to true

## `func typing_handler()`
Recovers dad character if it's name is typed

## `func exit_hprc()`
Called when HPRC stops being used(when a character is recovered or when ESC is pressed)

## `func _process(_delta)`

