### The Player
![red_06](https://user-images.githubusercontent.com/57413093/68801497-34a76480-062a-11ea-82a4-df7c5e571dc2.png) ![green_06](https://user-images.githubusercontent.com/57413093/68801498-34a76480-062a-11ea-964b-8e8edbad588f.png) ![metalic_02](https://user-images.githubusercontent.com/57413093/68801500-353ffb00-062a-11ea-9ef2-9c668e6365b3.png) ![orange_05](https://user-images.githubusercontent.com/57413093/68801501-353ffb00-062a-11ea-8ca2-cc9fe3f99e89.png) ![purple_01](https://user-images.githubusercontent.com/57413093/68801502-353ffb00-062a-11ea-9f51-8b972780e033.png)

The player will control his ship to avoid enemy attacks. The player will have 1000 points of health and will be able will lose health whenever he or she collides with an enemy ship, laser, or asteroid. The amount of health lost by collision will be determined by the enemy's bodyDamage variable.

### Enemy type 1
![tankbase_01](https://user-images.githubusercontent.com/57413093/68800664-864eef80-0628-11ea-9490-f362a04e5c3e.png)

This enemy will shoot lasers at the player every 300 game ticks. They will move towards the player at a constant  force of 10 units. This unit is worth 30 points upon destruction.

### Enemy type 2 
![darkgrey_01](https://user-images.githubusercontent.com/57413093/68800665-864eef80-0628-11ea-95cd-8453dbe9c412.png)

This enemy will shoot lasers at the player every 200 game ticks. It will attempt to attain a specific "guarding position" that is chosen once it is spawned in the world. If the player comes too close to the ship, then it will
back away from the player. This unit is worth 40 points upon destruction.

### Enemy type 3 
![purple_06](https://user-images.githubusercontent.com/57413093/68800666-864eef80-0628-11ea-832b-0f722e7be167.png)

This enemy will shoot lasers at the player every 120 game ticks. It will attempt to swarm the player and will constantly move with a force equal to the distance between the unit and the player. This unit is worth 50 points upon destruction.

### Boss #1 
![large_grey_01](https://user-images.githubusercontent.com/57413093/68801261-b945b300-0629-11ea-94d0-ae9194de8491.png)

* Movement: will slide on the left of the screen vertically.
* This enemy will periodically shoot at the player every 100 game ticks in three volley intervals.
* Laser damage: (100 * difficulty) points.
* Reload time (game ticks): 100

### Boss #2 
![large_purple_01](https://user-images.githubusercontent.com/57413093/68801263-b945b300-0629-11ea-9651-10e61b4f5223.png)

* This boss will act like Boss #1, with the exception that its lasers perform twice the amount of damage and the reload time decreases as the boss’s health decreases.
* Laser damage: (200 * difficulty) points.
* Reload time (game ticks): (int) max(100 * health / maxHealth, 60)

### Boss #3 
![large_grey_02](https://user-images.githubusercontent.com/57413093/68801262-b945b300-0629-11ea-9310-693904180fdb.png)

* This boss will also sway up and down, but its laser is continuous and it has a longer reload time than the others. So it basically “charges up” before shooting.
* Laser damage: (60 * difficulty) points.
* Reload time (game ticks): 300

### Boss #4 
![large_red_01](https://user-images.githubusercontent.com/57413093/68801265-b945b300-0629-11ea-82c0-bfcadeeeab8c.png)

* This boss will also sway up and down vertically. At certain points while fighting the boss, it will try to ram the player by hovering on the left before accelerating towards the player.
* Laser damage: (160 * difficulty) points.
* Reload time (game ticks): 100

### Boss #5 
![large_green_01](https://user-images.githubusercontent.com/57413093/68801259-b945b300-0629-11ea-95d6-21cf5ea59693.png)

* Being the final and most difficult boss, it will spawn random enemies while firing at the player. This boss will also try to avoid the player’s lasers. When the boss becomes raged, it will start spinning and become invincible. And whenever a player laser hits the ship in this state, it will bounce off the boss. In order to get the boss out of its raged state, the player must defeat 10 minions (which are just smaller enemy ships) that will be spawned by Boss5.
* Being Laser damage: (180 * difficulty) points.
* Reload time (game ticks): (int) max(100 * health / maxHealth, 60)

### Lasers 
![projectile-blue](https://user-images.githubusercontent.com/57413093/68801728-a089cd00-062a-11ea-9d2a-e99ac8fe4e5c.png) ![projectile-green](https://user-images.githubusercontent.com/57413093/68801730-a089cd00-062a-11ea-916a-62faa4014dc1.png) ![projectile-orange](https://user-images.githubusercontent.com/57413093/68801731-a089cd00-062a-11ea-8def-f2a1ced4dfec.png) ![projectile-red](https://user-images.githubusercontent.com/57413093/68801732-a089cd00-062a-11ea-80ad-199d51cd244f.png)

* Lasers are instantiated whenever a player or enemy ship shoots. The direction of the laser will be determined by the angle submitted in the constructor. Lasers will have a constant velocity of 20 units per game tick. The damage of each laser will be determined by the Ship that creates it. The colors of lasers will also changed based on whether the ship is a player or not.

### Asteroids 
![asteroid1resize](https://user-images.githubusercontent.com/57413093/68802580-3114dd00-062c-11ea-8121-a8c2b7d0eaf8.png)

Asteroids are slow-moving rocks that will cause damage to the player and enemy ships. The amount of damage taken will be 20 points. Whenever a collision between an asteroid and a ship occurs, the asteroid will take damage until it loses all its health.

### Sensors

Sensors are invisible objects that will allow ships to sense objects that within a certain proximity and react to those objects before colliding with them.

### Controls

The up, down, left, and right arrows to accelerate the player’s character in the direction of the arrow. Each button will add 2000 units of force every game tick. Letting go of both the up and down arrows will decelerate the ship vertically by 97% per game tick. Letting go of both the left and right arrows will decelerate the ship horizontally by 97% per game tick.

Pressing 's' on the keyboard will save the current state of the game.

Pressing 'l' on the keyboard will load the saved state of the game.

### Scoring

Whenever an enemy ship or asteroid is destroyed, the point value of that ship will be added to the player's score. At the end of the game, there will be a time bonus (or penalty) that will be added to the player's score. It is computed like this: 54000 - (game ticks passed)

### Difficulty

Difficulty will control how often each enemy fires and how much damage each enemy laser deals to the player. An increase in difficulty will result in an increase in damage.

### Cheat Mode

In cheat mode, the player will have approximately 2 billion for his health (so basically invincible).

### Artificial Intelligence

Each enemy type will have its own specific artificial intelligence. As described in its section.

### Enemy Death

When an enemy dies, the player's score will be incremented by the point value of the enemy ship.

### Player Death

When the player dies, he will be taken to the Results Screen.

## Timing

A game tick will be measured as one unit of time in Zenith, this will in turn be 1/60 of a second.

## Game Screens

### Game Screen

![demo](https://user-images.githubusercontent.com/57413093/68814492-fec4a900-0646-11ea-9126-2be8674cbece.JPG)
This screen represents the gameplay of the game, including the ship name, score, and health.

### Results Screen
![image](https://user-images.githubusercontent.com/57413093/68814455-e5bbf800-0646-11ea-89c1-5f117a5ba477.png)

This screen will display the results of the player's adventure: number of enemy kills, distance travelled, and the final score. If the result includes a high score, this page will congratulate the player and notify him of his ranking.