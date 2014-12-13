This check forces your players to swing their arm before they can do something.


**It's implemented in 4 different variants**:  
Blockbreak _Occurs when a player tries to break a block_  
BlockInteract _Jump in when a player tries to interact with a block (lever, door and more)_  
Blockplace _Gets activated when a player tries to place a block_  
Fight _Here NoSwing watches that all players swing their arm when they hit another player, animal or monster_  

**Note**
* The interact check also covers blockplace cases since the BukkitAPI throws a interact event first and after that a place event

**Relations**  
[Actions](Global#actions)