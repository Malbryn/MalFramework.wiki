## Introduction
In this short guide you'll learn how to set up the framework and initialise the basic functions.

## 1. Setting up the mission folder
First of all, you need to set up a mission folder where you store your mission file along with its scripts and other assets. Open the 3den Editor in Arma and select the map you want to use for the mission. Press CTRL+S to save the empty mission which will create the mission folder for you in the following folder: `\Users\YOUR_USER\Documents\Arma 3 - Other Profiles\YOUR_PROFILE\mpmissions`.

> __Note__: It is advised that you use some sort of naming convention to keep your missions organised. Here's one for example: `CO16_Operation_Name.Altis`, where `CO` means Cooperative mission (you can use `TVT` for team-vs-team missions), `16` is the available player slots and `Operation_Name` is the name of the mission. Don't use space in the mission file, use underscore instead.

Once the folder is created, head over to the Github repository and download the latest release of the framework from [here](https://github.com/Malbryn/MalFramework/releases/latest). Unzip the file and put it in the mission folder, so you should have something like this:

![mission folder](https://i.imgur.com/v3b98xc.png)


## 2. Folder structure
You don't really need to change things in the root of the mission file, except for the CBA settings but we'll cover that later. Here's a graph of the `mission_framework` folder to understand the structure better:

```
mission_framework
   ├───config                - Contains the mission configs
   │   ├───briefing          - Contains the briefing for each side
   │   ├───debriefing        - Contains the possible endings of the mission
   │   ├───gear              - Contains the gear of each side
   │   ├───img               - Contains any image added to the mission (contains the loading screen by default)
   │   ├───intel             - Contains the intel configs
   │   ├───config.cfg        - Configuration of the framework and its modules
   │   └───description.hpp   - Arma mission config
   │
   ├───core                  - Contains the modules
   │   └─── ...
```

Everything you need to change is in the `config` folder.

If you need more information about a module and its usage, then you'll find information in the README located in each module in `core`.

## 3. Configuring the essential modules


## 4. Configuring the optional modules