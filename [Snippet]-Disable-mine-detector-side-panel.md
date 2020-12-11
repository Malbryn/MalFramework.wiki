## Description
In some mods (eg. IFA3) you can equip different accessories in the NVG slot but some of them unlock the mine detector side panel. This piece of code disables the mine detector side panel for the players. Paste the code in the following file.

## File
`mission_framework\core\main\XEH_PostInit.sqf`

## Code
```sqf
player enableInfoPanelComponent ["left", "MineDetectorDisplayComponent", false];
player enableInfoPanelComponent ["right", "MineDetectorDisplayComponent", false];
```