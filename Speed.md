The speed check limits the amount of interactions a player can do to a block in a given time frame. It was originally invented to prevent spam on blocks like doors which could even crash clients with bad hardware.

| Option    | Description |
| :-------- | :---------- |
| interval  | Interval in ms (milliseconds) at how long the speed check will keep the counted data before starting from 0 again. |
| limit     | Maximal amount of interactions that can be done in that given interval |

**Notes**
* By default the speed check will allow a player to do 60 interactions in 2000 ms (2 seconds)
* Be aware that it is possible to do 20-30 interactions in 2 seconds even without a modified client
* Trying to constantly break grass in a protected area (WorldGuard) can make about 35-45 interactions in 2 seconds

**Reference**
* Active
* Actions