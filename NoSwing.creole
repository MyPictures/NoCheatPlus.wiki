This check forces your players to swing their arm before they can do something.


**It's implemented in 4 different variants**   
`Blockbreak` Occurs when a player tries to break a block  
`BlockInteract` Jumps in when a player tries to interact with a block (lever, door and more)  
`Blockplace` Gets activated when a player tries to place a block  
`Fight` Here NoSwing watches that all players swing their arm when they hit another player, animal or monster  

**Note**
* The interact check also covers blockplace cases since the BukkitAPI throws a interact event first and after that a place event

**Relations**  
[Active](Global#active)  
[Actions](Global#actions)