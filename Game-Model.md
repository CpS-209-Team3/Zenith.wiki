![](https://github.com/CpS-209-Team3/Zenith/blob/master/Zenith.Library/ClassDiagram.png)

## ZenithGame
The central class of the Game Model. It holds all the necessities needed to bring all the game components together.

Variables:
* collisionManager: handles the collisions of all GameObjects
* gameTick: the unit of time within the game that has passed
* objects: a list of all GameObjects currently active

Methods:
* Update(): updates all GameObjects, checks for collisions, and increments gameTick

## CollisionManager
Holds the methods used to perform collision detection among all GameObjects. Uses quadtrees to perform recursive optimizations.

Variables:
* didSplit: tells if the current manager's Split() method was called
* objects: a copy of the objects in the game
* quads: references to four other CollisionManagers

Methods:
* CheckForCollisions(): checks for collisions between all the active GameObjects
* Split(): divides the current objects GameObjects list into the four CollisionManagers located in quads

## GameController
Holds the information telling which keys or buttons are currently pressed. It will also allow any keys on the keyboard to be mapped to predefined values.

Variables:
* up: tells if the up arrow is pressed
* down: tells if the down arrow is pressed
* left: tells if the left arrow is pressed
* right: tells if the right arrow is pressed
* a: tells if the a key is pressed
* b: tells if the b key is pressed
* c: tells if the c key is pressed
* d: tells if the d key is pressed

## World
Holds all active Zenith GameObjects and the methods used to manipulate them.

Variables:
* height: the height of the playing field
* objects: a list of active GameObjects
* player: a reference to the current player Ship object
* random: an instance of Random to be used by all active GameObjects
* width: the width of the playing field

Methods:
* AddObject(): adds a new GameObject to the World list
* RemoveObject(): removes a GameObject from the World list

## Spawn Manager
Controls the spawning of enemies, asteroids, and bosses.

Variables:
* difficulty: the difficulty of the game, given as an integer

Methods:
* Spawn(): 

## GameObject
Abstract class for all objects in the game.

Variables:
* dynamic: defines whether the object can be collided with
* position: a Vector defining the offset of the object on the game screen
* size: the size of the object with the width and height (used for collision detection)
* type: the general identifier of the object
* velocity: the velocity of the object, broken into x and y components
* Destroy: whether the object should be destroyed after returning to the main update loop

Methods:
* Loop(): abstract class that holds the logic of a object
* OnCollision(): virtual class in charge of handling collisions with objects
* Update(): adds the velocity to the objects position and calls Loop()

## Ship
An abstract class for all "ships" (which includes the player, enemies, bosses, and asteroids) in Zenith. It is a child of GameObject.

Variables:
* acceleration: the maximum acceleration of a ship
* accuracy: how accurate the ships shooting is
* bodyDamage: damage applied to other objects when they collide with the current Ship
* health: the amount of damage that must be taken before the ship is destroyed
* laserDamage: the amount of damage applied to a laser when it is shot
* laserSpeed: the speed applied to a laser when it is shot
* reloadTime: the amount of game ticks required to pass before the ship can shoot another laser

Methods:
* Shoot(): virtual method that fires a laser in the given direction at the given speed

## Enemy
An abstract class for all enemies in Zenith, including the bosses and asteroids. It is a child of Ship.

Variables:
* damage: the amount of damage that should be taken from this ship's lasers
* player: pointer to the player's Ship object
* pointValue: the amount of points to be added to the player's score when destroyed

## Enemy1
The easiest enemy in the game that will sway back and forth, occasionally vertically downward. It is a child of Enemy.

## Enemy2
The moderate enemy in the game that will sway back and forth, occasionally shooting at the player. It is a child of Enemy.

## Enemy3
The hardest enemy in the game that will follow the player and will constant aim and shoot at him or her. It is a child of Enemy.

## Boss1
This boss will move side to side at the top of the screen and will occasionally aim and shoot at the player. It is a child of Enemy.

## Boss2
This boss will move side to side at the top of the screen and will aim and shoot at the player constantly. It is a child of Enemy.

## Boss3
This boss will move side to side at the top of the screen while charging up a "mega laser" that will be aimed at the player. It is a child of Enemy.

## Boss4
This boss will introduce ramming; it will periodically ram the player when its internal state is told to do so. It is a child of Enemy.

## Boss5
This boss will attempt to avoid the player's lasers and will spawn enemies to attack the player. It is a child of Enemy.

## Asteroid
This object will slowing move along the screen in a random direction, causing damage to any Ship that collides with it. It is a child of Enemy.

## Laser
Lasers will move in a linear direction and cause damage to any ship it collides with. It is a child of GameObject.

Variables:
* damage: the amount of health to be lost when collided with
* owner: the object that created the laser object

## BackGroundElement
This class will be responsible for the moving background elements in Zenith (planets, stars, etc.). It is a child of GameObject.

## Vector
Holds the x and y components of any type of 2-dimensional value. Used mainly for the physics in Zenith.

Variables:
* x: the horizontal value of the vector
* y: the vertical value of the vector
* angle: the angle from the origin to the point (x, y)
* magnitude: the distance between (0, 0) and (x, y)

Methods:
* overridden `+`: returns a new vector with the sum of all given x and y components
* overridden `-`: returns a new vector with the difference of all given x and y components
* overridden `*`: returns a new vector with each x and y component multiplied by a double