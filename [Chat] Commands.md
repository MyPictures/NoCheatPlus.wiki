Ideas:  
* I want shortterm to be better explained like in Frequency.md here

This check prevents command spamming and even implements a shortterm check which only monitors in a couple of server ticks.

| Setting           | Description |
| :---------------- | :---------- |
| exclusions        | A list of case sensitive commands to exclude from the commands check. Commands to match complete words, you cant add "/test" to allow "test123", whereas it is possible to use entries like "/region info" to exclude just that sub command. |
| handleaschat      | A list of commands to should be handled by the text check instead. Typically "/me". Matching is the same principle as with exclusions. |
| level             | Set level at which the commands check will throw 1 violation. |
| shortterm _ticks_ | Number of server ticks to count commands for shortterm checking. |
| shortterm _level_ | Level for which to generate an exception. |

**References**
* Active
* Actions
* Text
* Captcha
* Long-term and Short-term