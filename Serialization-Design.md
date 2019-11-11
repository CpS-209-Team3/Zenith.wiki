## User Story

When a player creates a new game, he/she is prompted to enter a name. This creates the a serialized text-file of that game with a filename corresponding to the name the player just entered. This saved text-file can be overwritten at any time during gameplay or after completing a level. 

* Every time the game is saved a separate text file in the format "filename.txt" will be created. This saved text file will be only a single line full of comma separated values created by the File.WriteAllLines method. The general format will be:
   * GameName, LevelNumber, LevelBaseTimer, CurrentScore, PlayerName, StarshipType, StarshipHealth, Damage, CurrentPerks, ShipUpgrades, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration, EnemyShipType, EnemyShipHealth, Damage, Firepattern, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration, ... ProjectileType, Damage, XCoordinate, YCoordinate, XVelocity, YVelocity, XAcceleration, YAcceleration...

* To load a game the user will be able to select a game from a list of text files that will be drawn from the saved text files. If there are no saved games, the list will be empty.

### Relevant Source Code Links:

* Save/Load Methods

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-5588f295723d2f32785895ecbd4b245f

* Unit Tests

https://github.com/CpS-209-Team3/Zenith/commit/6fac781c9a6259852953df00aa79a73dcce12e05#diff-24f25b7424a23b7a6efcacc48b6b61c7


