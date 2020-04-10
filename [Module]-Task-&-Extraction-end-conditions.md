## Description
To be able to use the Task and Extraction end conditions, the players' tasks have to added to the `MF_var_tasks` array so the the server can handle it. Use the `MF_fnc_registerTask` function to register a player task on the server.

## File
`mission_framework\root\MF_Mission\end_conditions\fn_registerTask.sqf`

## Function
`call MF_fnc_registerTask`

## Argument(s)
```
_this select 0: STRING - Unique Task ID
```

## Example(s)
Register the task called `task1`:<br/>
`["task1"] call MF_fnc_registerTask`

## Note(s)
The unique task ID is not the variable name of the Create Task module. Use the Task ID field to set the ID.