Script to sort grid cargo.

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/CargoSorter/script.cs)  
[Directory](https://github.com/Potateau/Space-Engineers/wiki/Directory#sortingdirectory)


***
The cargo sorter script functions within the grid that the programmable block is part of.  Item transfer between grids must be done using vanilla methods such as sorter conveyor blocks.  This functionality was chosen to ensure that a construction ship was not drained of all its components if it docked to a grid that was running the script.  It would also drain all the ice out of a ship's cargo which would not be fun for maintaining O2 and H2 levels.

Assembler and Refinery output inventories are automatically emptied into cargo containers if there are appropriate cargo containers available.

Currently working on balancing input inventories of refineries.  For now sharing mode is adequate for assemblers and they will only pull the resources they need into their input inventories.

## Custom Data Configuration
For any container to interact with the script the custom data field must be set properly following the text below. It is not case sensitive. Containers may be configured to store multiple types of items by writing all the related text items into the custom data field.

Note:

- Containers are only sorted within a grid.
- Items move as a stack and will only move if space is available for the entire stack. This is measured in L.
- Hydrogen and Oxygen Bottles are not sorted and will simply remain in whichever container they are placed.
- Script uses a loose text search so if you write Oregon in the custom data field it will sort ore into that container.

Ore Storage => ore  
Ingot Storage => ingot  
Component Storage => component  
Ammo Storage => ammo  
Tool Storage => tool  
Miscellaneous => misc  

## Development
Oxygen bottles have been identified to use TypeId of OxygenContainerObject.  Current script only checks for types of ore, ingot, components, ammo, and tools types.  
Hydrogen Bottles have been identified to use TypeId of GasContainerObject. ^*  
If script can properly identify the bottles in the inventories it will be updated to try to send them to an available O2/H2 generator or misc container.