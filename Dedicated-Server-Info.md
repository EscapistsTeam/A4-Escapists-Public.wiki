# Dedicated Server Info
Useful information for dedicated server owners and admins.

***
## Dedicated Server Config example
```json
{
    "publicAddress": "---.---.---.---",
    "publicPort": 2001,
    "game": {
        "name": "Escapists - Everon",
        "password": "",
        "passwordAdmin": "-----",
        "admins" : [
            "your_PID"
        ],
        "scenarioId": "{D8253A9909511192}Missions/Escapists_Eden.conf",
        "maxPlayers": 12,
        "visible": true,
        "crossPlatform": true,
        "supportedPlatforms": [
            "PLATFORM_PC",
            "PLATFORM_XBL"
        ],
        "gameProperties": {
            "serverMaxViewDistance": 2000,
            "serverMinGrassDistance": 50,
            "networkViewDistance": 1000,
            "disableThirdPerson": false,
            "fastValidation": true,
            "battlEye": true,
            "VONDisableUI": false,
            "VONDisableDirectSpeechUI": false,
            "VONCanTransmitCrossFaction": true,
            "missionHeader": {
                "m_iPlayerCount": 12,
                "m_sOccupyingFaction": "US",
                "m_eAiSkill": 20,
                "m_eHealthType": 2,
                "m_iStartHours": 8,
                "m_fTimeAccelerationDay": 12.0,
                "m_fTimeAccelerationNight": 12.0,
                "m_fDisabledLocationsRatio": 0.35,
                "m_iCivilianPresence": 1,
                "m_sStartingWeather": "RANDOM"
            }
        },
        "mods": [
            {
                "modId": "5F16D7E4A1CBE075",
                "name": "Escapists"
            }
        ]
    },
    "operating": {
        "lobbyPlayerSynchronise": true,
        "disableNavmeshStreaming": []
    }
}
```
Server executable should target JSON file with this config via `-config` startup parameter:  
```bat
ArmaReforgerServer.exe -config myConfigFile.json
```

