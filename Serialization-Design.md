## User Story

When a player creates a new game, he/she is prompted to enter a name. This creates the a serialized text-file of that game with a filename corresponding to the name the player just entered. This saved text-file can be overwritten at any time during gameplay or after completing a level. 

* To load a game the user will be able to choose between two options: new game, and load game. Load game will load the previous save file.

* Every time the game is saved a separate text file in the format "filename.txt" will be created. This saved text file will be in this general format:


PLYR <br>
LVLT <br>
LVL# <br>
SCR <br>
TYPE, COL, POS, VEL, SIZE, DSTR, ISPL, HP, RT, BD, LSRD, ACCR, LSRS   <br> ... <br>
TYPE, COL, POS, VEL, SIZE, DSTR, ISPL, DMG   <br> ... <br>
TYPE, COL, POS, VEL, SIZE, DSTR <br> ... <br> 

Legend
-------

PLYR = Player's name and the name of the save file <br>
LVLT = The current time in the level when the player saves (in centiseconds)<br>
LVL# = The current level of the game<br>
SCR = The Player's current score<br>
TYPE = The type of the object (Player star-ship, enemy star-ship, boss, projectile)<br>
COL = A true or false variable, depending on whether the object can collide with other objects in the game <br>
POS = A vector that represents the objects' X and Y location <br>
VEL = A vector representing the objects' X and Y direction and speed <br>
SIZE = A vector that represents the objects' X and Y dimensions in space <br>
DSTR = A true or false variable that tells whether the object has been destroyed yet <br>
ISPL = A Boolean variable that represents whether the ship belongs to the player <br> 
HP = The ship's current health level<br>
RT = The ships reloadTime<br>
BD = The damage a ship will do to another object if they collide<br>
LSRD = The damage that the ship's lasers inflict<br>
ACCR = The ship's accuracy<br>
LSRS = The speed of the lasers that the ship shoots<br>



### Relevant Source Code Links:

* Save/Load Methods

https://github.com/CpS-209-Team3/Zenith/blob/master/Zenith.Library/Game%20Object%20Model/GameModel.cs

* Unit Tests

https://github.com/CpS-209-Team3/Zenith/blob/master/Zenith.Library/Serialization/SerializationTests.cs

* Text file for testing

https://github.com/CpS-209-Team3/Zenith/blob/master/Zenith.Library/Serialization/testfile.txt

