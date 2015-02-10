This check keeps track of how fast players turned around and ensures it by monitoring moving and other actions like attacking. 
Yawrate will prevent players from attacking for a configurable penalty value (in milliseconds) if it catches a player turning around too much in a short time.

| Option             | Description |
| :----------------- | :---------- |
| rate               | Degrees per second in grad, allowed to turn around without triggering a fighting penalty. |
| penalty _factor_   | How many times should the counted penalties be multiplied? 2.0 is already double. |
| penalty _minimum_  | Set minimal amount of attacking penalty in milliseconds for every violation of Yawrate. |
| penalty _minimum_  | Set maximum amount of attacking penalty in milliseconds for every violation of Yawrate. |
| improbable         | Yawrate will integrate with improbable check if this is set to true. |

**References**
* Active
* Actions
* [Combined] Improbable