Work Done since last meeting

Tanner
- Nurse with A* working (3 hrs)
- fixing repo (2 hrs)
- skeleton scripts / functions for states (3 hrs)
- monster AI decision tree development ( 4 hrs)

Antoni 
- Adding doors to map (2 hrs)
- Implementing Breakers and Hiding (2 hrs)

Adam
- Hirez light cone (1 hrs)
- Merging door mechanics and hiding mechanics (3 hrs)
- Shadow Map for lighting system (1 hrs)

Leon
- Creating nurse sprite (2 hrs)
- redoing map, redraws of map (2 hrs)
- room assets creation (1 hrs)
- game menu creation (1 hrs)

Brennan
- Nurses with A* (3 hrs)
- remaining nurses implementations (3 hrs)
- Monster AI stalk/kill state development (3 hrs)

Chrys
- Redo minimonster in 4.11 (2 hrs)
- Sprite work for monster designs (1 hrs)
- Implementing FOV script on Minimonster and issues with it (4 hrs)

Did Build work at meeting

Demonstration plan of attack for AI

-> A* chase

  -> Decision tree - for AI interactions with environment

    -> Determinations of states based on the number of keys remaining

      -> Keys remaining = 3

        -> Breaker on - turn off

        -> stalk player

      -> Keys remaining = 2

        -> Breaker on - turn off

        -> Block x number of doors - x = keys in players inventory

      -> Keys remaining = 1

        -> Breaker on - turn off

        -> Block x number of doors - x = keys in players inventory

        -> Spawn x number of mini monster in spawn locations near player

          -> Mini monsters attract nurses

 -> flavoring elements still to be implemented

 -> Sprites, Sound effects, assets

 -> Modifications to AI behavior to be done once playable alpha implementation in available


Whats currently in the Game

-> Patrol AI - nurses

-> opening and closing doors and hiding

-> Keys implemented

-> State machine functionality -> framework in place

-> Mapdesign / asset layout
         