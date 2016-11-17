Greetings stranger!  
Welcome to the ***In the depths of Zork*** wiki...

# About "In the depths of Zork"
This game is based on Zork, which of course implies that:
* It is an interactive fiction game
* It has got a map of interconnecting rooms / areas
* The user controls a PC that moves within that map
* It has NPCs that interact with your PC

# Scope
This game has been programmed in C++ with a focus on readability and elegance, since performance is not critical in this context.  
The goal is to achieve:
* Const-correctness
* Correct use of references
* Coding style consistency
* Healthy commits
* Simple but well structured C++ code
* Correct use of containers

# Theme
You wake up drooling on the floor of an unfamiliar place. The touch of stone-cold floor tiles and the bad taste in your mouth make you feel sick. As you slowly regain consciousness you try to figure everything out...but nothing comes up and eventually you realize that you aren't even fully aware of who you are. What to do? Where to go? You are decided to find out the answers to all of these questions ringing in your head.

# Map
![Map of the game](https://github.com/azarrias/zork/blob/master/wiki/map.png)

# Gameplay
Since this is an adventure text game, you are prompted to enter commands that will allow you to control the Player Character at your will. Commands are entered in one line and are terminated by a carriage return.
Without any further ado, let's see the commands that can be used during the game (with some examples of what you can't do as well).

## Simple Commands

Command | Abreviation | Description 
------- | ----------- | -----------
HELP    | | Gives you a list of available commands
INFO    | | Prints basic information about the game
ABOUT   | | Same as INFO
QUIT    | Q | Allows you to QUIT the game and go on with your life
RESTART | | Restarts the game
LOAD    | | Same as RESTORE
LOOK    | L | Prints a description of the area
SCORE   | | Prints your current score
TIME    | | Shows how long you have been playing to the game
DIAGNOSE | | Tells you about your wounds, if any
STATUS  | | Same as DIAGNOSE
INVENTORY | I | Shows a list of the objects that you carry

## How to construct more complex commands

For most of the actions in the game, it will be necessary to elaborate commands a little bit more, since actions often involve other game elements, objects, NPCs...
The following table explains this kind of commands with examples.

Command | Example
------- | -------
GO *\<DIRECTION>* | GO NORTHEAST
*\<DIRECTION>* | UP
TAKE *\<OBJECT>* | TAKE KNIFE
GET *\<OBJECT>* | GET KNIFE
PICK UP *\<OBJECT>* | PICK UP KNIFE
EQUIP *\<WEAPON>* | EQUIP AXE
PUT *\<OBJECT>* IN *\<CONTAINER>* | PUT SHIELD IN CHEST
DROP *\<OBJECT>* INTO *\<CONTAINER>* | DROP SHIED INTO CHEST
DROP *\<OBJECT>* | DROP BRICK
ATTACK *\<NPC>* | ATTACK BEHEMOTH
READ *\<OBJECT>* | READ NOTE
MOVE *\<OBJECT>* | MOVE TABLE
DRINK *\<OBJECT>* | DRINK WATER
EAT *\<OBJECT>* | EAT APPLE
OPEN *\<DIRECTION>* DOOR | OPEN NORTH DOOR
CLOSE *\<DIRECTION>* DOOR | CLOSE WEST DOOR
OPEN *\<CLOSED_OBJECT>* | OPEN CHEST
CLOSE *\<OPEN_OBJECT>* | CLOSE CHEST

### Some important notes about these commands:
* \<Direction> can be UP, DOWN, NORTH, SOUTH, NORTHEAST, etc. or in abbreviated form U, D, N, NE, E, SE, S, SW, W, NW
* \<Direction> can also be IN or OUT, but these cannot be abbreviated
* As it can be seen in the table, GO is an optional keyword when specifying directions
* Sometimes it is possible to PICK UP, GET or TAKE an object from a container, if the container is open.
* When there is a DOOR between two ROOMs, it is not mandatory to open it to go from one ROOM to the other one (it is assumed that the player will open it automatically to make the gameplay more agile).
* If a DOOR or CONTAINER is locked, the key to it must be in your inventory in order to open it.