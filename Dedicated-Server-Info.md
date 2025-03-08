# Dedicated Server Info
Useful information for dedicated server owners and admins.

***
## Dedicated Server Config example
Not every parameter here is necessary, but it's the config I use myself:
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
            "battlEye": false,
            "VONDisableUI": false,
            "VONDisableDirectSpeechUI": false,
            "VONCanTransmitCrossFaction": true,
            "missionHeader": {
                "m_iPlayerCount": 12,
                "m_sOccupyingFaction": "US",
                "m_eAiSkill": 20,
                "m_eHealthType": 2,
                "m_iStartHours": 8,
                "m_fTimeAcceleration": 10.0,
                "m_fDisabledLocationsRatio": 0.35,
                "m_fPatrolSpawnChance": 0.8,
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
  ...
  "missionHeader": {
     ...
     "m_eAiSkill": 20 //correct
     "m_eAiSkill": "ROOKIE" //wrong
 
     "m_bUseSetupMenu": 0 //correctn
     "m_bUseSetupMenu": 0 //wrong
  }
}
```

### m_sOccupyingFaction
- **Description**: The key of the occupying faction.
- **Supported Values**: "US", "USSR", "RANDOM"
- **Usage Example**: `"m_sOccupyingFaction": "US"`

