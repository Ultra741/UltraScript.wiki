In this page you can see a list of all actions currently in the game.

# Script Arguments
First things first, some actions require multiple arguments. You have to split arguments using a **;**. For example:
`player.sendhover[&6Hello there!;&aEpic hover text]`.

# Player Actions
Here is a list of all the player actions currently in the game.

* **player.sendmessage[message]** - _Sends the player a message in chat._
       * Supports color codes such as &6 and &l. 

* **player.actionbar[message]** - _Sends the player an actionbar message. You can use color codes such as &6 or &l._

* **player.sendtitle[title;subtitle;duration;fade in length;fade out length]** - _Shows a title to the player. You can use color codes such as &6 or &l. For an empty (sub)title use &r._

* **player.sendhover[message;hover message]** - _Sends the player a message in chat, that displays another message when the player hovers over it. You can use color codes such as &6 or &l._

* **player.launchforward[power]** - _Launches the player forwards._

* **player.launchup[power]** - _Launches the player upwards._

* **player.setworldborder[x;z;radius]** - _Sets the player's worldborder._

* **player.shiftworldborder[new radius;blocks per second]** - _Shifts the player's worldborder at a certain speed._

* **player.removeworldborder[]** - _Removes the player's worldborder. No arguments are required._

* **player.giveeffect[effect;amplifier;duration]** - _Gives a player an effect for example "speed" or "jump boost". Please note that the duration is in ticks and not in seconds (1 second = 20 ticks)._

* **player.removeeffect[effect]** - _Removes one effect from the player._

* **player.cleareffects[]** - _Removes all effects from the player._

* **player.launchprojectile[type;name;speed;inaccuracy]** - _Launches a projectile from the player's location. Please note that the projectile type is the id of the item you would normally put in your code chest. For example "fire_charge", "wither_skeleton_skull", "trident" or "arrow". If you don't want a projectile name, use &r._

* **player.settime[time]** - _Changes the player's time. The "time" argument has to be a number between 0 and 24000. To reset the time back to default, use an argument that isn't a number, for example: "reset" or "text"._

* **player.setfireticks[ticks]** - _Sets how long a player is on fire for. Please note that this is in ticks and not in seconds (1 second = 20 ticks)._

# Script Actions
Here is a list of all the script actions currently in the game.

* **wait[duration]** - _Pauses your script for a specified amount of delay. Please note that the duration is in ticks and not in seconds (1 second = 20 ticks)._


