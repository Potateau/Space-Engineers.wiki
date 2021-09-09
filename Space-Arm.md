A script that lets you remote control a set of pistons, rotors, and hinges through normal ship movement inputs.  

[Script Link](https://github.com/Potateau/Space-Engineers/blob/main/Space%20Arm/script.cs)  
[In-Game Directory](https://github.com/Potateau/Space-Engineers/wiki/Directory#spacearm)  

***
<p align="justify">
The space arm script can be used for making a remote control set of pistons, rotors, and hinges.  These parts are all controlled from a dedicated cockpit.  The movement inputs to the cockpit determine how the pistons and rotors move.
</p>

## Potential User Issues

<p align="justify">
Script has a static input sensitivity.  Pistons, rotors, and hinges may move too fast or too slow for your liking. 

The script will automatically rename any piston, rotor, hinge, or cockpit that it interacts with to contain the contents of the cockpit's custom data field.  
</p>

## Custom Data Configuration

### Configuring Cockpits

<p align="justify">
All space arms require a dedicated cockpit with a unique custom data field to control them. The only text in the custom data field of the cockpit should be the space arm name.  The space arm name does have to follow a convention.  The script checks each cockpit for if it contains "spacearm" in the custom data field.  However, the custom data field must also have further text such as a number or specific name for the space arm.  This allows the script to tell the difference between multiple space arms that are visible by the programmable block.  The text in the cockpit's custom data field will be added to any block that is associated with this space arm.
</p> 

Example 1:  
> spacearm 3  

Example 2:  
> spacearm gun  

### Configuring Pistons

<p align="justify">
The pistons must contain the same text in their custom data field as the cockpit.  Pistons also need to contain further inputs to let the script know which direction of movement it controls.  The custom data field must contain the text "vertical", "lateral", or "longitudinal" for the piston to move in the correct direction.  If the piston is found to be moving in the opposite direction than desired simply add "-1" to the custom data field and the script will move the piston in the other direction.
</p>

Example 1:  
> spacearm 3  
> vertical  

Example 2:  
> spacearm 3  
> longitudinal  
> -1  

### Configuring Rotors and Hinges

<p align="justify">
The rotors and hinges must contain the same text in their custom data field as the cockpit.  Rotors and hinges also need to contain further inputs to let the script know which direction of movement it controls.  The custom data field must contain the text "pitch", "yaw", or "roll" for the rotor or hinge to move in the correct direction.  If the rotor or hinge is found to be moving in the opposite direction than desired simply add "-1" to the custom data field and the script will move the rotor or hinge in the other direction.
</p>

Example:  
> spacearm 3  
> pitch  
> -1  

<p align="center">
  <img src="https://github.com/Potateau/Space-Engineers/blob/main/Images/axisreference.jpg">  
</p>
<p align="center">
Axis Naming Convention Image
</p>

### Sensitivity
Enter the sensitivity factor into the run argument of the programmable block.  It takes any number.  The pistons and rotors use the same sensitivity factor.