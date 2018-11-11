If you wish to disable UVO on a specific unit, use the following function (via `remoteExec` if playing multiplayer).
```
UVO_fnc_disableUVO

Parameters:
0: Unit to disable UVO on <OBJECT>

Example:
[_myUnit] remoteExec ["UVO_fnc_disableUVO",_myUnit];
----------------------------------------------------------*/
```

If you wish to re-enable UVO on a specific unit, use the following function (via `remoteExec` if playing multiplayer).
Default nationalities are: "EAST", "GUER", and "WEST"

See [Defining Custom Nationalities](https://github.com/the0utsider/unit-voiceovers/wiki/Defining-Custom-Nationalities) for more info on nationalities.
```
UVO_fnc_unitInit

Parameters:
0: The spawned unit <OBJECT>
1: Default nationality applied to unit <STRING>

Examples:
[_myUnit,"WEST"] remoteExec ["UVO_fnc_unitInit",_myUnit];
```
