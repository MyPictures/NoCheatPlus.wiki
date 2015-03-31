Config path: `checks.fight.fastheal`  
Permission (bypass): `nocheatplus.checks.fight.fastheal`  
Exemption: `FIGHT_FASTHEAL`  

This check prevents players from generating healthy faster then possible.

| Option              | Description |
| :------------------ | :---------- |
| interval            |             |
| buffer              |             |

**Notes**
* In Minecraft 1.6 and older a player could faster generate health by spamming movement packets, this was later on changed in MC 1.7.x and higher to generate health based on server ticks instead. However there seem to still be some cases left where players seem to still be able to generate health faster which is the reason why we didnt remove Fastheal from NC+.
* Fastheal has a buffer to prevent false positives by smoothing out lag spikes

**References**  
* Active
* Actions