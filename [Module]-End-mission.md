## Description
The framework has a built in function to end the mission with a custom closing shot and debriefing text. Use this function to end the mission manually via a trigger. The custom end screens and debriefing texts can be defined here: `mission_framework\config\debriefing\CfgDebriefing.hpp`

## File
`mission_framework\root\MF_Mission\end_mission\fn_endMission.sqf`

## Function
`[] call MF_fnc_endMission`

## Argument(s)
```
_this select 0: STRING - Class name of the ending (defined in CfgDebriefing)
_this select 1: BOOLEAN - Is victory
```

## Example(s)
Calling the `MissionSuccess` end screen by a client:<br/>
`["MissionSuccess", true] remoteExec ["MF_fnc_endMission", 2];`<br/>
<br/>
Calling the `MissionFail` end screen on the server:<br/>
`["MissionFail", false] call MF_fnc_endMission;`

## Note(s)
* Use the second method in triggers.