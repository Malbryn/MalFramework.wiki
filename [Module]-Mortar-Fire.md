## Description
This module can be used for spawning random mortar / artillery fire inside a trigger area. Usually this module uses two triggers, the first one is triggered by an event and it runs the function. The second one defines the area in which the shells are going to land.

## File
`mission_framework\root\MF_Effects\mortar_fire\fn_mortarFire.sqf`

## Function
`[] spawn MF_fnc_mortarFire`

## Argument(s)
```
_this select 0: STRING - Name of the trigger
_this select 1: SCALAR - Number of the shells dropped
_this select 2: SCALAR - Safe distance from the player
```

## Example(s)
Dropping 6 mortar shells inside the trigger called `mortarTrigger`, minimum distance from players is 50m:<br/>
`[mortarTrigger, 6, 50] spawn MF_fnc_mortarFire`

## Note(s)
* To change the shell type, modify line 30 in `fn_mortarFire.sqf`<br/>
82mm default shell type: `"Sh_82mm_AMOS"`<br/>
155mm artillery shell type: `"ModuleOrdnanceHowitzer_F_Ammo"`