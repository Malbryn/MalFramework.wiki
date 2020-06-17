## Description
In some mods (eg. IFA3) you can equip different accessories in the NVG slot but some of them unlock the mine detector side panel. This piece of code disables the mine detector side panel for the players.

## File
`initPlayerLocal.sqf`

## Code
```sqf
player enableInfoPanelComponent ["left", "MineDetectorDisplayComponent", false];
player enableInfoPanelComponent ["right", "MineDetectorDisplayComponent", false];
```