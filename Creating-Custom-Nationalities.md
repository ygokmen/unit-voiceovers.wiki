* [Create Custom Nationality via Config (Mod)](https://github.com/the0utsider/unit-voiceovers/wiki/Creating-Custom-Nationalities#create-custom-nationality-via-config-mod)
* [Create Custom Nationality via Script](https://github.com/the0utsider/unit-voiceovers/wiki/Creating-Custom-Nationalities#create-custom-nationality-via-script)
* [Setting a faction to an already created nationality](https://github.com/the0utsider/unit-voiceovers/wiki/Creating-Custom-Nationalities#setting-a-faction-to-an-already-created-nationality)

# Overview

**Terms:**
* Nationality: Describes the overall set of sounds for a side or faction. Default nationalities include: "EAST", "GUER", and "WEST"
* Definitions: Describes the array variables set with certain sound class names that will be used by the UVO framework for various actions/phrases.

By default, there are 3 "nationalities" UVO has for each combative side in Arma: EAST, GUER, and WEST. These are inherited from the SoldierEB, SoldierGB, and SoldierWB classes respectively. Each nationality is basically a sound set of various phrases.

In order for UVO to use phrases correctly, we set up "definitions" for these sound samples. A definition is just an array full of sound class names that correspond to the type of action/phrase the definition is named after.
The sound class names can be whatever you define them as in your CfgSounds config.

In order to create a nationality, you must either call `UVO_fnc_createNationalityFromConfig` or `UVO_fnc_createNationality` from mission preInit. See more info about these functions below.

```
UVO_fnc_createNationalityFromConfig

Parameters:
0: Valid nationality config <CONFIG>

Return Value:
Nothing

Example:
[configFile >> "UVO_myCustomNationalityConfig"] call UVO_fnc_createNationalityFromConfig
```
```
UVO_fnc_createNationality

Parameters:
0: Nationality name/suffix <STRING>
1: Array of faction class strings <ARRAY>
2: Definitions array <ARRAY>

Return Value:
Nothing

Example:
See Template
```

# Create Custom Nationality via Config (Mod)

If you want to define a custom nationality via config, you will need to:
1. Create a CfgSounds config of all the sounds you will use. See the BI wiki for more information on this: [https://community.bistudio.com/wiki/Description.ext#CfgSounds](https://community.bistudio.com/wiki/Description.ext#CfgSounds)
2. Create a nationality definition config following [this template](https://github.com/the0utsider/unit-voiceovers/blob/master/Custom%20Nationality%20Templates/myCustomNationalityConfig.hpp)
3. Include the custom nationality config in your mod's config.cpp.
4. Add an [Extended PreInit Event Handler](https://github.com/CBATeam/CBA_A3/wiki/Extended-Event-Handlers-(new)) that calls `UVO_fnc_createNationalityFromConfig` to either your mod's config.cpp or your mission's description.ext. [See our template Extended PreInit EH](https://github.com/the0utsider/unit-voiceovers/blob/master/Custom%20Nationality%20Templates/description.ext).

# Create Custom Nationality via Script

If you want to define a custom nationality via script, you will need to:
1. Create a CfgSounds config of all the sounds you will use. See the BI wiki for more information on this: [https://community.bistudio.com/wiki/Description.ext#CfgSounds](https://community.bistudio.com/wiki/Description.ext#CfgSounds)
2. Create a script calling `UVO_fnc_createNationality` following [this template](https://github.com/the0utsider/unit-voiceovers/blob/master/Custom%20Nationality%20Templates/myCustomNationality.sqf). **Please note that the arrays must be in order. If a category of phrases is unused, use an empty array:** `[]`
3. Add an [Extended PreInit Event Handler](https://github.com/CBATeam/CBA_A3/wiki/Extended-Event-Handlers-(new)) that calls your script in your mission's description.ext. [See our template Extended PreInit EH](https://github.com/the0utsider/unit-voiceovers/blob/master/Custom%20Nationality%20Templates/description.ext).

_If you want to see how the functions are used together, see our test-bed mission [here](https://github.com/the0utsider/unit-voiceovers/tree/master/Custom%20Nationality%20Templates/CustomNationalityTest.Stratis)._

# Setting a faction to an already created nationality

In case you want to assign different default nationalities to certain factions, or if a modded faction has incorrect class inheritance, you can use `UVO_fnc_setNationality` to assign a nationality to the faction. This function should be called via XEH preInit. See below for more information on this function.

_Note: In the current implementation, factions can only have 1 custom nationality assigned to them beyond the Default. Any more will not be used._

```
UVO_fnc_setNationality

Parameters:
0: Nationality name (Available Default Options: "EAST","GUER","WEST") <STRING>
1: Array of faction class strings <ARRAY>

Return Value:
Nothing

Example:
['WEST',['BLU_F','IND_F']] call UVO_fnc_setNationality;
```
