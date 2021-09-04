Script for displaying grid cargo onto text panels.

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/CargoDisplay/script.cs)  
[Directory](https://github.com/Potateau/Space-Engineers/wiki/Directory#cargodirectory)  
[SubtypeId Reference](https://github.com/Potateau/Space-Engineers/wiki/SubtypeId-Reference)

***
The cargo display script functions within the grid that the programmable block is part of.  This functionality was chosen so inventories did not change if a ship docked to the grid running the script.  It also allows smaller ships to run this script while docked.

Includes assembler and refinery inventories.

## Custom Data Configuration
To display the inventories of items the first line in the Custom Data field must be "cargodisplay"

Note:
- Refer to .sbc files in SpaceEngineers\Content\Data for the subtypeId of items.
- Ores and Ingots cause an issue since they share the same name. Include Ore or Ingot as a suffix in the filename to distinguish.
- Stone and Ice are ores.
- Hydrogen and Oxygen displays are custom.  See in the example below for hydrogen; oxygen uses the same format.  No display name functionality.
- The "/" is necessary where shown.

Enter the items you want to see the inventory of on each line as "subtypeId/displayname".  Use "line break" to get a line break in the display. Formatting must follow the example below.

**Example Custom Data Text:**  
cargodisplay  
Steel Plate/Steel Plates  
Large Tube/Large Steel Tubes  
line break  
hydrogen storage/  
hydrogen capacity/  
hydrogen tank count/  

Additional information may also be displayed to communicate production goals.  Adding "=number" to the end of a line will display "/number" after the inventory count.

**Example Custom Data Text:**  
cargodisplay  
Steel Plate/Steel Plates=100000  
Large Tube/Large Steel Tubes=1000  
line break  
hydrogen storage/  
hydrogen capacity/  
hydrogen tank count/  

## Quick Reference
|Display Name|SubtypeId|
|:---:|:---:|
|Steel Plates|SteelPlates|
|Large Steel Tubes|LargeTube|
- this list is for reference if you do not know how to access the .sbc files
- all items are supported for display if you know the correct subtypeId