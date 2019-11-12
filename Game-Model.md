## World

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
Child of GameObject

Variables:
* acceleration: the maximum acceleration of a ship
* accuracy: how accurate the ships shooting is
* bodyDamage: damage applied to other objects when they collide with the current Ship
* health: the amount of damage that must be taken before the ship is destroyed
* laserDamage: the amount of damage applied to a laser when it is shot
* laserSpeed: the speed applied to a laser when it is shot
* reloadTime: the amount of game ticks required to pass before the ship can shoot another laser

Methods:
* Shoot: virtual method that fires a laser in the given direction at the given speed

## Enemy
Child of Ship

Variables:
* damage: the amount of damage that should be taken from this ship's lasers
* player: pointer to the player's Ship object
* pointValue: the amount of points to be added to the player's score when destroyed

## Enemy1
Child of Enemy

## Enemy2
Child of Enemy

## Enemy3
Child of Enemy

## Boss1
Child of Enemy

## Boss2
Child of Enemy

## Boss3
Child of Enemy

## Boss4
Child of Enemy

## Boss5
Child of Enemy

## Asteroid
Child of Enemy

## Laser
Child of GameObject

Variables:
* damage: the amount of health to be lost when collided with
* owner: the object that created the laser object

## BackGroundElement
Child of GameObject

## Vector
A 