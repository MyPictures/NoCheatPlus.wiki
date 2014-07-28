# Checks
The goal about this page is to explain you each and every check in NoCheatPlus.

## Blockbreak
#### Direction
The direction check will force hackers to look at the block they want to break.   
**Known false positives:**  
1. This check could lead to rare false positive if a player is breaking quick breakable blocks while spinning around like crazy. This happens due to limitations in the BukkitAPI

#### Fastbreak
This check enforces realistic block breaking duration's for survival mode.  
**Special:**  
1. Accumulation: By default (can be disabled in config) this check allows players to cheat 2 seconds every 2 minutes to lower false positives on lag spikes.  
**Known false positives:**  
1. Missing block- and tool- info (outdated NC+ or mods) will constantly cause false positives. The compatibility category has a "allowinstantbreak:" config which will basically allow players to instantly break those blocks.  
2. Lag spikes like heavy server load or network issues can lead to false positives if the accumulation buffer has been depleted. Its possible to give players a higher accumulation buffer in the Fastbreak configs if those lag spikes cant be resolved.

#### Frequency
This check prevents players from breaking multiple blocks at the same time.