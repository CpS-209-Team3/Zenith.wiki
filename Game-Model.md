![](https://github.com/CpS-209-Team3/Zenith/blob/master/ClassDiagram.png)

## World
The central class of the Game Model. It holds and updates all the GameObjects.

Variables:
* collisionManager: handles the collisions of all GameObjects
* gameTick: the unit of time within the game that has passed
* objects: a list of all GameObjects currently active
* height: the height of the playing field
* objects: a list of active GameObjects
* player: a reference to the current player Ship object
* random: an instance of Random to be used by all active GameObjects
* width: the width of the playing field
* playerName: the name of the player currently playing the game
* level: the current level that the player is in
* score: the amount of points received by destroying enemies and finishing the game
* deltaTime: the preferred amount of time (in seconds) that passes between each call to Update()
* directory: the file path where the executable is placed into
* collisions: the amount of collisions that have occurred
* difficulty: the multiplier used to increase enemy laser damage
* levelManager: controls the spawning of enemies and when to start the next wave
* cheatsOn: specifies whether cheat mode is on
* gameOver: specifies whether the game is over
* currentWave: the wave the player is currently in
* enemiesLeftInWave: the number of enemies left to defeat before the next wave can start
* endGame: the callback method that is called whenever the player dies or Boss5 is defeated

Methods:
* Update(): updates all GameObjects, checks for collisions, and increments gameTick
* AddObject(): adds a new GameObject to the World list
* RemoveObject(): removes a GameObject from the World list
* SetScreenDimensions(): sets the screen dimensions to accommodate different screen layouts
* GetScreenPosition(): maps x and y values ranging from 0-1 and maps them onto the correct virtual screen position
* OnGameFinish(): called when Boss5 is defeated
* EnableCheatMode(): turns cheat mode on
* DisableCheatMode(): turns cheat mode off
* CreateBoss(): creates a boss given an id
* CreatePlayer(): creates a new player for the Zenith game
* Reset(): resets the current instance of World to a predetermined state
* Load(): loads a file and recreates a game state from it
* Save(): saves the current game state into a file
* CreateInstanceOf(): given a string, this method returns a GameObject of the corresponding type

## CollisionQuad
Holds the methods used to perform collision detection among all GameObjects. Uses quadtrees to perform optimizations.

Variables:
* maxTier: the upper limit to how much the quadtrees can branch out or split
* minObjectCount: the minimum amount of objects required for a split to occur
* origin: the upper-left starting position of the area that the CollisionQuad covers
* size: the width and height of the area the CollisionQuad covers
* objects: a copy of the objects in the game
* quads: references to four other CollisionManagers
* tier: the current tier (or depth) of the CollisionQuad

Methods:
* CheckForCollisions(): checks for collisions between all the active GameObjects
* Split(): creats four new CollisionQuads to split the objects into
* DivideObjects(): divides the current objects GameObjects list into the four CollisionQuads located in quads

## GameController
Holds the information telling which keys or buttons are currently pressed. It will also allow any keys on the keyboard to be mapped to predefined values.

Variables:
* up: tells if the up arrow is pressed
* down: tells if the down arrow is pressed
* left: tells if the left arrow is pressed
* right: tells if the right arrow is pressed
* fire: tells if the fire key is pressed
* pause: tells if the pause key is pressed
* save: tells if the save key is pressed
* load: tells if the load key is pressed

## Level Manager
Controls the spawning of enemies, asteroids, and bosses.

Variables:
* difficulty: the difficulty of the game, given as an integer
* level: the current level the game is on
* spawnRate: the amount of game ticks to wait until the next enemy will spawn
* timeUntilNextSpawn: the amount of game ticks until the next enemy can be spawned
* currentWave: the wave object that is currently being used
* waveNum: the wave number, ranges from 1 to 5

Methods:
* Update(): controls when the spawn the next enemy and sets the currentWave variable when necessary
* CreateWave(): craetes an instance of a certain wave given a numerical ID.

## GameObject
Abstract class for all objects in the game.

Variables:
* dynamic: defines whether the object can be collided with
* position: a Vector defining the offset of the object on the game screen
* size: the size of the object with the width and height (used for collision detection)
* type: the specific identifier of the object
* velocity: the velocity of the object, broken into x and y components
* destroy: whether the object should be destroyed after returning to the main update loop
* collidable: specifies whether the object is collidable
* maxSpeed: the maximum speed any object can go
* deceleration: the amount to decrease speed with
* angle: the angle of the object in radians
* imageSources: the list of images that the GameObject can take on
* imageRotation: the offset the image of the object should be rotated in comparison to angle
* imageIndex: the specific image to show in imageSources
* mass: the mass of the object (used for force and collision calculations)
* tag: the general identifier of the object
* canSerialize: specifies whether the object should be serialized

Methods:
* Loop(): abstract method that holds the logic of a object
* OnCollision(): virtual method in charge of handling collisions with objects
* Update(): adds the velocity to the objects position and calls Loop()
* AddForce(): accelerates the object by a given force

## Ship
An abstract class for all "ships" (which includes the player, enemies, bosses, and asteroids) in Zenith. It is a child of GameObject.

Variables:
* collisionDamper
* accuracy: how accurate the ships shooting is
* bodyDamage: damage applied to other objects when they collide with the current Ship
* health: the amount of damage that must be taken before the ship is destroyed
* maxHealth: the maximum amount of health a ship can have; this is used by HealthBar to calculate its internal state
* shakeOffset: the offset the ship image ship image should be rendered in order to give the effect of a shake
* shakeTime: the amount of game ticks left until the ship can stop shaking
* shakeDuration: the amount of game ticks a shake will last
* onDeath: the callback invoked when the ship is destroyed
* cannon: the cannon that the ship will use the fire lasers
* worth: the amount of points that will be added to the player's score after the ship is destroyed

Methods:
* OnCollision(): makes sure that the ship takes damage from lasers; it also makes the ships bounce off each other
* Shake(): resets the shaking counter to shakeDuration
* MoveTo(): moves a ship in a specific direction given a position and acceleration
* Loop(): this updates the cannon, destroys the ship if its health is zero or below, controls shake time, and calls ShipLoop()
* ShipLoop(): abstract method for child classes to hold their logic
* ApplyPowerUp(): applies a power up's properties to the ship

## Cannon
Controls the spawning of lasers in the game area.

Variables:
* soundPlayer: the class that will be responsible for playing sounds
* host: the ship that owns the current cannon
* damage: the amount of damage applied to a laser when it is shot
* projectileSpeed: the speed applied to a laser when it is shot
* firePattern: the amount of game ticks to wait to fire another laser, can specify a specific pattern (it will repeat once the end is reached)
* fireSequence: the index in firePattern the cannon is currently on
* accuracy: the maximum angular difference, in radians, that a laser can be launched at in relation to the cannon's angle
* projectileColor: the color of the laser
* reloadTime: the amount of game ticks left until a new laser can be fired

Methods:
* Fire(): spawns a new laser if the reload time is less than or equal to zero in the direction the ship is facing in
* Update(): decreases the reload time until it reaches zero

## Enemy
An abstract class for all enemies in Zenith, including the bosses and asteroids. It is a child of Ship.

Variables:
* state: the current state of the enemy
* clock: a timing value that can be used in any way an enemy child wants to use it

## Enemy1
The easiest enemy in the game that will move towards the player. It is a child of Enemy.

## Enemy2
The moderate enemy in the game that will choose a guarding position. It will flee the player if he gets too close and it will always be firing at the player. It is a child of Enemy.

## Enemy3
The hardest enemy in the game that will follow the player and will constant aim and shoot at him or her. It is a child of Enemy.

## Boss1
This boss will move up and down on the side of the screen and will occasionally aim and shoot at the player. It is a child of Enemy.

## Boss2
This boss will move up and down on the side of the screen and will aim and shoot at the player constantly. It is a child of Enemy.

## Boss3
This boss will move up and down on the side of the screen while charging up a "mega laser" that will be aimed at the player. It is a child of Enemy.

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

## Sensor
Sensor can "sense" objects by colliding with them. Sensor are invisible and are used to detect objects before the host collides with them.

Variables:
* onSense: the callback method invoked whenever a GameObject collides with the Sensor
* host: the GameObject that has ownership of the current Sensor

Methods:
* Loop(): syncs its position with the host's position
* OnCollision(): calls the onSense callback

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