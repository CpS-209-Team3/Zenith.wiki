## User Story

When a player creates a new game, he/she is prompted to enter a name. This creates the a serialized text-file of that game with a filename corresponding to the name the player just entered. This saved text-file can be overwritten at any time during gameplay or after completing a level. 

* Every time the game is saved a separate text file in the format "filename.txt" will be created. This saved text file will be in this general format:

GameName   
PlayerName   
LevelNumber   
LevelBaseTimer   
CurrentScore    
StarshipType, StarshipHealth, ShipUpgrades, CurrentPerks, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration     
EnemyShipType, EnemyShipHealth, Damage, Firepattern, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration      <br>  ...      <br>
ProjectileType, Damage, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration     ...     

* To load a game the user will be able to choose between two options: new game, and load game. Load game will load the previous save file.

### Relevant Source Code Links:

* Save/Load Methods

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-5588f295723d2f32785895ecbd4b245f

* Unit Tests

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-24f25b7424a23b7a6efcacc48b6b61c7