For additional information about how to host the dedicated server, please take a look at **official game documentation**:
- [Arma Reforger: Server Hosting](https://community.bistudio.com/wiki/Arma_Reforger:Server_Hosting)
- [Arma Reforger: Startup Parameters](https://community.bistudio.com/wiki/Arma_Reforger:Startup_Parameters)

***
## Mission Header parameters
*Take note that enum and bool values should use **numbers** instead of enum titles and true/false:*
```json
"gameProperties": {
  "missionHeader": {
     "m_eAiSkill": 20
     "m_eAiSkill": ROOKIE //wrong, parameter will be not recognized and used by the server
 
     "m_bUseSetupMenu": 0
     "m_bUseSetupMenu": false //wrong, parameter will be not recognized and used by the server
  }
}
```

### m_bUseSetupMenu
- **Description**: When enabled, handovers start menu to the logged-in admin. Bypasses other mission header settings.
- **Supported Values**: 1, 0
- **Default Value**: 1
- **Usage Example**: `"m_bUseSetupMenu": 1`
- **Remarks**: *Transfers start menu to first logged in admin (`#login password` command) to setup the game parameters manually (this action will obviously bypass the mission config parameters entirely except `m_bUseSetupMenu`). Other clients-players will wait until someone logs in as admin and starts the game indefinetely. Disabling this parameter makes game start when first player joins the server, setup/startup menu will be not used at all and Escapists will use parameters from mission header + default values for parameters that's not being set there.*

### m_sOccupyingFaction
- **Description**: The key of the main antagonist faction.
- **Supported Values**: "US", "USSR", "RANDOM"
- **Default Value**: "US"
- **Usage Example**: `"m_sOccupyingFaction": "US"
- **Remarks**: *Could be expanded with compatibility packs, for example Escapists - British Forces introduces 'UK' faction key.*

### m_sPlayerFaction
- **Description**: The key of the player faction.
- **Supported Values**: "US", "USSR", "RANDOM"
- **Default Value**: "USSR"
- **Usage Example**: `"m_sPlayerFaction": "USSR"`
- **Remarks**: *Should not be the same as the occupying faction, should not use `CIV` or `FIA` keys. Also, Friendly Faction Ids parameter should be taken into account too as both factions should be not friendly to each other (so, 'UK' vs 'US' is not gonna work).*

### m_sInsurgentFaction
- **Description**: The key of the insurgent faction.
- **Supported Values**: "FIA", "RANDOM"
- **Default Value**: "FIA"
- **Usage Example**: `"m_sInsurgentFaction": "FIA"`
- **Remarks**: *Only FIA is supported in vanilla Escapists, this is mostly for dependency mods if their authors want to introduce other insurgency factions.*

### m_sCivilianFaction
- **Description**: The key of the civilian faction.
- **Supported Values**: "CIV", "RANDOM"
- **Default Value**: "CIV"
- **Usage Example**: `"m_sCivilianFaction": "CIV"`
- **Remarks**: *Only CIV (vanilla Everon civilians) is supported in vanilla Escapists, this is mostly for dependency mods if their authors want to introduce other civilian factions.*

### m_eAiSkill
- **Description**: The AI skill level.
- **Supported Values**: 10 (newbie), 20 (rookie), 50 (regular), 70 (veteran), 80 (expert)
- **Default Value**: 50
- **Usage Example**: `"m_eAiSkill": 20`
- **Remarks**: *Cylon and None values are not supported, despite being having values in the EAISkill enum. Very likely mostly affects just enemy accuracy not touching their maneuvering and tactical abilities much or at all.*

### m_eHealthType
- **Description**: The player character survivability.
- **Supported Values**: 0 (default), 2 (SlightlyIncreased survivability), 4 (ModeratelyIncreased survivability)
- **Default Value**: 0
- **Usage Example**: `"m_eHealthType": 2`
- **Remarks**: *Makes character more tanky about 5-10% on each level depending on a parameter - increases blood pool, hit zones health, resilience, critical damage bleeding threshold, unconscious regeneration scale, overall regeneration scale.*

### m_sStartingWeather
- **Description**: The starting weather condition.
- **Supported Values**: "Clear", "Cloudy", "Overcast", "Rainy", "Random"
- **Default Value**: "Clear"
- **Usage Example**: `"m_sStartingWeather": "RANDOM"`

### m_iStartHours
- **Description**: The starting time of day in hours.
- **Supported Values**: 0 to 24
- **Default Value**: 8
- **Usage Example**: `"m_iStartHours": 8`

### m_fTimeAccelerationDay
- **Description**: Daytime acceleration factor.
- **Supported Values**: 0.1 to 12.0
- **Default Value**: 1.0
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fTimeAccelerationDay": 10.0`

### m_fTimeAccelerationNight
- **Description**: Nighttime acceleration factor.
- **Supported Values**: 0.1 to 12.0
- **Default Value**: 1.0
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fTimeAccelerationNight": 10.0`

### m_fDisabledLocationsRatio
- **Description**: The ratio of **disabled (removed)** locations in the run.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.3
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fDisabledLocationsRatio": 0.35`
- **Remarks**: *At this moment location randomizator works this way - initially all locations are enabled, but then randomizer kicks in and disables (removes) random locations according to this ratio before the run starts. So, bigger the parameter - more locations will be disabled in the run. Cities, start areas and patrol locations will be ignored.*

### m_iCivilianPresence
- **Description**: Civilian presence - will civilians be present in the cities.
- **Supported Values**: 0 to 1
- **Default Value**: 1
- **Usage Example**: `"m_iCivilianPresence": 1`

### m_iInsurgency
- **Description**: The insurgent faction presence and relations.
- **Supported Values**: Disabled = 0, HostileToOccupants = 1, HostileToEscapees = 2, HostileToEveryone = 3, UseDefaultFactionSettings = 4
- **Default Value**: 4
- **Usage Example**: `"m_iInsurgency": 3`
- **Remarks**: *Default setting uses faction config values (i.e. `US_Escapists.conf` `ESCT_Faction` Friendly Faction Ids parameter values) not touching faction relations at all.*

### m_iAmbientEventsFrequency
- **Description**: The frequency of ambient events in seconds per tick.
- **Supported Values**: -1 to 240
- **Default Value**: 45
- **Usage Example**: `"m_iAmbientEventsFrequency": 60`
- **Remarks**: *Ambient events are various small encounter/non-support type small self-contained events (vehicle patrols and ambient helicopters flyby). Essentially this parameter is a tick interval - how often "coin" flips. The ambient event chance is cumulative, so the algorhitm "flips the coin" until event will be executed. So, the higher the value, the more interval between ticks will be and the rarer events will occur. Contacting your HQ by radio and successfully complpeting the Defend the Radio task increases event frequency (lowers the tick value) twice unless value is really-really small.*

### m_fStaticLocationChance
- **Description**: The chance of static locations being **present** in the run.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.35
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fStaticLocationChance": 0.8`
- **Remarks**: Static locations (for now - radio stations, hospitals in the buildings, for example - control towers in Everon and Arland airbases) use different randomizer not tied to dynamic locations, so it's a separate chance for them to appear in the run. 

### m_fItemSpawnChance
- **Description**: The chance of items spawning on storages and horizontal surfaces.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.45
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fItemSpawnChance": 0.5`

### m_fCharacterSpawnChance
- **Description**: The chance of characters spawning on character spawn points.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.35
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fCharacterSpawnChance": 0.7`

### m_fMapItemChance
- **Description**: The chance of map items being present in enemy character loadouts.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.3
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fMapItemChance": 0.6`

### m_fCarAlarmChance
- **Description**: The chance of ambient cars having armed car alarms.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.4
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fCarAlarmChance": 0.4`
- **Remarks**: *Car alarm being activated have static chance to attract enemy patrol or light vehicle to investigate the area.*

### m_fVehicleSpawnChance
- **Description**: The chance of vehicles spawning on vehicle spawn points.
- **Supported Values**: 0.1 to 1
- **Default Value**: 0.35
- **Precision**: 2 decimal places
- **Usage Example**: `"m_fVehicleSpawnChance": 0.9`
- **Remarks**: *This only works for vehicle spawn points on locations, ambient vehicle spawn points use slightly modified vanilla/BI system.*

### m_eStartType
- **Description**: Starting player conditions.
- **Supported Values**: 0 (Random), 2 (Hideout), 4 (Prison), Helicrash (8)
- **Default Value**: 0
- **Usage Example**: `"m_eStartType": 4`

### m_bRandomStartingTime
- **Description**: When enabled, randomizes the start time.
- **Supported Values**: 1, 0
- **Default Value**: 0
- **Usage Example**: `"m_bRandomStartingTime": 1`
- **Remarks**: *Bypasses `m_iStartHours` if enabled.*

### m_bUseWithstand
- **Description**: When enabled, players have the ability to withstand death by using epinephrine on themselves.
- **Supported Values**: 1, 0
- **Default Value**: 0
- **Usage Example**: `"m_bUseWithstand": 1`
- **Remarks**: *When enabled, allows epinephrine usage on yourself while laying unconscious. If disabled, players could regain consciousness by either refilling their resilience and/or blood levels (so their wounds treated) or epinephrine usage by their teammates.*

### m_bNotHideLocationMarkers
- **Description**: When enabled, location types are shown on the map from the beginning instead of question mark icons.
- **Supported Values**: 1, 0
- **Default Value**: 0
- **Usage Example**: `"m_bNotHideLocationMarkers": 1`
- **Remarks**: *When enabled, all location types could be visible on the map from the get-go instead of being hidden behind question mark icon.*

### m_bUseSpectator
- **Description**: When enabled, players will enter spectator mode while laying unconscious.
- **Supported Values**: 1, 0
- **Default Value**: 1
- **Usage Example**: `"m_bUseSpectator": 1`
- **Remarks**: *Players will not enter spectator mode if withstand parameter is enabled and they have epinephrine (old self-revive screen will be used instead).*

### m_bSilentSupports
- **Description**: When enabled, notifications for upcoming enemy supports will be not shown.
- **Supported Values**: 1, 0
- **Default Value**: 0
- **Usage Example**: `"m_bSilentSupports": 1`

### m_iEmptyServerRestartTimeout
- **Description**: Grace period (in seconds) for players to rejoin in-progress Escapists session. Otherwise, after running out of time, server will be forcibly restarted.
- **Supported Values**: 1 to 10000
- **Default Value**: 900
- **Usage Example**: `"m_iNoPlayersRestartTimeout": 1200`
- **Remarks**: *Variable is being checked as soon as server becomes empty. Repeated check will be disabled as soon as someone joins the server. Disabled in single player and listen server environments (so, works only on dedicated server).*