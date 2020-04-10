## Description
This function is used to set up the player's TFAR radios. Place this function into the `init` field of the player unit.

## File
`mission_framework\root\MF_Player\tfar_setup\fn_setRadios.sqf`

## Function
`[] call MF_fnc_setRadios`

## Argument(s)
```
_this select 0: OBJECT - Player unit
_this select 1: INTEGER - Short range radio channel (between 1 and 9) (Optional, default: -1)
_this select 2: INTEGER - Long range radio channel (between 1 and 9) (Optional, default: -1)
```

## Example(s)
Short range channel 3, frequency 130:<br/>
`[this, 3] call MF_fnc_setRadios`
<br/>
<br/>
Short range channel 6, frequency 160 & long range channel 2, frequency 68:<br/>
`[this, 6, 2] call MF_fnc_setRadios`


## Notes
Default channel - frequency table:<br/>
```
[Short range]                        [Long range]
Channel 1  -  Freq. 110              Channel 1  -  Freq. 69
Channel 2  -  Freq. 120              Channel 2  -  Freq. 68
Channel 3  -  Freq. 130              Channel 3  -  Freq. 67
Channel 4  -  Freq. 140              Channel 4  -  Freq. 66
Channel 5  -  Freq. 150              Channel 5  -  Freq. 65
Channel 6  -  Freq. 160              Channel 6  -  Freq. 64
Channel 7  -  Freq. 170              Channel 7  -  Freq. 63
Channel 8  -  Freq. 180              Channel 8  -  Freq. 62
Channel 9  -  Freq. 190              Channel 9  -  Freq. 70
```