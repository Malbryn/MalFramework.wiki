## Description
This function spawns a plane which does a fly-by and then despawns.

## File
`mission_framework\root\MF_Effects\ambient_flyby\fn_doFlyby.sqf`

## Function
`[] spawn MF_fnc_doFlyby`

## Argument(s)
```
_this select 0: STRING - Classname of the plane
_this select 1: ARRAY - Starting position of the plane (note: 3rd coordinate is the altitude of the plane)
_this select 2: ARRAY - First waypoint position
_this select 3: ARRAY - Second waypoint position
```

## Example(s)
A-10 fly-by coming from the first array of coordinates to the second array of coordinates and then despawning on the third array of coordinates:<br/>
`["B_Plane_CAS_01_dynamicLoadout_F", [7003.45, 4978.28, 100], [7161.55,2043.53,0], [4004.47,2028.71,0]] spawn MF_fnc_doFlyby`

## Note(s)
* Easiest way to call this function is by putting it in the `onActivation` field of a trigger.