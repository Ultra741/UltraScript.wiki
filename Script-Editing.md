This page will teach you how to edit your script.

# Script Commands
To see a list of all script commands you can use, type `@script` in chat while you are on
the plot. You can also find a list of commands below.

- **@script add*** - _Adds a new line to your script._

- **@script remove (index)*** - _Removes a line from your script at a specified index._

- **@script set (index)*** - _Changes a line of your script at a specified index._ Example:

**Old Script:** 
* `player.sendmessage[&6Hello there!]`

**Commands:**
* **@script set 1**
* **@player.sendhover[&6Hello there!,&aCongrats! You found the secret hover!]**

**New Script:** 
* `player.sendhover[&6Hello there!,&aCongrats! You found the secret hover!]`

- **@script insert (index>)*** - _Inserts a new line into your script in between two other lines._ Example:

**Old Script:** 
* `player.sendmessage[&eThis is the first message]`
* `player.sendmessage[&6This is the second message]`

**Commands:**
* **@script insert 2**
* **@wait[100]**

**New Script:** 
* `player.sendmessage[&eThis is the first message]`
* `wait[100]`
* `player.sendmessage[&6This is the second message]`






