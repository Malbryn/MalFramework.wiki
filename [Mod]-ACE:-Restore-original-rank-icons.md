## Description
In the new version of ACE, they changed the rank icons to faction specific ones. This piece of code restores the original rank icons.

## File
`initPlayerLocal.sqf`

## Code
```sqf
["OPF_F", [
     "\A3\Ui_f\data\GUI\Cfg\Ranks\private_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\corporal_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\sergeant_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\lieutenant_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\captain_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\major_gs.paa",
     "\A3\Ui_f\data\GUI\Cfg\Ranks\colonel_gs.paa"
]] call ace_nametags_fnc_setFactionRankIcons;
```

### Note(s)
* Change the first parameter according to this:<br/>
[Wiki](https://community.bistudio.com/wiki/faction)