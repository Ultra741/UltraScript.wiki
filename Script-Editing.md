This page will teach you how to edit your script.

# Script Commands
To see a list of all script commands you can use, type `@script` in chat while you are on
the plot. You can also find a list of commands below.

- **@script add*** - _Adds a new line to your script._

- **@script remove <index>*** - _Removes a line from your script at a specified index._

- **@script set <index>*** - _Changes a line of your script at a specified index._ Example:

**Old Script:** `1: player.sendmessage[&6Hello there!]`

- **@script set 1**
- **@player.sendhover[&6Hello there!,&aCongrats! You found the secret hover!]**

**New Script:** `1: player.sendhover[&6Hello there!,&aCongrats! You found the secret hover!]`

- **@script insert <index>*** - _Inserts a new line into your script between two other lines._ Example:

**Old Script:** `1: player.sendmessage[&eThis is the first message]`
`2: player.sendmessage[&6This is the second message]`

- **@script insert 2**
- **@wait[100]**

**New Script:** * `1: player.sendmessage[&eThis is the first message]`
* `2: wait[100]`
* `3: player.sendmessage[&6This is the second message]`






