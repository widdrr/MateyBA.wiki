When the player attempts to enter a new room, there are three things that need to happen:
* The Camera bounds need to be updated to the new room's values
* All enemies within the room need to be active (for performance, they are inactive otherwise)
* If the room has active enemies, the player cannot leave before defeating all of them
* Defeated enemies shouldn't respawn when entering the room again.

WIP