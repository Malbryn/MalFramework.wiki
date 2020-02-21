## Description
In IFA3 you can equip different accessories in the NVG slot but it unlocks certain side panels (e.g. mine detector). This piece of code disables the mine detector side panel for the players.

## Location
`initPlayerLocal.sqf`

## Code
```sqf
player enableInfoPanelComponent ["left", "MineDetectorDisplayComponent", false];
player enableInfoPanelComponent ["right", "MineDetectorDisplayComponent", false];
```