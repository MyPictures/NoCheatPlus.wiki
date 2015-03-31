Config path: `checks.fight.direction`  
Permission (bypass): `nocheatplus.checks.fight.direction`  
Exemption: `FIGHT_DIRECTION`  

This check forces players to look (eye location) at creatures/players they want to hit.

| Option              | Description |
| :------------------ | :---------- |
| strict              | Extra strict interpretation, makes close combat more difficult. |
| penalty             | How strict should NoCheatPlus be when comparing the players line of view with the his target's location. The value represents (roughly) the amount of 1/100 blocks that the player is allowed to look past the to be attacked entity. 75 (0.75 blocks) seems a good default value. |

**Notes**  
* Disabling this would allow players to fight entities while having their back turned on them.

**References**  
* Active
* Actions