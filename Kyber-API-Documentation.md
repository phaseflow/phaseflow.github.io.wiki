# KYBER API

This is the summary of the [Kyber API](https://kyber.gg/) for creating private [Star Wars™](https://www.starwars.com/): [Battlefront II™](https://www.ea.com/ru-ru/games/starwars/battlefront/star-wars-battlefront-2) servers

## Endpoints
### 1. Get a list of servers

Url:<br/>
[`https://kyber.gg/api/servers`](https://kyber.gg/api/servers)

Type:<br/>
`GET`

Parameters:
|Name|Type|Value Type|Value|Default|
|---|---|---|---|---|
|page|query|integer|optional|1|

Response:
``` JS
{
    "page": integer,
    "pageCount": integer,
    "serverCount": integer,
    "servers": Server[]
}
```

Models:<br/>
[Server](#server)


### 2. Connect to server: 

Url:<br/>
[`https://kyber.gg/api/config/play`](https://kyber.gg/api/config/play)

Type:<br/>
`POST`

Parameters:
|Name|Type|Value Type|Value|Default|
|---|---|---|---|---|
|faction |body|integer      |required|0|
|id      |body|string (guid)|required|N\A|
|password|body|string       |required|string.Empty|

Response:<br/>
200 - OK
``` JS
{
    "message": "Success, start your game to join this server!"
}
```

Errors:<br/>
404 - Not Found
``` JSON
{
    "message": "Server not found."
}
```



### 3. Current server:
Url:<br/>
[`https://kyber.gg/api/config`](https://kyber.gg/api/config/play)

Type:<br/> 
`GET`

Response:
``` JSON
{
    "KYBER_MODE": "CLIENT",
    "CLIENT_OPTIONS": {
        "SERVER_IP": "162.243.175.62",
        "SERVER_PROXIED": true,
        "SERVER_ID": "68b26fcd9eec01517773809be815f6b2",
        "SERVER_NAME": "Yawn's home",
        "SERVER_PASSWORD": "",
        "PREFERRED_FACTION": 1
}
```


### 4. HOST
Url:<br/>
[`https://kyber.gg/api/config/host`](https://kyber.gg/api/config/host)

Type:<br/>
`POST`

Parameters:
|Name|Type|Value Type|Value|Default|Description|
|---|---|---|---|---|---|
|autoBalanceTeams|body|boolean|required|true|Team balancer is on/off|
|displayInBrowser|body|boolean|?|true| ??? |
|faction|body|integer|required|0|Server host faction|
|kyberProxy|body|string|required|Closest ping site to host|Ping site|
|map|body|string|required|"S5_1/Levels/MP/Geonosis_01/Geonosis_01"|Server map|
|maxPlayers|body|string|required|40|Server capacity (max players)|
|mode|body|string|required|"HeroesVersusVillains"|Mode|
|name|body|string|required|"myServer"|Name of the server|
|password|body|string|optional|"password"|Server password|

Example:
``` JSON 
{
  "name": "myServer",
  "map": "S5_1/Levels/MP/Geonosis_01/Geonosis_01",
  "mode": "HeroesVersusVillains",
  "maxPlayers": 12,
  "password": "",
  "autoBalanceTeams": true,
  "displayInBrowser": true,
  "faction": 0,
  "kyberProxy" : "207.154.197.74"
}
```

Response:<br/>
200 - OK
``` JSON
{
    "message": "Success, start your game to host this server!",
    "id": "da4973a5ae254603b72b6387cb95a238"
}
```

Errors<br/>
401 - Bad Request
``` JSON
{
    "message": "Bad Request",
    "validations": {
        "body": [{
            "value": "geonosis",
            "property": "instance.map",
            "messages": ["is not one of enum values: S5_1/Levels/MP/Geonosis_01/Geonosis_01,Levels/MP/Naboo_02/Naboo_02,Levels/MP/Kashyyyk_01/Kashyyyk_01,S8/Felucia/Levels/MP/Felucia_01/Felucia_01,S7_2/Levels/Naboo_03/Naboo_03,S6_2/Geonosis_02/Levels/Geonosis_02/Geonosis_02,S3/Levels/Kessel_01/Kessel_01,S9_3/Scarif/Levels/MP/Scarif_02/Scarif_02,Levels/MP/Tatooine_01/Tatooine_01,Levels/MP/Yavin_01/Yavin_01,Levels/MP/Hoth_01/Hoth_01,S2/Levels/CloudCity_01/CloudCity_01,S2_2/Levels/JabbasPalace_01/JabbasPalace_01,Levels/MP/Endor_01/Endor_01,Levels/MP/DeathStar02_01/DeathStar02_01,Levels/MP/Jakku_01/Jakku_01,Levels/MP/Takodana_01/Takodana_01,Levels/MP/StarKiller_01/StarKiller_01,S9_3/Crait/Crait_02,S9/Paintball/Levels/MP/Paintball_01/Paintball_01,S9/Takodana_02/Takodana_02,S9/Jakku_02/Jakku_02,Levels/MP/Kamino_01/Kamino_01,Levels/MP/Naboo_01/Naboo_01,S1/Levels/Crait_01/Crait_01,S7_1/Levels/Kamino_03/Kamino_03,S7/Levels/Kashyyyk_02/Kashyyyk_02,S9_3/Tatooine_02/Tatooine_02,S9_3/Hoth_02/Hoth_02,S9/StarKiller_02/StarKiller_02,S9_3/COOP_NT_MC85/COOP_NT_MC85,S9_3/COOP_NT_FOSD/COOP_NT_FOSD,S2_1/Levels/Endor_02/Endor_02,S8_1/Endor_04/Endor_04,Levels/Space/SB_DroidBattleShip_01/SB_DroidBattleShip_01,Levels/Space/SB_Kamino_01/SB_Kamino_01,Levels/Space/SB_Fondor_01/SB_Fondor_01,Levels/Space/SB_Endor_01/SB_Endor_01,Levels/Space/SB_Resurgent_01/SB_Resurgent_01,S1/Levels/Space/SB_SpaceBear_01/SB_SpaceBear_01"]
        }, {
            "value": "hvv",
            "property": "instance.mode",
            "messages": ["is not one of enum values: HeroesVersusVillains,PlanetaryBattles,Mode1,Mode9,ModeDefend,PlanetaryMissions,Mode5,Blast,Mode3,ModeC,SpaceBattle,Mode7,Mode6"]
        }, {
            "property": "instance.kyberProxy",
            "messages": ["is required"]
        }]
    }
}
```

### 5. Kyber Proxies
Url:<br/>
[`https://kyber.gg/api/proxies`](https://kyber.gg/api/proxies)

Type:<br/>
`GET`

Response<br/>
200 - OK
``` JSON 
[
  {
    "ip": "165.232.149.242",
    "name": "San Francisco",
    "flag": "https://assets.ipstack.com/flags/us.svg"
  },
  {
    "ip": "162.243.175.62",
    "name": "New York",
    "flag": "https://assets.ipstack.com/flags/us.svg"
  },
  {
    "ip": "178.62.116.145",
    "name": "London",
    "flag": "https://assets.ipstack.com/flags/gb.svg"
  },
  {
    "ip": "167.99.178.133",
    "name": "Toronto",
    "flag": "https://assets.ipstack.com/flags/ca.svg"
  },
  {
    "ip": "207.154.197.74",
    "name": "Frankfurt",
    "flag": "https://assets.ipstack.com/flags/de.svg"
  },
  {
    "ip": "188.166.209.46",
    "name": "Singapore",
    "flag": "https://assets.ipstack.com/flags/sg.svg"
  }
]
```

## Models
### Server
Interface:
```
TODO
```
Example:
``` JSON
        {
            "id": "549a2b26e5cae6016206f9962fb8d294",
            "name": "HEROES VS VILLAINS",
            "map": "S9_3/Crait/Crait_02",
            "mode": "HeroesVersusVillains",
            "mods": [
                "IOI - Instant Online Improvements V4 (4.0)",
                "IOI Addon - Heroes Unrestricted (1.0)",
                "IOI Addon - Full Hero Health On Kill (1.0)",
                "IOI Addon - HvsV Target 150 (1.0)",
                "IOI Addon - No Boundaries (1.0)",
                "Unlocked Purple Star Cards for Private Matches (WIP) (1.0)"
            ],
            "users": 3,
            "host": "abcxQKWxDRc2H",
            "maxPlayers": 40,
            "autoBalanceTeams": true,
            "startedAt": 1642492256111,
            "startedAtPretty": "1h ago",
            "requiresPassword": false,
            "region": "BETA",
            "proxy": {
                "flag": "https://assets.ipstack.com/flags/gb.svg",
                "name": "London"
            }
        }
```