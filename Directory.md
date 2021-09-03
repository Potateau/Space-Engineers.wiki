The directory script does nothing but display information on how to use the other scripts.

Access the in-game directory by typing "directory" into the first line of the custom data of an LCD panel (known as a text panel in-game).

The following sub-directories are supported.  I figured if you are here you might just want to use this wiki as the directory instead of the in-game display.  Text is not the same as in-game.  Some items are explained further here.  Text space is limited in-game.

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/Directory/script.cs)

## "sortingdirectory"

For any container to interact with the script the custom data field must be set properly following the text below.  It is not case sensitive.
Containers may be configured to store multiple types of items by writing all the related text items into the custom data field.

[Main Page](https://github.com/Potateau/Space-Engineers/wiki/Cargo-Sorter)  
[Associated Script](https://github.com/Potateau/Space-Engineers/wiki/Cargo-Sorter)

Note:
- Containers are only sorted within a grid.
- Items move as a stack and will only move if space is available for the entire stack.  This is measured in L.
- Hydrogen and Oxygen Bottles are not sorted and will simply remain in whichever container they are placed.
- Script uses a loose text search so if you write Oregon in the custom data field it will sort ore into that container.


Ore Storage => ore  
Ingot Storage => ingot  
Component Storage => component  
Ammo Storage => ammo  
Tool Storage => tool  
Miscellaneous => misc


## "cargodirectory"

To display the inventories of items the first line in the Custom Data field must be "cargodisplay"

[Associated Script](https://github.com/Potateau/Space-Engineers/wiki/Cargo-Display)

Note:
- Refer to .sbc files in SpaceEngineers\Content\Data for the filename of items.
- Ores and Ingots cause an issue since they share the same name. Include Ore or Ingot as a suffix in the filename to distinguish.
- Stone and Ice are ores.
- Hydrogen and Oxygen displays are custom.  See in the example below for hydrogen; oxygen uses the same format.  No display name functionality.
- The "/" is necessary where shown.

Enter the items you want to see the inventory of on each line as "filename/displayname".  Use "line break" to get a line break in the display. Formatting must follow the example below.

Example Custom Data Text:  
cargodisplay  
Steel Plate/Steel Plates  
Large Tube/Large Steel Tubes  
line break  
hydrogen storage/  
hydrogen capacity/  
hydrogen tank count/  
