<p align="justify">
To display grid cargo and maintain stock.  Builds on the Cargo Display script to also include maintaining stock levels of items if requested on the display panel.
</p>

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/CargoDisplayAndAssembly/script.cs)  
[In-Game Directory](https://github.com/Potateau/Space-Engineers/wiki/Directory#cargodisplayandassembledirectory)  
[SubtypeId Reference](https://github.com/Potateau/Space-Engineers/wiki/SubtypeId-Reference)

***
<p align="justify">
The cargo display and assembly script functions within the grid that the programmable block is part of.  This functionality was chosen so inventories did not change if a ship docked to the grid running the script.  It also allows smaller ships to run this script while docked.  Further, many items could be falsely queued into assemblers if it effected connected grids.
</p>

<p align="justify">
The script is not meant to connect to massive assembler stations and instantly refill large amounts of missing items.  It works perfectly fine on grids with a large amount of assemblers.  Instead it has been designed to be more of a passive system only queueing a default of 10 items about every 2 seconds(100 ticks).  This keeps your assemblers free of large production queues so you can still manually queue a blueprint or large order of items that you may not otherwise have been keeping stock of with the script. The script supports a custom value by typing a number into the run argument of the programmable block. Do be aware that the larger the number the higher the production will overshoot the targeted value.
</p>

## Potential User Issues
<p align="justify">
This script highly recommends the grid having only one assembler that is not set to cooperative mode. The enables the script to send the production target to the one assembler and then the rest take the queue from it allowing for faster production. The queue has been set to a default of 50 at a time so you will not overshoot the production goal by a large amount. No big push or reason to add a feature to try to hit the production target exactly.

If at any time any of the assemblers on the grid have a queue then this script will not add anything to the production queue. This means queuing something and not having the ingots for it will halt all production.
</p>

## Custom Data Configuration
<p align="justify">
To display the inventories of items and control stock of those items the first line in the Custom Data field must be "cargodisplayandassembly"
</p>

Note:
- Refer to .sbc files in SpaceEngineers\Content\Data for the subtypeId of items or the quick reference linked above for common component subtypeId's.
- Ores and Ingots cause an issue since they share the same name. Include "ore" or "ingot" as a suffix in the filename to distinguish.
- Stone and Ice are ores.
- Hydrogen and Oxygen displays are custom. See in the example below for hydrogen; oxygen uses the same format. No display name functionality.
- The "/" is necessary where shown.
- The "=" is necessary for the automatic stock portion of the script to function, otherwise the script functions as an inventory display only.

<p align="justify">
Enter the items you want to see the inventory of and use the auto assembly functionality on each line as "subtypeId/displayname=number" where the number is the target minimum items to keep in stock.  The subtypeId is case sensitive.  Stock minimum numbers will be formatted for display so large numbers will display with the symbols k for thousand and m for million.
</p>

Example Custom Data Text:  
cargodisplayandassembly  
Steel Plate/Steel Plates=100000  
Large Tube/Large Steel Tubes=1000  
line break  
hydrogen storage/  
hydrogen capacity/  
hydrogen tank count/ 

<p align="justify">
If only the display functionality is required, enter the items you want to see the inventory of on each line as "subtypeId/displayname".  Use "line break" to get a line break in the display.  Formatting must follow the example below.
</p>

Example Custom Data Text:  
cargodisplayandassembly  
Steel Plate/Steel Plates  
Large Tube/Large Steel Tubes  
line break  
hydrogen storage/  
hydrogen capacity/  
hydrogen tank count/   

## Quick Reference Supported Items for Assembly
<p align="justify">
Getting the item subtypeId to a blueprint is done through hardcoded if statements in the script.  Not all items are automatically supported so I have to go through them and manual add them.  Updates could potentially break this.  This also means components from mods are not supported.  The table below provides all the current working assembly requests.
</p>

|Display Name|SubtypeId|Blueprint SubtypeId|Assembly Supported|
|:---:|:---:|:---:|:---:|
|200mm Missile Container|Missile200mm|Missile200mm|Yes|
|25x184mm NATO Ammo Container|NATO_25x184mm|NATO_25x184mmMagazine|Yes|
|5.56x45mm NATO Magazine|NATO_5p56x45mm|NATO_5p56x45mmMagazine|Yes|
|Bulletproof Glass|BulletproofGlass|BulletproofGlass|Yes|
|Canvas|Canvas|Canvas|Yes|
|Computer|Computer|ComputerComponent|Yes|
|Construction Component|Construction|ConstructionComponent|Yes|
|Detector Components|Detector|DetectorComponent|Yes|
|Display|Display|Display|Yes|
|Explosives|Explosives|ExplosivesComponent|Yes|
|Girder|Girder|GirderComponent|Yes|
|Gravity Generator Components|GravityGenerator|GravityGeneratorComponent|Yes|
|Interior Plate|InteriorPlate|InteriorPlate|Yes|
|Large Steel Tubes|LargeTube|LargeTube|Yes|
|Medical Components|Medical|MedicalComponent|Yes|
|Metal Grid|MetalGrid|MetalGrid|Yes|
|Motor|Motor|MotorComponent|Yes|
|MR-20 Magazine|AutomaticRifleGun_Mag_20rd|AutomaticRifleGun_Mag_20rd|Yes|
|Power Cell|PowerCell|PowerCell|Yes|
|Radio-Communication Components|RadioCommunication|RadioCommunicationComponent|Yes|
|Reactor Components|Reactor|ReactorComponent|Yes|
|Small Steel Tube|SmallTube|SmallTube|Yes|
|Solar Cell|SolarCell|SolarCell|Yes|
|Steel Plates|SteelPlate|SteelPlate|Yes|
|Superconductor Component|Superconductor|Superconductor|Yes|
|Thruster Components|Thrust|ThrustComponent|Yes|
|Zone Chip|ZoneChip|ZoneChip|Yes|
|MR-50A Magazine|RapidFireAutomaticRifleGun_Mag_50rd|RapidFireAutomaticRifleGun_Mag_50rd|Yes|

- all items are supported for display if you know the correct subtypeId