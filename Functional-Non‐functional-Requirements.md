This page will list all the functional/non-functional requirements for the game project.
***
# The defender(Player)
***
### Functional Requirements:
* Player move left
* Player move right
* Player can tap/hold to shoot a bullet
* Bullet is shot multiple times after a delay
* Player detects collisions with sidewalls/barriers
* The last bullet shot is deleted if it leaves the screen
* Bullet collisions
* Bullet deletes alien when collided
* Bullet damages green barriers when collided
* Loses life if shot by an alien
* respawn if more than 0 lives left
* collision with an alien causes the game to end

***
### Non-functional requirements:
* Player animations(movement, shooting, getting hit, death)
* Sound effects(moving, shooting, hit/death)
* performance/responsiveness(speed, steady framerate)
* usability(keyboard/mouse detection)
* reliability(reduce crashing, glitches)

***
# The Invaders
***
### Functional Requirements
***
* Array of invaders, 11 wide and 5 tall
* Invaders move right until they hit a wall, which reverses their direction
* When invaders hit a wall, they move downwards, towards the player
* Invaders have collision so that they can register bullet hits
* Invaders should die (disappear and add points) when hit by a bullet
* Invaders should shoot bullets randomly
  * Bombs are slower
  * Zigzags are faster
* As more invaders are killed, their speed increases
* Special UFO Invader that appears occasionally, gives a high point value
***
### Non-Functional Requirements
***
* Invaders have three distinct appearances, depending on their position in the array
* Sound effects on death
* Animations when moving or dying