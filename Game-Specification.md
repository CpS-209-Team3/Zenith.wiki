### The Player

The player will control this ship… (ship image here). The player will have 1000 points of health and will be able will lose health whenever he or she collides with an enemy ship, laser, or asteroid. The amount of health lost by collision will be determined by the enemy's bodyDamage variable.

### Enemy type 1

This enemy will shoot lasers at the player every 300 game ticks. They will sway side to side (a range of 20 units) and will constantly move downward at a speed of 0.25 units per game tick.

### Enemy type 2

This enemy will shoot lasers at the player every 500 game ticks. It will attempt to avoid the player and will constantly move downward at a speed of 0.25 units per game tick.

### Enemy type 3

This enemy will shoot lasers at the player every 120 game ticks. It will attempt to swarm the player and will constantly move downward at a speed of 0.25 units per game tick.

### Boss #1

* Movement: will slide on top of the screen horizontally at a speed of 0.25 units per game tick.
* This enemy will periodically shoot at the player every 240 to 300 game ticks (4 to 5 seconds).
* Laser damage: (100 * difficulty) points.

### Boss #2

* This boss will act like Boss #1, with the exception that its lasers perform twice the amount of damage and the reload time decreases as the boss’s health decreases.
* Laser damage: (200 * difficulty) points.
* Reload time (game ticks): log(health) * 100

### Boss #3

* This bosses will also sway side to side and has a longer reload time. But its laser is larger and also performs more damage. So it basically “charges up” before shooting.
* Laser damage: (140 * difficulty) / (health^2) points.
* Reload time (game ticks): 600

### Boss #4

* This boss will have an increased movement speed compared to the last three bosses, but it will still sway side to side. At certain points while fighting the boss, it will try to ram the player by hover over the player and just dropping down vertically on the screen.
* Laser damage: (160 * difficulty) points.
* Reload time (game ticks): 240

### Boss #5

* Being the final and most difficult boss, it will spawn random enemies while firing at the player. This boss will also try to avoid the player’s lasers.
* Being Laser damage: (180 * difficulty) points.
* Reload time (game ticks): log(health) * 100

### Lasers

* Lasers are instantiated whenever a player or enemy ship shoots. The direction of the laser will be determined by the angle submitted in the constructor. Lasers will have a constant velocity of 20 units per game tick. The damage of each laser will be determined by the Ship that creates it.

### Asteroids

Asteroids are slow-moving rocks that will cause damage to the player and enemy ships. The amount of damage taken will be 300 points. Whenever a collision between an asteroid and a ship occurs, the asteroid will explode.

### Controls

The up, down, left, and right arrows to accelerate the player’s character in the direction of the arrow. Each button will add 2.5 units per second squared every game tick. Letting go of both the up and down arrows will decelerate the ship vertically by 2.5 units per second squared. Letting go of both the left and right arrows will decelerate the ship horizontally by 2.5 units per second squared.

### Scoring

Whenever an enemy ship or asteroid is destroyed, the point value of that ship will be added to the player's score. Also, for every game tick the player is alive, the player's score will increment by 1.

### Difficulty

Difficulty will control how often each enemy fires and how much damage each enemy laser deals to the player. An increase in difficulty will result in an increase in damage and decrease in reload time.

### Cheat Mode

In cheat mode, the player will not take any damage from enemy ships or lasers.

### Artificial Intelligence

### Death

The death of a ship is reached when that ship's health falls to zero or below. When this occurs, the ship will explode.

## Game Screens



## Timing

A game tick will be measured as one unit of time in Zenith, this will in turn be 1/60 of a second.