# Monster 
** PLEASE NOTE: THIS BUILD OF THE GAME WILL NOT STUN THE MONSTER, IT IS PURELY TO SEE. THIS IS DUE TO THE FACT THAT IT IS TOO EASY TO DEFEND YOURSELF FROM THE MONSTER BY SIMPLY SPINNING YOUR MOUSE IN A CIRCLE. WE THINK HIDING/ESCAPING THE MONSTER IS ALOT MORE INTERESTING AND FUN.**

## Monster Brain
The Monster brain is the macro AI of the Monster. The Monster brain knows everything about the game and slowly feeds information to the Monster AI as needed. This helps keep a balance within the game. giving the player a feel of the monster getting smarter.

## MonsterAI
The Monster AI keeps track of the time between the search and trap states. It also is responsible for switching between the search and trap states which have separate decision trees that go into there child states.

## Rooms
Each room will contain information regarding the room. 
- An array of all doors
- A boolean containsKey
- A key object (null if containsKey is false)
- Multiple transform points inside the room.
- The room will also keep track of adjacent rooms via a list.

## Sectors
The map is split up into multiple sectors. Each sector will contain multiple rooms. Every sector except the ward will contain a key. Every sector will also contain a patrolling nurse. The hallways in the sector will also have multiple transform points. 

## States

### Search State
The monster is specifically focused on finding the player to kill them. It will go to the sector the player is in then start counting down a set time. If it finds the player, it will switch its state to kill mode where it follows the player until it kills the player or the player escapes it by getting far enough away or hiding. If the player is hiding, it will switch to an intimidate state where it looks around to try and find the player for a set time. Else, it will switch to trap mode. 

**Child States**: 
* Intimidate state
* Kill state 

### Trap State
Each time it enters the trap mode, the macro AI will pop out a random sector in which the Monster AI will choose a random room to go and block doors as well as spawning 1 of each type of mini-monster per sector if they haven't been triggered it yet. When the corner girl is triggered, it will jumpscare the player and then put the monster into the search state immediately to go and search for the player. When the clown is triggered, it will jumpscare the player and notify the sectors nurse that you are in a room, and start pathfinding to that room. 

**Child States**:
* Spawn mini monsters
* Block door state
* Breaker switch state

## Nurses

### Patrol State
The Patrol state is the nurse's default state. It will simply patrol the patrol points in its sector in a specified order.

### Chase State
Only triggered when the player enters the nurse's line of sight. If the player breaks the line of sight, it will investigate where the player was last spotted. This avoids the player clipping around a wall and breaking the line of sight immediately. 

### Investigate state
It is called when a clown is triggered or the player breaks the line of sight. It goes to patrol points in the room the player was last seen in. 