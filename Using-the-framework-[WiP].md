## Introduction
In this short guide you'll learn how to set up the framework and initialise the basic functions.
> __Note:__ It is advised that you use a more advanced text/code editor to edit the files. Some recommendations: [Notepad++](https://notepad-plus-plus.org/downloads/), [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/download). SQF syntax packages are available to these editors which can help you a lot.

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
 - **View distance:** You can set global view distance for each player and the AI (server view distance). Later on, when you set up the player slots, you'll be able to assign custom view distances to different units (e.g. pilots require higher view distance), we'll cover that later.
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


## 3. Setting up player slots

