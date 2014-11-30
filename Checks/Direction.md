The Direction check forces players to look (eye location) at the block they want to break, place or interact with. 
The BukkitAPI throws a interaction event before the place/break event comes, so the Interact_Direction check will pretty much always catch the cheat attempt first. If you wish to only check Direction on placing/breaking then disable the interaction one.

Blockbreak_Direction  
Blockinteract_Direction  
Blockplace_Direction  

**Relations**  
[Active](./Checks/Ressources/ActionExplenation.gif)  
[Actions](#LinkHere)  