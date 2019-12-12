## How to use Save and Load

Zenith features two ways to load and save the game.

1. During a game the user can press (S) in order to save the game, and (L) to load the previous save.
2. During the game the user can press (P) in order to pause the game, and from the popup menu, press the
the save button. From the Main menu the user can load the previous save by clicking load game.

Every save file is stored as "Zenith.txt" and whenever a new save file is created the previous save file is overwritten. This means that every time the user loads a game, the game will be based on the most recent save.

## Save file format
PLNM <br>
LVLT <br>
LVL# <br>
SCR <br>
CWVE <br>
ELIW <br>
CHT <br>
TYPE, COL, DSTR, POS, VEL, SIZE, DACC, ANGL, IMGR, IMGI, MASS, TAG, RT, FR, BD, DIR, ACCR, LSRD, LSRS, HP, MXHP, SHKO, SHKT, SHKD, CNON, WRTH <br> ... <br>
TYPE, COL, POS, VEL, SIZE, DSTR, ISPL, DMG, IMGS   <br> ... <br>
TYPE, COL, POS, VEL, SIZE, DSTR <br> ... <br> 

Legend
-------

* PLNM = Player's name <br>
* LVLT = The current time in the level when the player saves (in centiseconds)<br>
* LVL# = The current level of the game<br>
* SCR = The Player's current score<br>
* CWVE = The current wave the Player has to face<br>
* ELIW = The number of enemies left in the wave the player has to defeat in order to progress <br>
* CHT = A boolean that determines whether the player is cheating or not <br>
* TYPE = The type of the object (Player star-ship, enemy star-ship, boss, projectile)<br>
* COL = A true or false variable, depending on whether the object can collide with other objects in the * game <br>
* DSTR = A true or false variable that tells whether the object has been destroyed yet <br>
* POS = A vector that represents the objects' X and Y location <br>
* VEL = A vector representing the objects' X and Y direction and speed <br>
* SIZE = A vector that represents the objects' X and Y dimensions in space <br>
* DACC = Deceleration of the game object. <br>
* ANGL = The angle at which the game object is facing <br>
* IMGR = The degree to which the game image is rotated <br>
* IMGI = The current image index <br>
* MASS = The mass of the game object <br>
* TAG = A general tag identifying and classifying the game object <br>
* RT = The ships reload time<br>
* FR = The ships current rate of fire <br>
* BD = The damage a ship will do to another object if they collide<br>
* DIR = The ship's current direction <br>
* ACCR = The ship's accuracy <br>
* LSRD = The ship's laser damage <br>
* LSRS = The ship's laser speed <br>
* HP = The ship's current health level<br>
* MHP = The ship's max health level<br>
* SHKO = How far the ship shakes back and forth when hit <br>
* SHKT = How many game ticks left until the ship stops shaking <br>
* SHKD = How long the ship will shake when hit <br>
* CNON = All of the stats of the ships laser cannon <br>
* WRTH = How many points are awarded to the player when this ship is destroyed <br>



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

