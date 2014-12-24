Reach basically limits the distance from player to object to somewhat realistic in Minecraft.

**Implemented in 4 different variants**  
`checks.blockbreak` Check runs after a block has been broken  
`checks.blockinteract` Check runs after interaction with a block/blocks  
`checks.blockplace` Check runs after a block has been placed  
`checks.fight` Check makes sure that reach distance was legal after every interaction with a player/animal/monster  

| Option              | Description        |
| :------------------- | :----------------- |
| survivalflydistance | Maximum attack distance in which the reach check can accumulate to in survivalmode. Statically about 3 or 3.5 applies, with latency and moving 4.5 makes sense. |
| penalty             | Extra attack penalty for close combat, dealt on violations. |
| reduce              | Enable/disable the dynamic max-distance feature: If players hit rather at the limit of distance, the dynamic maximum is reduced, so it is harder to use kill-aura. A player that hits between dynamic max and max distance gets a "silent cancel" without violation level added. |
| reducedistance      | Maximum amount of distance by which the max-distance (survivaldistance) can be reduced. |
| reducestep          | Amount to change the dynamic max-distance per long-distance or short-distance hit. |

**Note**
* `checks.fight.reach` uses a dynamic distance instead of a fix one to ensure false positives stay as low as possible


**Reference  **
* Active
* Actions