## Preset files

### 1. FK settings

_This preset is based on the FK settings with some exceptions (e.g. ACE BFT is turned on)._

**Link:** [cba_settings.sqf](https://gist.githubusercontent.com/Malbryn/75c99b5194e8778a201a9587949acc35/raw/5585ceaead01a45faf908ee5e7dc9f0ac309d5e4/cba_settings_fk.sqf)
<br/>
_Last update: 2021-02-28_

<br/>

## Custom settings

_Here you can find some custom settings for different mods._

### ACRE 2
```
// ACRE2
force force acre_sys_core_fullDuplex = true;
force force acre_sys_core_ignoreAntennaDirection = true;
force force acre_sys_core_interference = true;
force force acre_sys_core_revealToAI = 1;
force force acre_sys_core_terrainLoss = 1;
force force acre_sys_core_ts3ChannelName = "TaskForceRadio";
force force acre_sys_core_ts3ChannelPassword = "123";
force force acre_sys_signal_signalModel = 2;
```

### Advanced Urban Rappelling
```
// Advanced Urban Rappelling
force force AUR_ADVANCED_RAPPELING_ITEMS_NEEDED = 0;
force force AUR_ADVANCED_RAPPELING_NEW_ACTION = false;
force force AUR_ADVANCED_RAPPELING_NEW_ACTION_TIME = 3;
force force AUR_ADVANCED_RAPPELING_ROPES_HANDLING = 0;
force force AUR_ADVANCED_RAPPELING_VELOCITY = 1;
```

### ASR AI3
```
// ASR AI3
force force asr_ai3_control_onteamswitchleader = true;
force force asr_ai3_danger_AD_INSIDE = 50;
force force asr_ai3_danger_AD_OUTSIDE = 300;
force force asr_ai3_danger_ADVANCED_COVER = true;
force force asr_ai3_danger_ATTACK_TIMER = 30;
force force asr_ai3_danger_AUTO_ATTACK_WITHIN = 150;
force force asr_ai3_danger_COUNTER_ATTACK = false;
force force asr_ai3_danger_debug_findcover = false;
force force asr_ai3_danger_debug_reveal = false;
force force asr_ai3_danger_getinweapons = 0.33;
force force asr_ai3_danger_MAX_DIST_TO_COVER = 50;
force force asr_ai3_danger_NO_COVER_FOR_DANGER_WITHIN = 50;
force force asr_ai3_danger_radiorange = 0;
force force asr_ai3_danger_rrdelaymin = 5;
force force asr_ai3_danger_rrdelayplus = 10;
force force asr_ai3_danger_seekcover = true;
force force asr_ai3_danger_usebuildings = 0.8;
force force asr_ai3_hitreactions_fallDown = true;
force force asr_ai3_hitreactions_STAY_IN_VEH = true;
force force asr_ai3_incognito_incodbg = false;
force force asr_ai3_incognito_incodiff = 0;
force force asr_ai3_incognito_incohint = false;
force force asr_ai3_main_factionskip_str = "['LOP_AFR_Civ','LOP_CHR_Civ','LOP_TAK_Civ']";
force force asr_ai3_rearming_debug_rearm = false;
force force asr_ai3_rearming_rearm = 100;
force force asr_ai3_rearming_rearm_fak = 1;
force force asr_ai3_rearming_rearm_mags = 1;
force force asr_ai3_skills_debug_setcamo = false;
force force asr_ai3_skills_debug_setskill = false;
force force asr_ai3_skills_packNVG = true;
force force asr_ai3_skills_setskills = true;
force force asr_ai3_skills_teamsuperai = true;
```

### DUI - Squad Radar
```
// DUI - Squad Radar - Indicators
force force diwako_dui_indicators_range = 20;

// DUI - Squad Radar - Radar
force force diwako_dui_compassRange = 35;
force force diwako_dui_enable_occlusion = true;
force force diwako_dui_radar_occlusion_fade_time = 10;
force force diwako_dui_radar_sortType = "custom";
force force diwako_dui_radar_sqlFirst = true;
force force diwako_dui_enable_compass_dir = 1;

// DUI - Squad Radar - Nametags
force force diwako_dui_nametags_deadRenderDistance = 3;
force force diwako_dui_nametags_enableOcclusion = true;
force force diwako_dui_nametags_fadeInTime = 0.05;
force force diwako_dui_nametags_fadeOutTime = 0.5;
force force diwako_dui_nametags_renderDistance = 20;
force force diwako_dui_nametags_showUnconAsDead = true;
force force diwako_dui_nametags_useSideIsFriendly = false;
```

### Enhanced Movement Rework
```
// Enhanced Movement Rework
force force emr_main_allowMidairClimbing = true;
force force emr_main_blacklistStr = "";
force force emr_main_climbingEnabled = true;
force force emr_main_climbOnDuty = 3.4;
force force emr_main_climbOverDuty = 3;
force force emr_main_dropDuty = 0.7;
force force emr_main_enableWalkableSurface = true;
force force emr_main_enableWeightCheck = true;
force force emr_main_jumpDuty = 1;
force force emr_main_jumpingEnabled = true;
force force emr_main_jumpingLoadCoefficient = 1;
force force emr_main_jumpVelocity = 3.4;
force force emr_main_maxClimbHeight = 2.6;
force force emr_main_maxDropHeight = 5;
force force emr_main_maxWeightClimb1 = 100;
force force emr_main_maxWeightClimb2 = 85;
force force emr_main_maxWeightClimb3 = 60;
force force emr_main_maxWeightJump = 100;
force force emr_main_preventHighVaulting = false;
force force emr_main_staminaCoefficient = 1;
force force emr_main_whitelistStr = "";
```

### GRAD Trenches
```
// GRAD Trenches
force force grad_trenches_functions_bigEnvelopeDigTime = 40;
force force grad_trenches_functions_buildFatigueFactor = 1;
force force grad_trenches_functions_giantEnvelopeDigTime = 90;
force force grad_trenches_functions_LongEnvelopeDigTime = 100;
force force grad_trenches_functions_shortEnvelopeDigTime = 20;
force force grad_trenches_functions_smallEnvelopeDigTime = 30;
force force grad_trenches_functions_stopBuildingAtFatigueMax = false;
force force grad_trenches_functions_vehicleEnvelopeDigTime = 120;
```

### LAMBS Danger
```
// LAMBS Danger
force force lambs_danger_combatShareRange = 200;
force force lambs_danger_CQB_formations_COLUMN = false;
force force lambs_danger_CQB_formations_DIAMOND = true;
force force lambs_danger_CQB_formations_ECH LEFT = false;
force force lambs_danger_CQB_formations_ECH RIGHT = false;
force force lambs_danger_CQB_formations_FILE = true;
force force lambs_danger_CQB_formations_LINE = false;
force force lambs_danger_CQB_formations_STAG COLUMN = false;
force force lambs_danger_CQB_formations_VEE = false;
force force lambs_danger_CQB_formations_WEDGE = false;
force force lambs_danger_CQB_range = 100;
force force lambs_danger_debug_Drawing = false;
force force lambs_danger_debug_FSM = false;
force force lambs_danger_debug_FSM_civ = false;
force force lambs_danger_debug_functions = false;
force force lambs_danger_disableAIAutonomousManoeuvres = false;
force force lambs_danger_disableAICallouts = false;
force force lambs_danger_disableAIDeployStaticWeapons = false;
force force lambs_danger_disableAIFindStaticWeapons = false;
force force lambs_danger_disableAIFleeing = false;
force force lambs_danger_disableAIGestures = false;
force force lambs_danger_disableAIHideFromTanksAndAircraft = true;
force force lambs_danger_disableAIImediateAction = false;
force force lambs_danger_disableAIPlayerGroup = false;
force force lambs_danger_disableAIPlayerGroupReaction = false;
force force lambs_danger_disableAIPlayerGroupSuppression = false;
force force lambs_danger_disableAutonomousFlares = false;
force force lambs_danger_disableAutonomousSmokeGrenades = false;
force force lambs_danger_maxRevealValue = 1;
force force lambs_danger_minFriendlySuppressionDistance = 5;
force force lambs_danger_minSuppression_range = 10;
force force lambs_danger_panic_chance = 1;
force force lambs_danger_radio_backpack = 2000;
force force lambs_danger_radio_disabled = false;
force force lambs_danger_radio_EAST = 400;
force force lambs_danger_radio_GUER = 400;
force force lambs_danger_radio_shout = 50;
force force lambs_danger_radio_WEST = 400;
force force lambs_danger_RenderExpectedDestination = false;

// LAMBS Danger Eventhandlers
force force lambs_eventhandlers_ExplosionEventHandlerEnabled = true;
force force lambs_eventhandlers_ExplosionReactionTime = 9;

// LAMBS Danger WP
force force lambs_wp_autoAddArtillery = false;
```

### LAxemann's Suppress
```
// LAxemann's Suppress
force force L_Suppress_buildup = 2;
force force L_Suppress_enabled = true;
force force L_Suppress_flyByEffects = true;
force force L_Suppress_flyByIntensity = 0.5;
force force L_Suppress_halting = true;
force force L_Suppress_intensity = 0.5;
force force L_Suppress_playerSwabEnabled = false;
force force L_Suppress_recovery = 2;
```

### IFA3 Liberation
```
// IFA3 Liberation
force force ifa3_plane_Script_cba_eng = true;
force force ifa3_plane_Script_cba_fuel = true;
force force ifa3_plane_Script_cba_start = false;
force force ifa3_screams_cba_death = true;
force force ifa3_screams_cba_hit_blue = true;
force force ifa3_screams_cba_hit_green = true;
force force ifa3_screams_cba_hit_red = true;
force force ifa3_tank_Script_cba_ammo = true;
force force ifa3_tank_Script_cba_fire_car = true;
force force ifa3_tank_Script_cba_start = false;
force force ifa3lib_compass_init = false;
force force ifa3lib_damage_cba_kontuzia_gr = true;
force force ifa3lib_damage_cba_kontuzia_ofc = true;
force force ifa3lib_tank_cba_crew_ai = true;
force force ifa3lib_tank_cba_crew_player = true;
force force ifa3lib_tank_cba_engine = true;
force force ifa3lib_tank_cba_fuel = true;
force force ifa3lib_tank_cba_radio = false;
force force ifa3lib_tank_cba_trans = true;
```

### MrSanchez' Headlamp
```
// MrSanchez' Headlamp
force force SAN_Headlamp_Arcade = true;
force force SAN_Headlamp_RenderDistance = 1500;
```

### NIArms
```
// NIArms
force force niarms_accswitch = true;
force force niarms_magSwitch = true;
```

### VET_Unflipping
```
// VET_Unflipping
force force vet_unflipping_require_serviceVehicle = false;
force force vet_unflipping_require_toolkit = false;
force force vet_unflipping_time = 5;
force force vet_unflipping_unit_man_limit = 7;
force force vet_unflipping_unit_mass_limit = 3000;
force force vet_unflipping_vehicle_mass_limit = 100000;
```

### Zeus Enhanced
```
// Zeus Enhanced
force force zen_common_autoAddObjects = false;
force force zen_compat_ace_hideModules = false;
force force zen_editor_parachuteSounds = true;
```