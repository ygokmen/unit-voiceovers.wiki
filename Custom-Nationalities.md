# Custom Nationality Instructions

**Terms:**
* Nationality: Describes the overall set of sounds for a side or faction. Default nationalities include: "EAST", "GUER", and "WEST"
* Definitions: Describes the array variables set with certain sound class names that will be used by the UVO framework for various actions.

By default, there are 3 nationalities UVO uses for each combative side in Arma: EAST, GUER, and WEST. These are inherited from the SoldierEB, SoldierGB, and SoldierWB classes. Each nationality is basically a sound set of various phrases.

In order for UVO to use phrases correctly, we set up "definitions" for these sound samples. A definition is just an array variable full of sound class names that correspond to the type of action/phrase the variable is named after.

Here is an example of a definition for all of WEST's "ammo low" sounds:

```
UVO_ammoLow_WEST = [
   "UVO_ammoLow01_WEST",
   "UVO_ammoLow02_WEST",
   "UVO_ammoLow03_WEST",
   "UVO_ammoLow04_WEST",
   "UVO_ammoLow05_WEST",
   "UVO_ammoLow06_WEST"
];
```


It is important to note the naming structure of these definitions. All definitions are set up with 3 parts: the "UVO_" prefix, the action/phrase, and the nationality suffix.

In order to create working definitions, the first 2 parts must match up according to the template found [here](https://github.com/the0utsider/unit-voiceovers/blob/experimental/Custom%20Nationality%20Templates/nationality_CUSTOM.sqf), and the nationality suffix can be of your choosing.

The sound class names can be whatever you defined them as in your CfgSounds config. It is important that your nationality suffix matches in the definitions and how you define it via UVO_fnc_createNationality, otherwise it won't work.

# Checklist

If you want to define a custom sound set to use for a specific faction (via a mission), you will need to:
1. Create a CfgSounds config of all the sounds you will use. See the BI wiki for more information on this: [https://community.bistudio.com/wiki/Description.ext#CfgSounds](https://community.bistudio.com/wiki/Description.ext#CfgSounds)
2. Create a nationality definition file using [this template](https://github.com/the0utsider/unit-voiceovers/blob/experimental/Custom%20Nationality%20Templates/nationality_CUSTOM.sqf).
3. Create a [preInit.sqf](https://github.com/the0utsider/unit-voiceovers/blob/experimental/Custom%20Nationality%20Templates/UVO_preInit.sqf) file and add an extended preInit event handler to call that file in your mission's description.ext. [See our template](https://github.com/the0utsider/unit-voiceovers/blob/experimental/Custom%20Nationality%20Templates/description.ext). Don't forget to include your CfgSounds config, too.
4. In your preInit file, use the following functions to create a nationality and set the factions of your choosing to your new nationality.

```
UVO_fnc_createNationality

Parameters:
0: Nationality suffix name <STRING>
1: Path to sound set definition file <STRING>

Example:
['CUSTOM','nationality_CUSTOM.sqf'] call UVO_fnc_createNationality;
```

```
UVO_fnc_setNationality

Parameters:
0: Faction class <STRING>
1: Nationality suffix <STRING>

Example:
['BLU_F','CUSTOM'] call UVO_fnc_setNationality;
```

If you want to see how the functions are used all together, see our test-bed mission [here](https://github.com/the0utsider/unit-voiceovers/tree/experimental/Custom%20Nationality%20Templates/CustomNationalityTest.Stratis).
