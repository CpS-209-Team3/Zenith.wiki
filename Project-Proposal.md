# Project Proposal
## Overview
Space Chicken is a top-down perspective space shooter set in the 31st century. The player pilots a ship through space while being attacked by a variety of alien vessels. The player is not without help, as he gains powerups and abilities at the completion of each level. The ship can be moved in all four directions and fire forward, while the enemy ships attack in a variety of patterns. The objective of the game is to survive the enemy attacks while destroying enemy ships to make it to the final boss. 

## Game Details

### Game Play:
Game play begins with the title screen. The player will click the New Game button and then choose his or her difficulty and ship. Each level will be a long space corridor that constantly pushes the player towards the end of the map.
The player will be able to move up, down, left, and right within the screen. The player will also be able to shoot enemies. When enemies are destroyed, points will be added to the player’s score and on occasion, items will be dropped. These items can be either money or power-ups.
Money will be used at the end of each level to purchase upgrades or power-ups. Power-ups will be used to enhance the player’s ship in a certain way (like adding an extra laser gun or increasing movement speed)
To successfully complete a level, the player must have at least one health point and one ship left. Health is decremented whenever an enemy projectile, ship, or asteroid touches the player.

### Scoring:
To score points, the player must destroy enemy ships and asteroids. Each enemy ship will have a certain number of points that can be achieved from destruction, depending on the current game difficulty and the specific difficulty of each enemy.

### Level layout:
For each level, the player will move upwards vertically. As the player progresses, the enemies will either increase in difficulty, number, or both.

## Sketch:

![sketch](https://user-images.githubusercontent.com/46009030/68269311-564f8d00-0027-11ea-805f-2fcd42ef417d.jpg)

## Features:

### C-Level
- Basic background screen
   - Space
- Starship
   - Sprite
   - Movement (Speed, acceleration, direction(any))
   - Health
   - hoots basic projectiles straight forward
   - Fire Rate
- Basic enemies
   - Health
   - forward movement
- Title Screen
   - Links to different screens
   - Options dropdown
   - Load game
   - Start new game
- About Screen
   - Basic description
- Credit
- Scoring
   - Score = distance + units killed
- Difficulty Levels
   - Show when user progresses to the next level
   - Five levels
- Sound Effects
   - Explosions
   - Firing
   - Taking damage
- Cheat mode
   - Starship HP = 100000000
- Help screen
   - Explains how to play
- Game save/load
   - Storing objects
   - Keeping a record of games in title
### B-Level
- Real time Animation
- Basic bosses at every level (high health, high damage, unique sprite)
### A-Level
- Difficulty Levels
   - Completing a level sends you to the shop page where you upgrade your ship
   - Automatically saves
   - Different bosses at every level
- Starship
   - Variable max speed
   - Variable max fire rate
   - Variable max health
- Enemies
   - Bosses
   - More health
   - Slower movement speed
   - Unique fire patterns and projectiles
   - Enemies fire projectiles
- 2 types of basic enemies
   - Lightweight (low health, low damage)
   - Heavyweight (More health, medium damage)
- Add money
   - Earn money by destroying ships
   - Money is translated into score at the end of the game.
### Bonus
- Power ups
   - Double damage
   - Shotgun spread
   - Increased fire rate
   - Double max speed, and increased acceleration
   - More health
- Variable background
- Sound Effects
   - Bosses have unique theme music
   - Different projectiles make different sounds when shot
- Choose your own ship
- 2 more types of enemies
   - Suicide ships that after a set time dive toward ships current location
   - Laser ships that charge up
   - Low hp on both

