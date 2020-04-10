## Description
This function is used to set up the player entity. Place this function into the `init` field of the player unit.

## File
`mission_framework\root\MF_Player\init_player\fn_initPlayer.sqf`

## Function
`[] call MF_fnc_initPlayer`

## Argument(s)
```
_this select 0: OBJECT - The player unit
_this select 1: STRING - Role of the unit, see: gear script
_this select 2: INTEGER - Unit traits (Optional):
                             0 - Default, no special ability
                             1 - Squad level leadership (SL, FTL), can deploy Rally Poins
                             2 - Platoon level leadership (PLTHQ, PLTSGT), can call respawns, resupply and tactical withdrawal
_this select 4: STRING - Assigned fireteam colour (Optional, default: white (= "MAIN"))
_this select 5: INTEGER - Unit's view distance (Optional, default: -1 (default value defined in config.sqf))
```

## Example(s)
Player with PLTHQ loadout, Platoon level leadership, in yellow team and 2500m view distance:<br/>
`[this, "PLTHQ", 2, "YELLOW", 2500] call MF_fnc_initPlayer`
<br/>
<br/>
Player with FTL loadout, Squad level leadership and in red team:<br/>
`[this, "FTL", 1, "RED"] call MF_fnc_initPlayer`
<br/>
<br/>
Player with AR loadout, no leadership:<br/>
`[this, "AR"] call MF_fnc_initPlayer`