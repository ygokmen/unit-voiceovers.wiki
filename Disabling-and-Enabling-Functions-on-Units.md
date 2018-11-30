**Disabling**

If you wish to disable UVO on a specific unit, use the following function (via `remoteExec` if playing multiplayer). This will remove all the event handlers and variables added to the unit by UVO.

_Note: Using this function will disable the kill confirmation when unit is killed._

```
UVO_fnc_disableUVO

Parameters:
0: Unit to disable UVO on <OBJECT>

Examples:
[_myUnit] remoteExec ["UVO_fnc_disableUVO",_myUnit];

(Using CBA_fnc_addClassEventHandler to disable UVO on all units that inherit the "SoldierGB" class)
["SoldierGB","initPost",{(_this # 0) call UVO_fnc_disableUVO}] call CBA_fnc_addClassEventHandler;
```

**Enabling (after disabling)**

If you wish to re-enable UVO on a specific unit, use the following function (via `remoteExec` if playing multiplayer).
Default nationality options are: "EAST", "GUER", and "WEST" (you may also assign custom nationalities in the 2nd parameter). This will add necessary event handlers and variables to the object to be used by UVO.

_Note: Using this function before using the disable function will cause problems._

See [Creating Custom Nationalities](https://github.com/the0utsider/unit-voiceovers/wiki/Creating-Custom-Nationalities) for more info on nationalities.
```
UVO_fnc_unitInit

Parameters:
0: The spawned unit <OBJECT>
1: Default nationality applied to unit <STRING>

Examples:
[_myUnit,"WEST"] remoteExec ["UVO_fnc_unitInit",_myUnit];
```
