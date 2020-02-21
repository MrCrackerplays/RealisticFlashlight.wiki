# flashlight
* Alias
* * `/fl`

The parent command for all flashlight commands, defaults to `/flashlight help`.

## flashlight help
* Usage
* * `/flashlight help`
* Permission
* * [flashlight.command.help](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandhelp)

Shows a list with all usages of all commands the sender has permission to use.
## flashlight set
* Usage
* * `/flashlight set <name>`
* Permission
* * [flashlight.command.set](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandset)

Creates/overwrites a flashlight with the name provided based on the item the player is holding in their hand.
## flashlight remove
* Usage
* * `/flashlight remove <name>`
* Permission
* * [flashlight.command.remove](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandremove)

Deletes the flashlight with the provided name.
## flashlight get
* Usage
* * `/flashlight get [name]`
* Permission
* * [flashlight.command.get](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandget)

Gives the player a [name] flashlight which will change to `default` if no name is provided.
## flashlight reload
* Usage
* * `/flashlight reload [configs/flashlights]`
* Permission
* * [flashlight.command.reload](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandreload)

Reloads the configs and/or flashlights depending on the presence of the optional argument and the sender's permissions.
## flashlight edit
* Usage
* * `/flashlight edit <name> <stat> <value>`
* Permission
* * [flashlight.command.edit](https://github.com/MrCrackerplays/RealisticFlashlight/wiki/Permissions#flashlightcommandedit)

Changes the <name> flashlight's <stat> to <value> instead of what it previously was.
<sup>only changes stat for <name> flashlights that are gotten from that point on</sup>