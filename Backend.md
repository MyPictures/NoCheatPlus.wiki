This page explains the core parts of NoCheatPlus, how it works and more.

### Asynchronous


### Violations
To count cheat attempts we use "VL" which stands for violation level in NoCheatPlus and its used 
by Actions and Strings to punish players based on their violation level.

**Notes**  
- Every check has its own violation level and generates it in a different way based on how the check counts (SurvivalFly will reach much higher VLs then BedLeave)
- Depended on your configs the violation will be saved till you restart your server (even if hacker logs out)

**References**  
Actions  
Data Expiration  
Strings  