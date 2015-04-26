### Checks
`nocheatplus.checks` Will be exempted from all checks  
`nocheatplus.checks.<Check category here>` Exempts from all checks of a given check category  
`nocheatplus.checks.<Check category here>.<Check name here>` Exempts group of this check. Example: nocheatplus.checks.moving.creativefly will exempt from creativefly.

#### Blockbreak
`nocheatplus.checks.blockbreak.break.liquid` Is allowed to break water/lava 

#### Client modifications
`nocheatplus.mods.cjb`  
`nocheatplus.mods.cjb.fly`  
`nocheatplus.mods.cjb.radar`  
`nocheatplus.mods.cjb.xray`  

`nocheatplus.mods.rei.cave`  
`nocheatplus.mods.rei.radar`  
`nocheatplus.mods.rei.radar.animal`  
`nocheatplus.mods.rei.radar.player`  
`nocheatplus.mods.rei.radar.mob`  
`nocheatplus.mods.rei.radar.other`  
`nocheatplus.mods.rei.radar.slime`  
`nocheatplus.mods.rei.radar.squid`  

`nocheatplus.mods.smartmoving`  
`nocheatplus.mods.smartmoving.climbing`  
`nocheatplus.mods.smartmoving.crawling`  
`nocheatplus.mods.smartmoving.flying`  
`nocheatplus.mods.smartmoving.jumping`  
`nocheatplus.mods.smartmoving.sliding`  
`nocheatplus.mods.smartmoving.swimming`  

`nocheatplus.mods.zombe`  
`nocheatplus.mods.zombe.cheat`  
`nocheatplus.mods.zombe.fly`  
`nocheatplus.mods.zombe.noclip`  

`nocheatplus.mods.journey`  
`nocheatplus.mods.journey.radar`  
`nocheatplus.mods.journey.cave`  

### Command
`nocheatplus.command.commands` Can view all NC+ commands with _/ncp commands_  
`nocheatplus.command.exempt` Can exempt players from checks with _/ncp exempt_  
`nocheatplus.command.exemptions` Can list all check exemptions of a player with _/ncp exemptions_  
`nocheatplus.command.info` Can view check violations of a player with _/ncp info_  
`nocheatplus.command.inspect` Can retrieve player status data with _/ncp inspect_  
`nocheatplus.command.lag` Can view server lag spikes with _/ncp lag_  
`nocheatplus.command.log` Can access internal debug data with _/ncp log_
`nocheatplus.command.notify` Can toggle on/off in-game cheat notifications (includes permission `nocheatplus.command.notify`) for _/ncp notify_ command)  
`nocheatplus.command.reload` Can reload NC+ to re-read configurations and permissions with _/ncp reload_  
`nocheatplus.command.removeplayer` Can remove a players violation history with _/ncp removeplayer_  
`nocheatplus.command.unexempt` Can unexempt a player from checks with _/ncp unexempt_  
`nocheatplus.command.version` Can view the version information with _/ncp version_  

#### Auxiliary Commands
`nocheatplus.command.allowlogin` Can remove temporary kicked players with _/ncp allowlogin_  
`nocheatplus.command.ban` Can ban players with _/ncp ban_  
`nocheatplus.command.delay` Can delay command execution with _/ncp delay_  
`nocheatplus.command.denylogin` Can temporary kick players with _/ncp denylogin_  
`nocheatplus.command.kick` Can kick players with _/ncp kick_  
`nocheatplus.command.kicklist` Can view all players that have been temp-kicked with _/ncp kicklist_  
`nocheatplus.command.tell` Can send private messages to players using _/ncp tell_  

### Bypass
`nocheatplus.bypass.denylogin` Exempts from login denial

### Miscellaneous and parent permissions

`nocheat.admin` Gives access to all [NoCheatPlus commands](https://github.com/MyPictures/NoCheatPlus/wiki/Commands) including Auxiliary ones  
`nocheatplus.notify` Will receive hack notifications over in-game chat

**Notes**
* By default NoCheatPlus assigns all permissions and gives full rights to players that have been `/op-ed` on your server. If you don't want to give OPs full access to all NoCheatPlus features then take a look in the configuration of your permissions plugin (Example with PermissionsEx: allowOps: false).

**References**
* Client modifications
* Checks
* Commands