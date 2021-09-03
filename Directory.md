The directory script does nothing but display information on how to use the other scripts.

Access the in-game directory by typing "directory" into the first line of the custom data of an LCD panel.

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/Directory/script.cs)

***

The following sub-directories are supported.  
- The Main Page link brings you to the page for the script that the directory supports.
- The Script Link brings you directly to the functioning script that does what the directory supports.



## "cargosortingdirectory"
To sort grid cargo.  

[Main Page](https://github.com/Potateau/Space-Engineers/wiki/Cargo-Sorter)  
[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/CargoSorter/script.cs)

## "cargodisplaydirectory"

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
