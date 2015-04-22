This page lists all the config options that apply to the multiple existing features.  

# Active
Just a simple on/off switch for most features.  
**True**: Enables that feature  
**False**: Disables that feature 
 
**Notes**
* Remember that NoCheatPlus will still load up the check on start-up even if its set to false.  
* Disabling a dependency form another check will turn it into a ghost (Wont do anything, like its disabled)  

# Actions
"Actions" is kind off the task scheduler of NoCheatPlus, here you define which actions NC+ should take at a defined violation level.  

## Overview
| Action        | Description  |
| :------------- | :------------|
| **cancel**    | The effects of the action "cancel" depend on the check that it is used for. Usually it means to prevent something from happening, e.g. stop an attack or prevent sending of a chat message.|
| **log**       | Create and show/log a message. Log messages can be customized in how often, when and where they are registered/shown.|
| **cmd**       | Execute a command of Bukkit or another plugin as if it were typed into the server console by an admin. Like logging, these can be customized.|
| **vl>X**      | Is meant to symbolize "violation level at least X". Used to define actions that will be executed only if players reached a certain violation level. Failing a check usually increases their "vl", not failing checks reduces it over time. Violation levels mean different things for different checks, e.g. they may describe moved distance beyond the limit, number of attacks above the attack limit, sent messages beyond the spam limit.|

## Customize
### Cancel
* The "cancel" action is used to prevent something from happening `cancel`

### Log
The "log" action is used to log notifications `log:string:delay:repeat:target`  

`log` Is simply used to let NoCheatPlus know that this is a log action.  


`string` Here you define the message that will be logged over a string (check strings reference).  

`delay` A number declaring how many times that action initially has to be executed before it really leads to logging a message. Use this for situations where it's common to have false positives in checks and you only want the log message to be shown if a player fails the check multiple times within a minute.  

`repeat` A number declaring how many seconds have to pass after a message has been logged before it can be logged again for that player (cooldown). This is needed to prevent "log-spam". Usually a value of 5 seconds is acceptable, for rare events you can use lower values. It is recommended to at least use the value 1 (one second) here.  

`target` Where should the message be logged to? You can use three letters here. The order that you use is not important. "**c**" means logging to **console** "**i**" means logging to **ingame** chat and "**f**" means logging to the log **file**.

Example: `log:bdirection:0:5:if`

### Cmd
The "cmd" action is used for command execution `cmd:string:delay:repeat`  


`cmd` Is simply used to let NoCheatPlus know it is a command action.  

`string` Here you define which string (read strings reference) should be taken to execute as command.  

`delay` A number declaring how many times that action initially has to be executed before it really leads to logging a message. Use this for situations where it's common to have false positives in checks and you only want the log message to be shown if a player fails the check multiple times within a minute.  

`repeat` A number declaring how many seconds have to pass after a message has been logged before it can be logged again for that player (cooldown). This is needed to prevent "log-spam". Usually a value of 5 seconds is acceptable, for rare events you can use lower values. It is recommended to at least use the value 1 (one second) here.  

### Vl>x
The "vl>x" isn't really an action. It limits all actions that are written afterwards to be only executed if the players’ violation level has reached at least the given value. This allows defining layers of actions and handling repeated or severe failing of checks different. For example the spam check will only kick players if they reach a certain violation level (vl).  

**Currently you have to use vl>... with a log action like "vl>50 log:...", otherwise it would not work.**

**Template**  
![Action Explenation](Resources/ActionExplenation.gif)  

**Levels**  
![Action Levels](Resources/ActionLevels.gif)  
Level 1: Will be executed if the violation is under 1000  
Level 2: Will be executed if the violation is in range of 1000-1299  
Level 3: Will be executed if the violation is 1300 and higher  

Once a violation level reaches a **vl>X** limit all actions before that limit will become obsolete and wont be executed till the violation level goes down again. Now NoCheatPlus will execute the actions which are in the current level. Remember that executed commands wont be rolled back, so if you banned someone on level 2 he/she wont get unbanned on level 3 unless you specified it in your actions.

**Notes**  
* For some checks immediate kicking or teleporting of players is not recommended, because it can conflict with the set-back logic or further event-processing, such as with the flying checks - for those we recommend to use the command prefix "ncp delay ", in order to run the actions outside of the event processing.
* Always make sure to **cancel** first before you do something else (for example kick) to avoid exploits with checks not canceling properly
* The ":delay:repeat" part can be omitted from the "log" and "cmd" actions

**References**  
[Strings](Strings)  
[Violations](Backgrounds#violations)