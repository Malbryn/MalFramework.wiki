# 1. Setting up the framework
* Open the 3den Editor and select your map.
* Save the empty scenario under MPMissions. Use the following mission name format: `COXX_Operation_Name` (Coop mission) or `TVTXX_Operation_Name` (TvT mission) where `XX` is the maximum number of players.
* Make sure the "Binarize the Scenario File" box is NOT selected.
* Open your file explorer and find your mission file in `%UserProfile%\Documents\Arma 3 - Other Profiles\your_profile_name\mpmissions` and paste the framework files in there.

![](https://i.imgur.com/8c6P7os.jpg)

# 2. Customising the framework
* To configure the framework, go to `mission_framework\config` folder. You'll find everything that can be configured here.

## description.hpp
* First of all, open the `description.hpp` file. This file is used to set the overall mission attributes or to define global entites that will be available for other scripts. Make sure you set your Steam UID in the second line, this way you'll have access to the admin and debug tools during the mission.<br/>
_(In the framework the logged-in admin and the mission maker are referenced as the Game Masters, they have access to the CBA settings, debug console and the admin menu during the mission.)_

```sqf
// The UID of the mission maker (to access the admin menu and debug console during the mission)
#define UID "76561198066551781"  // Malbryn's UID
```

## config.cfg
* Once you finished editing the description file, open `config.cfg` in `mission_framework\config`. This file configures all the modules that you can use in the framework.
* This file has two sections, the first one is called `MISSION PARAMETERS`. These settings have to be given values and are active all the time. The second part is the `OPTIONAL MODULES` which are not compiled and activated unless you switch them on.
* The optional modules are documented separately (see the side bar 'Modules' section), so the following section is going to explain the Mission parameters.

#### Mission parameters
* `isTvT` - True if the mission is a TvT mission, false if it's a Coop mission. This is needed because some module will be turnt off automatically depending on the mission type.<br/>
_(See the comment next to each module to tell what game mode is supported by the module.)_
* `moduleTimeLimit` - Mission time limit. If the mission is a Coop mission, then the mission will always be a fail once the timer hits 0. However, in TvT missions you can set a favoured side meaning that time is going to "be on their side" and the mission will be a success for that side.
* `modulePlayerCasualties` - Player casualties at any given time. In coop missions use the `playerCasLimit`, in TvTs set the value separately for each side.
* `moduleCivilianCasualties` - Similar to the player casualty but for the civilian side. If any side kills too many civies and reach the limit, that side will lose the mission. Coop and TvT missions are both supported. (Note: the module will count the civilians that are present at mission start, therefore manually spawned civies later in the mission won't be tracked by the module.)
* `moduleRespawnTickets` - This is a TvT module for missions where respawns are available. You can set respawn tickets for both sides; once a side runs out of tickets the mission will end. You can set respawn tickets for one side only by disabling it for the other side.
* `moduleTaskLimit` - This is a Coop module that lets you set a minimum amount of successful tasks that the players have to complete in order to complete the mission. This is useful when there's a "pool" of tasks and not every task has to be completed.
* `moduleExtraction` - Coop end condition which allows the players to extract from the AO. An extraction zone marker has to be set up by the mission maker. The given percent of the players have to inside the zone to end the mission, the outccome depends on the number of completed tasks.
* `respawnTimer` - Respawn timer in seconds.
* `respawnTickets` - This sets the individual respawn tickets and independant from `moduleRespawnTickets` (-1: tickets disabled, 0: respawns disabled).
* `removePlayerCorpses` - If the player's corpse should disappear when the player respawns
* `playerViewDistance` - This sets the players' view distance. This can be overwritten for individual players later on (e.g. for pilots).
* `serverViewDistance` - This will set the server's view distance which will be the AI's view distance.
* `timeAcceleration` - Time acceleration settings which can be between 0.1 and 120.
* `skillSet` - AI sub-skills for every AI present at mission start and spawned later in the mission.

# 3. More customisation
* As you might have noticed, there are other folders in the `config` folder that can be customised. These don't have to be configured at this point of the mission building and you can come back to these settings later.

#### Briefing
* This folder contains two briefing files, one for the BLUFOR side and one for the REDFOR side. This is because the framework was optimised for TvT missions and they support these two sides only. In Coop missions, you can still use the GREENFOR side as the player side, in this case the BLUFOR briefing is going to be default one.
* You don't have to stick to this briefing format, this is only a template.

#### Debriefing
* This file contains all of the possible endings which can be customised, obviously. Also you can add custom ones but do NOT remove the ones already defined here.
* There are two sections in this file, the first half is the Coop endings, the second half is the TvT endings.
* Example settings:

![](https://i.imgur.com/H3yglGf.jpg)
![](https://i.imgur.com/29iRkTZ.jpg)

#### Gear
* Similarly to the Briefing module, the Gear module has two sides too.
* In Coop missions where the players are on the GREENFOR side use the BLUFOR gear script.
* For more information check out the Gear module Wiki page.

#### Img
* This folder contains the loading screen image, by default it's a placeholder image.
* Use an image with a 2:1 ratio to fit it perfectly.

#### Intel
* In this folder you'll find the configuration of the mission intel.
* Check out the Intel module Wiki for more information.

# 4. Editor attributes
* Most of the settings are already set in the framework, however there are some options that can't be set outside of the editor. You'll have to set these in the editor. These can be found under the 'Attributes' tab in 3den.

## General
* First, you need to check in this section is the 'Independends Allegiance' option, if the mission features the GREENFOR side.
* Secondly, make sure the 'Binarize the Scenario File' box is NOT selected.
* You don't have to change anything else.

## Environment
* Set the date and weather of the mission.

## Multiplayer
* You have to change two things: first is the 'Summary' of the mission. This should be the same as the `overviewText` in `mission_framework\config\description.hpp`.
* The second thing you have to change is the Respawn settings. Change it from 'Disabled' to 'Respawn on Custom Position'.<br/>
_(Note 1: you have to change this even if the mission has no respawns.)_<br/>
_(Note 2: for more information about how to set up a respawn position, check out the tooltip in-game.)_
* Don't change anything else.

![](https://i.imgur.com/4tc5UA1.jpg)

## Performance
* I highly recommend using Dynamic Simulation in Coop missions. It allows you to disable the simulation of the AI that are outside of the players view distance.
* For more information [check out this link](https://community.bistudio.com/wiki/Arma_3_Dynamic_Simulation).

# 5. Setting up the player slots
* Place down the player units and set up each of them.
* Make sure you place down the default faction of each side (NATO, CSAT, AAF). This way you can prevent any config issues that could be caused by poorly configured modded units.
* Here's a cheat sheet of the basic settings for a player unit. Check out the Modules/Player section of the Wiki to see how the init functions work.

![](https://i.imgur.com/YISeUYp.jpg)
![](https://i.imgur.com/okumQJW.jpg)

* The next picture shows the basic Group settings.
* Make sure you set the callsign, this will be visible in side chat, in DUI and the BFT will show this value too.
* You can also set the Behavior to `Safe`, this way the players will start with their weapons lowered.

![](https://i.imgur.com/sPNDybn.jpg)

At this point you are ready to start building the mission and customise the rest of the modules (e.g. the gear script).