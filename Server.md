In our VIO-BECTI you have a lot options to setup you mission you've like to play, make it easier or harder, if you have a very good server you can let more units spawn and so on. But before you can set it up this you have to know how to setup a Arma3 server from scratch, these two links will tell you everyting about that.

1. Basic Arma3 server setup required: https://community.bistudio.com/wiki/Arma_3:_Dedicated_Server
2. For a advanced server config you need to have knowledge about this parts: https://community.bistudio.com/wiki/Arma_3:_Server_Config_File

# BECTI Vanilla
The vanilla setup you can use for the other versions too. WW2 and Cold-War have some specific thing more added, but the vanilla parameters are the same.

## PERSIST: Mode
Set the amount of saves you will store on your server, from one single save for ALL VIO-BECTIs (you've better use the reset for new missions) up to store every map and ara in a single save. All saves got stored in the server.vars.armaprofile file locates same as this file: https://community.bistudio.com/wiki/server.armaprofile
- -3 "Reset (1 Save for each mission)"
- -2 "Reset (1 Save for each era VIO-BECTI-Vanilla)"
- -1 "Reset (1 Save for all VIO-BECTIs)"
- 0 "Disabled"
- 1 "Enabled (1 Save for all VIO-BECTIs)"
- 2 "Enabled (1 Save for each era VIO-BECTI-Vanilla)"
- 3 "Enabled (1 Save for each mission)"

default: `CTI_PERSISTANT = 0;`

## PERSIST: Save periode in seconds
Simply sets the periode the save should sheduled (but can be delayed on larger serverload)
- 300 "5min"
- 600 "10 min"
- 900 "15 min"
- 1200 "20 min"
- 1500 "25 min"
- 1800 "30 min"
- 2700 "45 min"
- 3600 "60 min"

default: `CTI_SAVE_PERIODE = 900;`

## PERFORMANCE: Performance check and helpers
On active Persistence, log unit infos to .rpt and maybe disband stuck AI teams
- 0 "Disabled"
- 1 "only Information"
- 2 "Enabled AI disbanding"

default: `CTI_PERFORMANCE_CHECK = 1;`

## Module: VAM (Vehicle Appearance Manager)
This module by UNIT_normal adds a menue what can change the vehicle appearance in the mission (camo, cosmetic items)
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_VAM_MODULE  = 0;`

## Main Camo
Changes the mainly used camo and the starting camo of players.
- 0 "Standard"
- 1 "Jungle (APEX)"
- 4 "both (Main = Standard)"}

default: `CTI_CAMO_ACTIVATION  = 0;`

## INDEPENDENT Town Nation
- 0 "AAF"
- 1 "LDF"

default: `CTI_GUER_TOWNS  = 0;`

## FLAG: Flagtexture of the West-Side";
- 0 "Standard Blue"
- 1 "NATO"
- 2 "CSAT"
- 3 "AAF"
- 4 "CTRG"
- 5 "FIA"
- 6 "US"
- 7 "UK"
- 8 "UNO"
- 9 "LDF"
- 10 "Livonia"

default: `CTI_WEST_FLAG = 0;`

## FLAG: Flagtexture of the East-Side
- see West-Side

default: `CTI_EAST_FLAG  = 0;`

## FLAG: Flagtexture of the Independent-Side
- see West-Side

default: `CTI_GUER_FLAG = 0;`

## UPGRADE: Max Level Gear
Sets the max allowed researchable tech for both sides.
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_GEAR = 10;`

## UPGRADE: Max Level Infantry
Sets the max allowed researchable tech for both sides.
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_INFANTRY = 10;`

## UPGRADE: Max Level Wheeled
- -1 "Disable this units"
- 0 - 9  (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_WHEELED = 10;`

## UPGRADE: Max Level Tracked
- -1 "Disable this units"
- 0 - 9  (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_TRACKED = 10;`

## UPGRADE: Max Level Naval
- -1 "Disable this units"
- 0 - 9  (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_NAVAL = 10;`

## UPGRADE: Max Level Air
- -1 "Disable this units"
- 0 - 9  (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_AIR = 10;`

## UNITS_UPGRADE: Aircraft Basic equipment
Sets the max reseachable tier of unguided rocket and bombs 
- -1 "No basic Rockets/Bombs"
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_VEHICLES_AIR_FFAR = 10;`

## UNITS_UPGRADE: Aircraft AA Missiles
- -1 "No AA Missiles"
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_VEHICLES_AIR_AA = 10;`

## UNITS_UPGRADE: Aircraft advanced AT Missiles
- -1 "No advanced AT Missiles"
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_VEHICLES_AIR_AT = 10;`

## UPGRADE: Max Level Defense
- 0 - 9 (depends on activated stuff, gets adjust to lower)
- 10 "Automatic Maximum"

default: `CTI_ECONOMY_LEVEL_DEFENSE = 10;`

## UPGRADE: Pre researched Factory level
(Barracks,Wheeled,Tracked,Air,Naval,Gear)
- 0 - 9 "start with level x (or max)"

default: `CTI_FACTORY_LEVEL_PRESET = 0;`

## UPGRADE: Pre researched level
(Air FFAR,Air AT,Air AA,Towns,Supply,Defense)
- 0 - 9 "start with level x (or max)"
- 111000
The level presets ar special parameters, in the background only on dedicated servers you can set them more precisely. To do this start with a leading 1 followed for the other 6 digits a values of 1-9. If the first digit isn't a 0 you can ignore the leading 1 to have only 6 digits like the default value.

default: `CTI_ECONOMY_LEVEL_PRESET = 111000;`

## UPGRADE: Max Time needed for upgrades
(concerns higher tier upgrades)
- 300 "300s"
- 400 "400s"
- 500 "500s"
- 600 "600s"
- 700 "700s"
- 800 "800s"
- 900 "900s"
- 1000 "1000s"
- 1100 "1100s"
- 1200 "1200s"

default: `CTI_ECONOMY_UPGRADE_TIMECAP = 600;`

## UPGRADE: Buildtime multiplier
min = base/2 | max = base*20 (times base = Inf:[2s]|Wheeled,Ship:[5s]|Tracked,Air:[10s])
- 1 - 6
- 8
- 10

default: `CTI_ECONOMY_TIME_MULTI = 4;`

## AI: Keep units on JIP
- 0 "No"
- 1 "Yes"

default: `CTI_AI_TEAMS_JIP_PRESERVE = 0;`

## AI: Commander
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_AI_COMMANDER_ENABLED = 1;`

## AI: Team Size (Player)";
- 2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,35,40,45,50,60,70,80,90,100

default: `CTI_AI_PLAYER_TEAMS_GROUPSIZE = 10;`

## AI: Skill (all AI units)";
- 0 "Novice"
- 1 "Rookie"
- 2 "Recruit"
- 3 "Veteran"
- 4 "Expert"

default: `CTI_AI_SKILL_BASE = 2;`

## BASE: Maximum Size (Area)
- 0 - 8

default: `CTI_BASE_AREA_MAX = 4;`

## BASE: Auto Manned Defenses
- 0,5,10,15,20,25,30,35,40,45,50

default: `CTI_BASE_DEFENSES_AUTO_LIMIT = 30;`

## BASE: Auto Defenses Range in m
- 50,100,150,200,250,300,350,400,450,500,600,700,800,900,1000

default: `CTI_BASE_DEFENSES_AUTO_RANGE = 500;`

## BASE: HQ Deploy Cost in Supply
- 500,600,700,800,900,1000,2000,3000,4000,5000,10000

default: `CTI_BASE_HQ_DEPLOY_COST = 1000;`

## BASE: HQ Repairable
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_BASE_HQ_REPAIR = 1;`

## BASE: Structure resell ratio in %
- 0,10,20,30,40,50,60,70,80,90,100

default: `CTI_BASE_STRUCTURE_RESELL_RATIO = 50;`

## BASE: Handle Building destruction
- 0 "delete building"
- 1 "repair building, no penalty"
- 2 "repair building with full prise, if can paied"
- 3 "repair building with half prise, if can paied"

default: `CTI_BASE_BUILDING_DAMAGE_SYSTEM = 0;`

## BASE: FOB Limit
- 0 - 10

default: `CTI_BASE_FOB_MAX = 6;`

## BASE: Start Near towns
- 0 "Disabled"
- 1000 "1 KM"
- 2000 "2 KM"
- 3000 "3 KM"
- 4000 "4 KM"

default: `CTI_BASE_START_TOWN = 2000;`

## BASE: Start-up Placement";
- 100000 "Use Default"
- 1000 "1 KM"
- 2000 "2 KM"
- 4000 "4 KM"
- 6000 "6 KM"
- 8000 "8 KM"
- 10000 "10 KM"

default: `CTI_BASE_STARTUP_PLACEMENT = 6000;`

## BASE: Worker Limit
(Automatical repairs Buildings and Vehicles over time)
- 5,10,15,20,30,40,50

default: `CTI_BASE_WORKERS_LIMIT = 20;`

## INCOME: Delay
- 30 "30 Seconds"
- 45 "45 Seconds"
- 60 "01:00 Minutes"
- 90 "01:30 Minutes"
- 120 "02:00 Minutes"
- 150 "02:30 Minutes"
- 180 "03:00 Minutes"
- 300 "05:00 Minutes"

default: `CTI_ECONOMY_INCOME_CYCLE = 120;`

## INCOME: Currency
- 0 "Money and Supply"
- 1 "only Money"

default: `CTI_ECONOMY_CURRENCY_SYSTEM = 0;`

## INCOME: Bounty upon entity killed";
- 0 "0% disabled"
- 10,20,...,60 "10%","20%",...,"60%"

default: `CTI_VEHICLES_BOUNTY = 40;`

## INCOME: Starting Funds (East Commander)
- 10000,15000,20000,25000,30000,35000,40000,45000,50000,60000,80000,100000,200000,300000,400000,500000,600000,700000,800000

default: `CTI_ECONOMY_STARTUP_FUNDS_EAST_COMMANDER = 50000;`

## INCOME: Starting Funds (East Players)
- 4000,5000,6000,8000,10000,12500,15000,20000,30000,35000,40000,45000,50000,60000,70000,80000,90000,100000

default: `CTI_ECONOMY_STARTUP_FUNDS_EAST = 20000;`

## INCOME: Starting Supply (East)";
- 3000,5000,7000,9000,10000,20000,25000,50000,75000,110000,130000,150000,170000,200000,300000

default: `CTI_ECONOMY_STARTUP_SUPPLY_EAST = 25000;`

## INCOME: Starting Funds (West Commander)
- 10000,15000,20000,25000,30000,35000,40000,45000,50000,60000,80000,100000,200000,300000,400000,500000,600000,700000,800000

default: `CTI_ECONOMY_STARTUP_FUNDS_WEST_COMMANDER = 50000;`

## INCOME: Starting Funds (West Players)
- 4000,5000,6000,8000,10000,12500,15000,20000,30000,35000,40000,45000,50000,60000,70000,80000,90000,100000

default: `CTI_ECONOMY_STARTUP_FUNDS_WEST = 20000;`

## INCOME: Starting Supply (West)
- 3000,5000,7000,9000,10000,20000,25000,50000,75000,110000,130000,150000,170000,200000,300000

default: `CTI_ECONOMY_STARTUP_SUPPLY_WEST = 25000;`

## INCOME: Towns Occupation
Stops the income of this town as long as its occupied.
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_ECONOMY_TOWNS_OCCUPATION = 0;`

## COST: Weapons and Ammo
- 10,20,40,50,75,100,150,200,250,300,350,400,500

default: `CTI_ECONOMY_PRIZE_WEAPONS = 75;`

## COST: Equipment (Uniforms, Vests, ...)
- 10,20,40,50,75,100,150,200,250,300,350,400,500

default: `CTI_ECONOMY_PRIZE_EQUIPMENT = 50;`

## COST: Infantry
- 50,75,100,150,200,250,300,350,400,500,750,1000,1250,1500,1750,2000

default: `CTI_ECONOMY_PRIZE_INFANTRY = 100;`

## COST: Wheeled
- 200,500,1000,1500,2000,3000,4000,5000,7500,10000

default: `CTI_ECONOMY_PRIZE_WHEELED = 500;`

## COST: Tracked
- 500,1000,1500,2000,3000,4000,5000,7500,10000,12500,15000,17500,20000,25000

default: `CTI_ECONOMY_PRIZE_TRACKED = 5000;`

## COST: Air";
- 1000,2000,3000,4000,5000,7500,10000,12500,15000,17500,20000,30000,40000,50000,60000,70000,80000,100000

default: `CTI_ECONOMY_PRIZE_AIR = 3000;`

## COST: Naval
- 200,500,1000,1500,2000,3000,4000,5000,7500,10000

default: `CTI_ECONOMY_PRIZE_NAVAL = 500;`

## COST: Level Multiplier
- 50,100,200,300,400,500,600,700,800,900,1000 in %

default: `CTI_ECONOMY_LEVEL_MULTI = 400;`

## COST: Research Multiplier
- 50,100,200,300,400,500,600,700,800,900,1000,1500,2000 in %

default: `CTI_ECONOMY_RESEARCH_MULTI = 1000;`

## COST: Additional Price for armed units (adds prize*level)
- 100,200,300,500,1000,1250,1500,1750,2000,3000,5000,7500,10000

default: `CTI_ECONOMY_PRIZE_ARMED = 5000;`

## WEATHER: Inital Time
- -6 "12 AM | 0:00"
- -5 "1 AM | 1:00"
- -4 "2 AM | 2:00"
- -3 "3 AM | 3:00"
- -2 "4 AM | 4:00"
- -1 "5 AM | 5:00"
- 0 "6 AM | 6:00"
- 1 "7 AM | 7:00"
- 2 "8 AM | 8:00"
- 3 "9 AM | 9:00"
- 4 "10 AM | 10:00"
- 5 "11 AM | 11:00"
- 6 "12 PM | 12:00"
- 7 "1 PM | 13:00"
- 8 "2 PM | 14:00"
- 9 "3 PM | 15:00"
- 10 "4 PM | 16:00"
- 11 "5 PM | 17:00"
- 12 "6 PM | 18:00"
- 13 "7 PM | 19:00"
- 14 "8 PM | 20:00"
- 15 "9 PM | 21:00"
- 16 "10 PM | 22:00"
- 17 "11 PM | 23:00"
- 18 "Random"

default: `CTI_WEATHER_INITIAL = -1;`

## WEATHER: Day Duration
- 1,2,3,4,5,6,7,8,9,10,11,12 hours

default: `CTI_WEATHER_FAST = 12;`

## WEATHER: Night Duration
- 1,2,3,4,5,6,7,8,9,10,11,12 hours

default: `CTI_WEATHER_FAST_NIGHT = 1;`

## WEATHER: Simple presets
- 0 "Sunny start, random normal weather"
- 1 "Sunny"
- 2 "normal light weather"
- 3 "complete random"

default: `CTI_WEATHER_CHANGES = 1;`

## ARTILLERY: Setup
- -2 "Disabled"
- -1 "Ballistic Computer"
- 5000,10000,15000,20000,30000,40000,120000 "range in meters (can make units unusable)"

default: `CTI_ARTILLERY_SETUP = 15000;`

## ARTILLERY: Delay between each fire mission
- 0,60,120,180,240,300,600 in seconds

default: `CTI_ARTILLERY_TIMEOUT = 180;`

## GAMEPLAY: Kick Team Stackers
- 0 "Disabled"
- 1-5 "+x Player Advantage"

default: `CTI_GAMEPLAY_TEAMSTACK_DISABLE = 0;`

## GAMEPLAY: Kick Team Swappers
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_GAMEPLAY_TEAMSWAP_DISABLE = 0;`

## GAMEPLAY: Fieldrepair
- 0 "Disabled"
- 1 "Enabled"

default: `CTI_FIELDREPAIR_ENABLED = 0;`


	class SEPERATOR_RESPAWN {
		title = "============ Respawn ============";
		values[] = {0,1};
		texts[] = {"",""};
		default = 0;
	};
	class REVIVE_MODE {
		title = $STR_A3_ReviveMode;
		isGlobal = 1;
		values[] = {0,1};
		texts[] = {$STR_A3_Disabled,$STR_A3_EnabledForAllPlayers};
		default = 0;
		function = "bis_fnc_paramReviveMode";
	};
	class UNCONSCIOUS_STATE_MODE {
		title = $STR_A3_IncapacitationMode;
		isGlobal = 1;
		values[] = {0,1};
		texts[] = {$STR_A3_Basic,$STR_A3_Advanced};
		default = 0;
		function = "bis_fnc_paramReviveUnconsciousStateMode";
	};
	class CTI_RESPAWN_AI {
		title = "RESPAWN: AI Members";
		values[] = {0,1};
		texts[] = {"Disabled","Enabled"};
		default = 1;
	};
	class CTI_RESPAWN_CAMPS_MODE {
		title = "RESPAWN: Camps";
		values[] = {0,1,2,3};
		texts[] = {"Disabled","Classic","Nearby Camps","Occupation Only"};
		default = 1;
	};
	class CTI_RESPAWN_CAMPS_RULE_MODE {
		title = "RESPAWN: Enemy near";
		values[] = {0,1,2};
		texts[] = {"Disabled","West | East","West | East | Resistance"};
		default = 2;
	};
	class CTI_RESPAWN_TIMER {
		title = "RESPAWN: Delay";
		values[] = {15,20,25,30,35,40,45,50,55,60};
		texts[] = {"15 Seconds","20 Seconds","25 Seconds","30 Seconds","35 Seconds","40 Seconds","45 Seconds","50 Seconds","55 Seconds","60 Seconds"};
		default = 20;
	};
	class CTI_RESPAWN_PENALTY {
		title = "RESPAWN: Penalty";
		values[] = {0,1,2,3,4};
		texts[] = {"Disabled","Default Gear","Full Gear Price","1/2 Gear Price","1/4 Gear Price"};
		default = 2;
	};
	class CTI_RESPAWN_FOB_RANGE {
		title = "RESPAWN: Structure Range (FOB/Town camps)";
		values[] = {500,750,1000,1500,2000,2500,3000,4000};
		texts[] = {"0.50 KM","0.75 KM","1 KM","1.5 KM","2 KM","2.5 KM","3 KM","4 KM"};
		default = 1000;
	};
	class CTI_RESPAWN_MOBILE {
		title = "RESPAWN: Mobile";
		values[] = {0,1};
		texts[] = {"Disabled","Enabled"};
		default = 1;
	};
	class CTI_RESPAWN_MOBILE_RANGE {
		title = "RESPAWN: Mobile Range (AI/Medical vehicles)";
		values[] = {50,100,150,200,250,300,350,400,450,500,550,600,650,700,750,800,850,900,950,1000,1500,2000};
		texts[] = {"50m","100m","150m","200m","250m","300m","350m","400m","450m","500m","550m","600m","650m","700m","750m","800m","850m","900m","950m","1000m","1500m","2000m"};
		default = 600;
	};
	class SEPERATOR_TOWNS {
		title = "============ Towns ============";
		values[] = {0,1};
		texts[] = {"",""};
		default = 0;
	};
	class CTI_TOWNS_AMOUNT {
		title = "TOWNS: Amount";
		values[] = {0,1,2,3,4,5,6,7,8,9};
		texts[] = {"Extra Small","Small","Medium","Large","SpecialMode 1 (Full if no setup defined)","SpecialMode 2 (Full if no setup defined)","SpecialMode 3 (Full if no setup defined)","SpecialMode 4 (Full if no setup defined)","Parameter (Full if no param set)","Full"};
		default = 9;
	};
	class CTI_TOWNS_CAMPS_CREATE {
		title = "TOWNS: Camps";
		values[] = {0,1};
		texts[] = {"Disabled","Enabled"};
		default = 1;
	};
	class CTI_TOWNS_CAPTURE_MODE {
		title = "TOWNS: Capture Mode (Camps)";
		values[] = {0,1,2};
		texts[] = {"Classic","Threshold","All Camps are Required"};
		default = 1;
	};
	class CTI_TOWNS_GEAR {
		title = "TOWNS: Equipment Purchase";
		values[] = {0,1,2,3};
		texts[] = {"Disabled","Camps","Depot","Camps and Depot"};
		default = 2;
	};
	class CTI_TOWNS_BUILD_PROTECTION_RANGE {
		title = "TOWNS: Protection Range for Base building";
		values[] = {0,100,250,500,750,1000,1250,1500};
		texts[] = {"0m","100m","250m","500m","750m","1000m","1250m","1500m"};
		default = 0;
	};
	class CTI_TOWNS_ACTIVE_TIME {
		title = "TOWNS: Max Time before town units despawn";
		values[] = {300,600,900,1200,1500,1800};
		texts[] = {"5min","10min","15min","20min","25min","30min"};
		default = 300;
	};
	class CTI_TOWNS_OCCUPATION {
		title = "TOWNS: Occupation";
		values[] = {0,1,2,3,4};
		texts[] = {"Disabled","Light","Medium","Hard","Impossible"};
		default = 3;
	};
	class CTI_TOWNS_RESISTANCE {
		title = "TOWNS: Independent";
		values[] = {0,1,2,3,4};
		texts[] = {"Disabled","Light","Medium","Hard","Impossible"};
		default = 2;
	};
	class CTI_UNITS_TOWN_PURCHASE {
		title = "TOWNS: Purchase Infantry";
		values[] = {0,1};
		texts[] = {"Disabled","Enabled"};
		default = 1;
	};
	class CTI_TOWNS_CAPTURED_DISTANCE {
		title = "TOWNS: Distance of precaptured Towns (applies on Startingmodes with [Border] tag)";
		values[] = {0,1000,2000,3000,4000,5000,6000,7000,8000,9000,10000,12000,15000};
		texts[] = {"0 or if needed, the next town","1000","2000","3000","4000","5000","6000","7000","8000","9000","10000","12000","15000"};
		default = 2000;
	};
	class CTI_TOWNS_STARTING_MODE {
		title = "TOWNS: Starting Mode";
		values[] = {-1,0,1,2,3,4,5,6,7,8,9};
		texts[] = {"pre defined","Resistance","50% East, 50% West", "Nearby Towns", "Random Towns (25% East, 25% West, 50% Res)","Coop at East side [Border]","Coop at East side, rest 50:50 [Border]","Coop at East side, rest 50:50 shuffled [Border]","Coop at West side [Border]","Coop at West side, rest 50:50 [Border]","Coop at West side, rest 50:50 shuffled [Border]"};
		default = 0;
	};
	class CTI_TOWNS_VEHICLES_LOCK {
		title = "TOWNS: Vehicle Lock";
		values[] = {0,1,2,3};
		texts[] = {"Unlocked","Locked (Independent)","Locked (Occupation)","Locked (Independent and Occupation)"};
		default = 0;
	};
	class SEPERATOR_OTHER {
		title = "============ Other ============";
		values[] = {0,1};
		texts[] = {"",""};
		default = 0;
	};
	class CTI_MARKERS_INFANTRY {
		title = "UNITS: Show Map Infantry";
		values[] = {0,1};
		texts[] = {"Disabled","Enabled"};
		default = 0;
	};
	class CTI_UNITS_FATIGUE {
		title = "UNITS: Stamina Systems";
		values[] = {0,1,2,3};
		texts[] = {"Enabled","Disabled Fatigue","+ disable stamina (weapon sway)","+ disabled -AimPrecision- coefficient"};
		default = 0;
	};
	class CTI_VEHICLES_SALVAGE_INDEPENDENT_MAX {
		title = "Units: Independent Salvager Limit";
		values[] = {1,2,3,4,5,6,7,8,9,10};
		texts[] = {"1","2","3","4","5","6","7","8","9","10"};
		default = 2;
	};
	class CTI_VEHICLES_EMPTY_TIMEOUT {
		title = "UNITS: Vehicles Reycling Delay";
		values[] = {60,120,180,240,300,600,1200,1800,2400,3000,3600};
		texts[] = {"1 Minute","2 Minutes","3 Minutes","4 Minutes","5 Minutes","10 Minutes","20 Minutes","30 Minutes","40 Minutes","50 Minutes","1 Hour"};
		default = 1200;
	};
	class CTI_GRAPHICS_TG_MAX {
		title = "VISUAL: Terrain Grid";
		values[] = {10,20,30,50};
		texts[] = {"Far","Medium","Short","Free"};
		default = 20;
	};
	class CTI_GRAPHICS_VD_MAX {
		title = "VISUAL: View Distance";
		values[] = {1000,1500,2000,2500,3000,3500,4000,4500,5000};
		texts[] = {"1 KM","1.5 KM","2 KM","2.5 KM","3 KM","3.5 KM","4 KM","4.5 KM","5 KM"};
		default = 4000;
	};
	class SEPARATOR_LOG {
		title = "=========================== DEBUG ============================";
		values[] = {1};
		texts[] = {""};
		default = 1;
	};
	class CTI_AI_TEAMS_ENABLED {
		title = "AI: Teams (Coop disables AI on player side)";
		values[] = {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15};
		texts[] = {"Disabled", "1 Slot", "2 Slots", "3 Slots", "4 Slots", "5 Slots", "6 Slots", "7 Slots", "8 Slots", "9 Slot", "10 Slots", "11 Slots", "12 Slots", "13 Slots", "14 Slots", "15 Slots"};
		default = 0;
	};
	class CTI_AI_TEAMS_GROUPSIZE {
		title = "AI: Team Size (AI)";
		values[] = {2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,35,40,45,50,60,70,80,90,100};
		texts[] = {"2","4","6","8","10","12","14","16","18","20","22","24","26","28","30","35","40","45","50","60","70","80","90","100"};
		default = 10;
	};
	class CTI_AI_VEHICLE_LOCK {
		title = "AI Vehicles locked?";
		values[] = {0,1};
		texts[] = {"Disabled - needed if you want to transport AI Teams","Enabled (default)"};
		default = 1;
	};
	class CTI_SALVAGE_SPECIAL {
		title = "SPECIAL: Enable Rescue Vehicle as Salvager";
		values[] = {0,1,2};
		texts[] = {"Disabled","Enabled","Enabled with siren"};
		default = 0;
	};
	class CTI_Log_Level {
		title = "LOG: Set level of Logging";
		values[] = {0,1,2,3};
		texts[] = {"Error","Warning","Information","Debug"};
		default = 0;
	};
};
