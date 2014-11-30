This page lists all the config options that apply to the most existing checks.  

# Active
Just a simple on/off switch for most checks.
**True**: Enables that check  
**False**: Disables that check  
**Notes**: 
* Remember that NoCheatPlus will still load up the check on start-up even if its set to false.  
* Disabling a dependency for another check will turn it into a ghost (Wont do anything, like its disabled)  

# Actions
"Actions" is kind off the task scheduler of NoCheatPlus, here you define which actions NC+ should take at a defined violation level.  
**cancel**: Cancel basically rolls back that player to his last valid (before cheat was detected) position/activity.  
**cmd**: This executes a command of Bukkit or another plugin as if it were typed into the server console by an admin.
**vl**: With vl you can define at which violation lvl the next coming action should be executed.  
**log**: Here you can log occurrences to different places such as in-game, log file or console.



**Relations**
[Strings](#LinkHere)