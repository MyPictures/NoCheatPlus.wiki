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

| Action        | Description  |
| ------------- | :------------|
| **cancel**    | The effects of the action "cancel" depend on the check that it is used for. Usually it means to prevent something from happening, e.g. stop an attack or prevent sending of a chat message.|
| **log**       | Create and show/log a message. Log messages can be customized in how often, when and where they are registered/shown.|
| **cmd**       | Execute a command of Bukkit or another plugin as if it were typed into the server console by an admin. Like logging, these can be customized.|
| **vl>X**      | Is meant to symbolize "violation level at least X". Used to define actions that will be executed only if players reached a certain violation level. Failing a check usually increases their "vl", not failing checks reduces it over time. Violation levels mean different things for different checks, e.g. they may describe moved distance beyond the limit, number of attacks above the attack limit, sent messages beyond the spam limit.|

|**Action**|**Description**|
|**cancel**|The effects of the action "cancel" depend on the check that it is used for. Usually it means to prevent something from happening, e.g. stop an attack or prevent sending of a chat message.|
|**log**|Create and show/log a message. Log messages can be customized in how often, when and where they are registered/shown.|
|**cmd**|Execute a command of Bukkit or another plugin as if it were typed into the server console by an admin. Like logging, these can be customized.|
|**vl>X**|Is meant to symbolize "violation level at least X". Used to define actions that will be executed only if players reached a certain violation level. Failing a check usually increases their "vl", not failing checks reduces it over time. Violation levels mean different things for different checks, e.g. they may describe moved distance beyond the limit, number of attacks above the attack limit, sent messages beyond the spam limit.|

**cancel**: Cancel basically rolls back that player to his last valid (before cheat was detected) position/activity.  
**cmd**: This executes a command of Bukkit or another plugin as if it were typed into the server console by an admin.
**vl**: With vl you can define at which violation lvl the next coming action should be executed.  
**log**: Here you can log occurrences to different places such as in-game, log file or console.



Example:  
    cancel vl>1500 log:flylong:0:5:cif cancel cmd:kickfly    







**Relations**  
[Strings](#LinkHere)