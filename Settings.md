Further explanation and examples at the bottom.

## config.json

| config.json settings   | Function |
|-----------|--------------|
| port | Set the local port of the orangebot to listen on. |
| server[] | Configure all servers that the bot will automatically connect to. Every server needs `host`, `port` and `rconpass`. |
| admins[] | Contains the Steam-IDs of every player that is supposed to be an administrator. |
| default_rcon | If you want to add servers that are not configured in `server[]` this rcon password will be used. |
| config_warmup | Sets the config file executed when a match was started. Default is cfg/warmup.cfg |
| config_knife | Sets the config file executed when knife begins. Default is cfg/knife.cfg |
| config_match | Sets the config file executed when a match goes live. Default is cfg/match.cfg |
| config_overtime | Sets the config file executed when OT is enabled. Default is cfg/overtime.cfg |
| recorddemo | Sets the default GOTV recording option. If true, demos will be recorded automatically recorded. If false, can be activated by !record.|
| knifedefault | Sets the knife default setting (true / false). |
| otdefault | Sets overtime default setting (true / false). |
| fullmapdefault | Sets fullmap (all 30 rounds) default setting (true / false). |
| pause_time | Limit the maximum duration for a pause in seconds. Set to 0 to not set any time limit. |
| ready_time | Limit the time both teams have to be ready for match start. Set to 0 to not set any limit. |
| serverType | If your node.js server is running on the same machine as the CS:GO server use `local`, if not use `external`. |

## Examples

### server[]

If you want to connect OrangeBot to multiple servers, the syntax looks like this:

```
"server": [{
                "host": "10.8.0.1",
                "port": 27015,
                "rconpass": "betasoftware"
        },{
                "host": "10.8.0.2",
                "port": 27015,
                "rconpass": "gammasoftware"
                }],
```

### admins[]

With the following example you can add multiple admins:
```
"admins": ["STEAMID64", "STEAMID64", "STEAMID64", "STEAMID64"],
```

### default_rcon

This password is **ONLY** used when connecting OrangeBot manually via logaddress_add. To do that, type the following in your console: 
```
connect YOURSERVER; password YOURPASSWORD; rcon_password YOURRCON; rcon sv_whitelist_address YOURPUBLICIP; rcon logaddress_add YOURPUBLICIP:1337;rcon log on; rcon rcon_password [default_rcon]
```

