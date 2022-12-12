#### Old World
Platformer inspired by the discovery of Lascaux cave.


## World
Cave inspired by Lascaux, a dark, mysterious place,  which turns out to be a gate to the Old World - a prehistoric, magical world protected by the Guard.
 
Cave is a dark place inhabited by guards - the main Guard and two types of his helpers. Player has to use a flashlight to see anything.

Player cannot use a map of the cave.

![image](https://user-images.githubusercontent.com/96289919/207083912-a807f185-980d-4914-bf8d-6a81e06270b0.png)


## Plot
Marcel Revidat - one of Lascaux explorers. His dog fell into the cave, so he decided to rescue him.

![image](https://user-images.githubusercontent.com/96289919/207084027-562eb93b-ccb6-4a7d-a22f-bb9559681b4c.png)

Wanting to escape, the dog starts digging, which causes the collapse of the cave entrance and wall behind the paintings. He dies because of the falling stones, Marcel has been left alone. 

Behind the fallen wall, Marcel saw a sleeping Guard. He avoids it and goes forward trying to find a way out. Exploring the cave Marcel must get round many dangerous obstacles. He is also being wanted by the woken Guard. 

In the end Marcel has to find the exit from the cave.

# Guard - main boss
Enormous mythical creature, which protects the Old World. Looks similar to a bear, has a long tail, teeth and spikes at his back. His body is covered with many scars which stand out on his fur. 

He is blind, uses his nose and ears only.
When a player spends too much time trying to complete the level or is too loud, Guard will eliminate him. 

![image](https://user-images.githubusercontent.com/96289919/207084095-56ab5252-2cfb-4cd7-90df-969b5d2a4e0d.png)

## Assumptions
our game will not be easy
we will create more than 20 levels
the game is all about escaping the AI, player meet throughout her/ his journey  

## Game Pillars
* escape
* movement 

## Camera

Third person camera will be attached to a playable character in front of the level, like it was in Rayman, Ori. 
The player can move the camera using arrow keys / mouse - just a little, should look like attached to the head which player can move. 
Using arrows does not change Marcel's position, he is in the middle of the player's idle point of view. 
Camera should not follow the player, when she/he changes her/his direction.
Distance between the player and the camera is not constant. Is going to change during the game, but the player cannot control that mechanic.

![image](https://user-images.githubusercontent.com/96289919/207084155-e1878a31-6662-400b-bead-626ad68e8c41.png)


## Mechanics 
model examples of them will be soon created in Unreal Engine 5 

# Movement
* Running
* We could use two ‘paths’ for movement (forgot the name, we were talking about it in Warsaw) but I in my opinion using a movement system similar to that one used in Little Nightmares would be more interesting and even simpler to create. Then our world is going to be multidimensional (?), it is not going to look like a 2D platformer. 
* WSAD 
* Jumping
* Player can control the direction of falling during the jump. 
* Space
* Crouch

![image](https://user-images.githubusercontent.com/96289919/207084214-28dd1d19-1bfd-4ba4-948e-5f36b9aa83f6.png)

* C - start/ stop crouching, player do not have to press C the whole time. 
* Collision shape decreases and the player can go through spikes

* Double jump - press space while player is jumping
Double the high and length of the jump

![image](https://user-images.githubusercontent.com/96289919/207084282-75b23610-544b-4ba7-aace-03122e64c866.png)

* Wall jumping - player can use wall jumping to move upward. 

![image](https://user-images.githubusercontent.com/96289919/207084309-8dfc0370-be6c-46fb-9a67-07c866bd9151.png)

* Lianas/ roots jumping and climbing
* Lianas/ roots will act as a kind of lift, which the player can use to move upward and downward. Player can also jump off the liana and not only fall off.

# Obstacles
* Vanishing platforms - While the player stands on the platform it disappears after 1 second. Platform appears again when the player falls off.
* Water - if the player falls into the water, Marcel dies.
* Spikes - Kills the player when Marcel is not crouching. 

![image](https://user-images.githubusercontent.com/96289919/207084391-d6a291c0-591d-40ed-a2b2-00d45eac49bc.png)


* Moving objects
* WSAD + Shift
* Player can move objects to press the button, which opens the door. Player can also stand on it and jump higher than standing on the floor. 
* Buttons 
* Will be used to open doors, in the game there will be two or three kinds of buttons: some have to be pressed the whole time and another can be pressed once.

I have an idea to create photosensitive button

### NPC / AI
## Guard
Follows the player. If she/he spends too much time in one level, Guard kills the player.
## Bats
If the distance between player and bats is too short, Guard locates the player and eliminates her/him.

## The Guard helpers

The player has to omit them, helpers can come in the opposite direction than the main Guard. 
Player cannot touch thema and has to keep distance, if not helper kill him.

# Blind guard
Creature which looks like an animal. 
The player has to jump on the platform / wall, so the guard will not kill him. 

![image](https://user-images.githubusercontent.com/96289919/207084434-e1c7989a-bc24-4c37-961e-7ebdd76ba5fe.png)


# Photosensitive guard
Creature which looks like an animal. 
Kills the player, if the flashlight is turned on. Doesn’t matter where the player is, gouar will catch him.


# Light
Torch/ flashlight
Q - turn on/of. Cave is mostly a dark place without a light source so the player will have to use it almost the whole time during the game.
Turning on light in the cave
The Player can turn the light on for x second to see the whole level, then the camera will zoom out, so the player will be able to see how the level looks like.

Player can turn the light on if she/he has already collected three or more collectible items.
Can be used to avoid enemies. 
	
# Dispersing light
The player can direct the flashlight on the magical stalactite which is going to disperse the light or change its direction.
The light can illuminate a kind of photosensitive button which will unlock the door.
 
### The rest
# Collectible items
Will be hidden in the cave. Collectible items must be placed where the player can return to. 

# Distracting Enemies -throwing stones/ sticks
The player can grab a little stone and throw it to distract the enemy e.g. which is lurking next to the entrance. 

# Escape
Marcel must find a way out of the cave. The Guard follows him.

The Player cannot return to previous level, Marcel will be catched by the main boss. 
If the player spends too much time trying to complete the level, the Guard will find him.

## Difficulty
Level of difficulty can be controlled by the time Guard needs to find the player. 
Difficulty level cannot be changed during the game. There will be 3 difficulty levels: easy, medium and hard. 


###  Tech
* Single player
* Platformer 2.5D/ 3D
* Engine
* Unreal Engine 5
* Currently I am using 5.0.2 version

Project type: Blueprint, cpp files can be added later
Version control system - [Github](https://github.com/)
Private repository:  [Old World](https://github.com/zielonoludek/OldWorld)

Owner:  [Martyna](https://github.com/zielonoludek)