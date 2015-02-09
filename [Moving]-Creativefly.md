This check limits the flying speed for players that are playing in creative and spectator gamemode.

| Option              | Description |
| :------------------ | :---------- |
| ignoreallowflight   | Usually fly plugins should set that a player is allowed to fly, which then will be recognized by NCP to use creativefly instead of survivalfly for checking. With setting this to true you can force NCP to ignore this property. |
| ignorecreative      | Normally players in creative mode are checked by creativefly by default. Setting this to true will let NCP use survivalfly instead, unless for allow-flight or exemptions. |
| horizontalspeed     | Modifier for the maximally allowed horizontal speed. 100 means "normal" creative mode speed. 200 would be twice the speed. |
| maxheight           | This is a height limit which is counted from above the worlds maximum height (usually resulting in 256 + maxheight). |
| verticalspeed       | Modifier for the maximally allowed vertical speed. 100 means "normal" creative mode speed. 200 would be twice the speed. |

**References**  
* Active
* Actions
* [Movement] Survivalfly