Script to sort grid cargo.

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/CargoSorter/script.cs)  
[In-Game Directory](https://github.com/Potateau/Space-Engineers/wiki/Directory#sortingdirectory)


***
<p align="justify">
The cargo sorter script functions within the grid that the programmable block is part of.  Item transfer between grids must be done using vanilla methods such as sorter conveyor blocks.  This functionality was chosen to ensure that a construction ship was not drained of all its components if it docked to a grid that was running the script.  It would also drain all the ice out of a ship's cargo which would not be fun for maintaining O2 and H2 levels.
</p>

<p align="justify">
Assembler and Refinery output inventories are automatically emptied into cargo containers if there are appropriate cargo containers available.
</p>

<p align="justify">
Many basic sorting functions are done by the base game.  This includes getting ore to refineries, the needed ingots to assemblers, and bottles that need filling to O2/H2 generators.
</p>

## Potential User Issues
<p align="justify">
A cycle of five seconds has been added where the script reads real time and tries to move bottles for five seconds and then leaves bottles alone for five seconds. This gives the grid a chance to automatically move the bottles into O2/H2 Generators, Oxygen Tanks, or Hydrogen Tanks to fill them.

I have noticed when interacting with other mods or modded blocks that move items into said blocks the script can run into an error where it tries to move an item after a mod has already moved it. This makes the script stop and needs to be manually restarted.
</p>

## Custom Data Configuration
<p align="justify">
For any container to interact with the script the custom data field must be set properly following the text below. It is not case sensitive. Containers may be configured to store multiple types of items by writing all the related text items into the custom data field.
</p>

Note:

- Containers are only sorted within a grid.
- Items move as a stack and will only move if space is available for the entire stack. This is measured in L.
- Hydrogen and Oxygen Bottles are sorted with tools.
- The script will try to keep space available in O2/H2 generators for at least one bottle.  You will notice ice being taken out of and back into the generator if the volume would not allow one bottle (120L).
- Script uses a loose text search so if you write Oregon in the custom data field it will sort ore into that container.

Ore Storage => ore  
Ingot Storage => ingot  
Component Storage => component  
Ammo Storage => ammo  
Tool Storage => tool  
Miscellaneous => misc  

## Development
<p align="justify">
Currently working on balancing input inventories of refineries.  For now sharing mode is adequate for assemblers and they will only pull the resources they need into their input inventories.
</p>

Reduce use of global variables and instead properly use sending the variable to the function