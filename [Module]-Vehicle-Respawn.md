## Description
This function is used to set up respawns for vehicles. Place this function into the `init` field of the vehicle.

## File
`mission_framework\root\MF_Logistics\vehicle_respawn\fn_initVehicleRespawn.sqf`

## Function
`[] call MF_fnc_initVehicleRespawn`

## Argument(s)
```
_this select 0: OBJECT - Vehicle to be monitored for respawn
_this select 1: INTEGER - Respawn delay in seconds (default: 5)
_this select 2: CODE - Initialization for vehicle (to call vehicle use: _this)
_this select 3: INTEGER - Respawn Limit. Number of lives a vehicle has (default: -1)
_this select 4: BOOLEAN - Deletes wreck on respawn. Wrecks within 100m of respawn point is automatically deleted, regardless of setting (default: false)
_this select 5: BOOLEAN - Use custom loadout, saves inventory and loads it on respawn (default: true)
_this select 6: BOOLEAN - Custom paintjob. Saves the current paint on the vehicle and applies it on respawn (default: true)
```

## Example(s)
* 30-second respawn delay, 3 respawns with custom inventory and custom paintjob:<br/>
`[this, 30, {}, 3, false, true, true] call MF_fnc_initVehicleRespawn`