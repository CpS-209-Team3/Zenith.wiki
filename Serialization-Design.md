## User Story

When a player creates a new game, he/she is prompted to enter a name. This creates the a serialized text-file of that game with a filename corresponding to the name the player just entered. This saved text-file can be overwritten at any time during gameplay or after completing a level. 

* To load a game the user will be able to choose between two options: new game, and load game. Load game will load the previous save file.

* Every time the game is saved a separate text file in the format "filename.txt" will be created. This saved text file will be in this general format:

GAME <br>
PLYR <br>
LVL# <br>
LVLT <br>
SCR <br>
TYPE, HP, UPGR, PERK, XCOR, YCOR, XVEL, YVEL, XACC, YACC      <br> ... <br>
TYPE, HP, UPGR, PERK, XCOR, YCOR, XVEL, YVEL, XACC, YACC      <br>  ...      <br>
TYPE, HP, UPGR, PERK, XCOR, YCOR, XVEL, YVEL, XACC, YACC    


Legend
-------

GAME = The name of the save file <br>
PLYR = Player's name <br>
LVL# = The current level of the game<br>
LVLT = The current time in the level when the player saves (in centiseconds)<br>
SCR = The Player's current score<br>
TYPE = The type of the object (Player star-ship, enemy star-ship, boss, projectile)<br>
HP = The ship's current health level<br>
UPGR = The object's upgrades (Damage boost, fire pattern, fire rate)<br>
PERK = The object's current perks (Only available for the players ship)<br>
XCOR = The object's current x coordinate (this will always be inside the parameters of the game screen)<br>
YCOR = The object's current y coordinate<br>
XVEL = The object's current velocity in the horizontal direction<br>
YVEL = The object's current velocity in the vertical direction<br>
XACC = The object's current acceleration in the horizontal direction<br>


### Relevant Source Code Links:

* Save/Load Methods

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-5588f295723d2f32785895ecbd4b245f

* Unit Tests

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-24f25b7424a23b7a6efcacc48b6b61c7

* Text file for testing

https://github.com/CpS-209-Team3/Zenith/blob/master/Zenith.Library/Serialization/testfile.txt

