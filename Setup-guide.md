## Introduction
In this short guide you'll learn how to set up the framework and initialise the basic functions.
> __Note:__ It is advised that you use a more advanced text/code editor to edit the files. Some recommendations: [Notepad++](https://notepad-plus-plus.org/downloads/), [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/download). SQF syntax packages are available to these editors which can help you a lot.

> __Note:__ 3den Enhanced is an awesome tool that is recommended for mission editing. You can find it on the [Steam workshop](https://steamcommunity.com/workshop/filedetails/?id=623475643).

## 1. Setting up the mission folder
First of all, you need to set up a mission folder where you store your mission file along with its scripts and other assets. Open the 3den Editor in Arma and select the map you want to use for the mission. Press CTRL+S to save the empty mission which will create the mission folder for you in the following folder: `\Users\YOUR_USER\Documents\Arma 3 - Other Profiles\YOUR_PROFILE\mpmissions\`.

> __Note__: It is advised that you use some sort of naming convention to keep your missions organised. Here's one for example: `CO16_Operation_Name.Altis`, where `CO` means Cooperative mission (you can use `TVT` for team-vs-team missions), `16` is the available player slots and `Operation_Name` is the name of the mission. Don't use space in the mission file, use underscore instead.

Once the folder is created, head over to the Github repository and download the latest release of the framework from [here](https://github.com/Malbryn/MalFramework/releases/latest). Unzip the file and put it in the mission folder, so you should have something like this:

![mission folder](https://i.imgur.com/v3b98xc.png)

### Folder structure
You don't really need to change things in the root of the mission file, except for the CBA settings but we'll cover that later. Here's a graph of the `mission_framework` folder to understand the structure better:

```
mission_framework
   ├───config                - Contains the mission configs
   │   ├───briefing          - Contains the briefing for each side
   │   ├───debriefing        - Contains the possible endings of the mission
   │   ├───gear              - Contains the gear of each side
   │   ├───img               - Contains any image added to the mission (contains the loading screen by default)
   │   ├───intel             - Contains the intel configs
   │   ├───config.cfg        - Configuration file of the framework and its modules
   │   └───description.hpp   - Arma mission config file
   │
   ├───core                  - Contains the modules
   │   └─── ...
```

Everything you need to change is in the `config` folder.

If you need more information about a module and its usage, then you'll find information in the README located in each module in `core`.


## 2. Configuring the essential modules
Now that the mission folder is set-up, it's time to configure the basic settings in the `config` folder.

### `description.hpp`
This file contains some of the more commonly used attributes of `description.ext` which can be located in the mission root.

First of all, you need to put down your [Steam UID](https://steamid.xyz/) where it's defined. The reason why it's required is because how the admin module is set-up. The framework will recognise you as the creator of the mission based on the Steam UID and you will have access to the admin functions during the mission, in case some debugging is needed. The logged-in admin on the server will also have access to these tools.

The next thing you can define here is the usage of [VCOM AI](https://forums.bohemia.net/forums/topic/216611-release-vcom-ai-3-dangerous-ai/) which is built into the framework. If you don't want to use it, then simply comment out the line.

The rest of the attributes should be covered [here](https://community.bistudio.com/wiki/Description.ext) in details.


### `config.cfg`
This contains the configuration of the framework, it has two parts: the first one is the essential mission parameters that need to be configured in every mission, the second half is the optional modules that you can enable/disable according to your needs.

The optional modules and their configuration are covered in the README file of each module located in the `mission_framework\core\` folder, so let's take a look at the MISSION PARAMETERS section now.

 - **Debug mode:** Enabled by default, while it's enabled it'll show `DEBUG` messages in the in-game chat which can help with the development of the mission. Don't forget to disable this before deploying the mission. `INFO`, `WARNING` and `ERROR` messages will show even if this setting is disabled.
 - **TvT:** Enable this setting if you are making team vs. team mission where there are players on two sides. Some modules won't work in TvT mission, some only work in TvT missions, the comments next to each module tells you which game mode they are compatible with.
 - **End conditions:** There are multiple end condition that you can use in your mission which are covered [here.](https://github.com/Malbryn/MalFramework/blob/master/mission_framework/core/end_conditions/README.md)
 - **Respawn:** You can enable/disable the respawn of players. By default the players respawn individually which means after they die, they have to wait for the respawn timer to hit 0. However, you can enable wave respawns: `AUTO` means that every X seconds the dead players will respawn, `MANUAL` means dead players will have to wait until a leadership element (e.g. platoon leader) calls for reinforcements. You can also assign individual respawns tickets which further limits the player by setting a limit on how many times they can die.
 - **View distance:** You can set global view distance for each player and the AI (server view distance). Later on, when you set up the player slots, you'll be able to assign custom view distances to different units (e.g. pilots usually require higher view distance), we'll cover that later.
 - **Time acceleration:** Set how fast the time will go during the mission.
 - **ACE spectator:** By default the framework uses the ACE spectator but if you prefer the vanilla one, set this to false.
 - **AI skills:** This skillset defines the global AI skill for every AI unit (both already spawned AI at mission init and units spawned later on during the mission).


### `CfgDebriefing.hpp`
This file is located in `mission_framework\debriefing\` folder and it holds all the possible mission endings for the mission. There four sections by default:

|**Section**       |**Description**                                    |
|------------------|---------------------------------------------------|
|Coop endings      |Mission endings in cooperative mission type        |
|TvT endings       |Mission endings in team vs. team mission type      |
|Game master ending|Ending for when the admin ends the mission manually|
|Custom ending(s)  |Custom endings added by the mission maker          |

As your next step you should customise the endings that you wish to use in the mission. The default endings are linked to the endings defined in `config.cfg`.

> __Note__: Do not remove any of the default endings as it can break parts of the framework.

Example config and how it shows up in the game:

![](https://i.imgur.com/H3yglGf.jpg)
![](https://i.imgur.com/29iRkTZ.jpg)


## 3. Setting the editor attributes
Most of the settings are already set in the framework, however there are some options that can't be set outside of the editor. You'll have to set these in the editor. These can be found under the **Attributes** tab in 3den.

### General
First thing you need to check in this section is the 'Independends Allegiance' option. If the mission features the GREENFOR side, then set the relation accordingly.

> __Note:__ If the players are on the GREENFOR side in a Coop mission, then you have to use the REDFOR settings in the framework (Briefing module, Gear script etc.).

> __Note:__ The framework has some limitation in TvT missions at the moment where it can handle BLUFOR and REDFOR sides only. So if you are making a TvT mission, then don't add players to the GREENFOR side.

Secondly, make sure the 'Binarize the Scenario File' box is NOT selected.

You don't have to change anything else.

### Environment
You can set the date, the weather and the weather forecast for the mission.

### Multiplayer
You have to change two things here:

First is the **Summary** of the mission. This should be the same as the `overviewText` in `mission_framework\config\description.hpp`. This way the description in the mission selection screen will match with the one on the slotting screen.

The second thing you have to change is the **Respawn** settings. Change it from 'Disabled' to 'Respawn on Custom Position'.
> __Note:__ You have to change this even if the mission has no respawns.

> __Note:__ For more information about how to set up a respawn position, check out the tooltip in-game.

Don't change anything else.

![](https://i.imgur.com/4tc5UA1.jpg)

### Performance
I highly recommend using Dynamic Simulation in your mission. It allows you to disable the simulation of the AI that are outside of the players view distance massively improving the performance.

For more information [check out this link](https://community.bistudio.com/wiki/Arma_3_Dynamic_Simulation).

The garbage collector is configured by the framework so no need to set it here.


## 4. Setting up player slots
Now that the basics are configured the next step is to add the player units and configure them. It is recommended that you use vanilla units (NATO, CSAT etc.) for the player slots because some modded units might not be configured properly.

Remember that the order in which you place down the units is going to be the order in the slotting screen. However, if you are using 3den Enhanced mod, it can rearrange the order.

### Group
Once you are done with the unit layout, it is time to configure the slots. First of all, set the group name by clicking the group icon (blue rectangle or red square above the squad leader).

![group settings](https://i.imgur.com/wZ6ZJrY.jpg)

### Unit
After that's done, you need to configure the individual player slots like shown below.

![unit settings](https://i.imgur.com/LRPTim5.jpg)

1. **Init:** This where you need to place the player init script of the framework. Find more information about the parameters [here](https://github.com/Malbryn/MalFramework/blob/master/mission_framework/core/player/README.md).
> __Note:__ Parameters that are marked as "Optional" can be left out, this way the default value will be used. However, you have to keep the correct order of parameters (e.g. the second parameter is always the unit's role in the gearscript).
> __Note:__ The second parameter is always required and it is the key to the unit's loadout in the gear script. It should be a short abbreviation of the role like: `SL` for squad leaders or `AR` for autoriflemen etc.
2. **Playable:** This checkbox controls if the unit is a player unit.
3. **Role description:** The name of the unit's role on the slotting screen. Use the following format if the unit is the leader of the group: `ROLE_NAME@GROUP_NAME`, for example `Squad Leader@ALPHA`. No need to set the GROUP_NAME for each unit in the group, only for the group leader. This way the group name shows up properly in the slotting screen [like this](https://i.imgur.com/okumQJW.jpg).
4. **Rank:** Optionally you can set the rank of the unit.

This is the basic set up of a unit, no need to set anything else.

### Gear
As the next step, you need to customise the player gear. It is done via the gear script so everything you set in the editor is redundant as the gear script will overwrite the default gear.

Save the mission and go back to the Main Menu where select the ACE Arsenal option.

Create a loadout for the roles you have in the mission (remember the init script in the player units). Export them one-by-one by clicking the **Export** button in the Arsenal. The current gear will be copied to your clipboard.

Paste the loadout in the gear config (`mission_framework\config\gear\`) according to the example in there. The array that you exported won't be formatted so it can be a bit difficult to read but it has the following format:

<details>
  <summary>Expand</summary>

```
[
  // Primary weapon
  ["arifle_SPAR_01_blk_ERCO_Pointer_F","","acc_pointer_IR","optic_ERCO_blk_F",["30Rnd_556x45_Stanag_red",30],[],""],

  // Launcher
  [],

  // Secondary weapon
  ["hgun_P07_khk_Snds_F","muzzle_snds_L","","",["16Rnd_9x21_Mag",17],[],""],

  // Uniform
  ["U_B_CTRG_Soldier_F",[["FirstAidKit",1],["30Rnd_556x45_Stanag_Tracer_Red",2,30],["30Rnd_556x45_Stanag_red",1,30],["SmokeShell",1,1]]],

  // Vest
  ["V_TacVest_oli",[["30Rnd_556x45_Stanag_red",2,30],["16Rnd_9x21_Mag",2,17],["MiniGrenade",2,1],["SmokeShellGreen",1,1],["SmokeShellBlue",1,1],["SmokeShellOrange",1,1],["Chemlight_green",2,1]]],

  // Backpack
  ["B_RadioBag_01_tropic_F"],

  // Helmet
  "H_HelmetB_TI_tna_F",

  // Facewear
  "G_Balaclava_TI_G_tna_F",

  // Binoculars
  ["Rangefinder","","","",[],[],""],

  // Linked items
  ["ItemMap","ItemGPS","ItemRadio","ItemCompass","ItemWatch","NVGogglesB_grn_F"]
]
```

</details>

You can split up your exported gear with line breaks so it's easier to read (and to use randomisation) but it's not necessary.

***

**At this point the basics are configured and you can start working on the mission itself. Remember, if you need more information about the modules, then check out the `README` in the module folder. You can find the modules [here](https://github.com/Malbryn/MalFramework/tree/master/mission_framework/core).**


## 5. Notes
 - **CBA settings:** The framework comes with a default CBA settings file that you can find in the root of the mission folder. However, it covers only a coupe of basic mods (e.g. ACE, TFAR etc.), so you need to include any additional mods here. If you are making a mission for FK using the regular modset, then you can find the current settings (without the whitelist) [here](https://github.com/Malbryn/MalFramework/wiki/CBA-settings). Simply overwrite the basic settings with those values and you should be set.