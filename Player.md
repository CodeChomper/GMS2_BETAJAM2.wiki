# Player Documentation
[Home](https://github.com/CodeChomper/GMS2_BETAJAM2/wiki)

## States
* Idle
* Warping
* Falling
* Casting
* Dead

***

## Vars
* state
* isWarping
* isStanding

***

## State Transitions
* Idle --> Warping
IF player is in Idle state and user clicks on a space in the game window that is not occupied by an enemy or intractable object.
* Warping --> Falling
If the player is in Warping state and soul has caught up to body.
* Falling --> Dead
If the player is in Falling state and touches an enemy or deadly object.
* Falling --> Idle
If the player is in falling state and touches an obj_solid object or one of it's children. 
