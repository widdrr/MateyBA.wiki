When the player attempts to enter a new room, there are three things that need to happen:
* The Camera bounds need to be updated to the new room's values
* All enemies within the room need to be active (for performance, they are inactive otherwise)
* If the room has active enemies, the player cannot leave before defeating all of them.
* Defeated enemies shouldn't respawn when entering the room again.

The implemented room system has the following components:
* Entrance Wall
  * Simple collider blocking all exits from a room if there are living enemies within it(each entrance has 2).
* Room Spawner Object
  * Sets all enemies in the room to active, controls the entrance wall and spawns a reward (if any),
* Room Transition Object
  * Responsible for detecting when a player enters a room, setting the new camera bounds, and notifying the Room Spawner(each entrance has 2).

Steps to creating a room:
* Draw the room geometry using the Tile Grid
* Add a Room Spawner object
* Add Enemies as child objects to the Room Spawner (with their Controllers disabled)
* Add Entrance Walls as child objects to the Room Spawner for each entrance (with the Collider disabled by default)
* Add Entrance Walls for each adjacent room.
* Add Room Transitions from every adjacent room (make sure the Transition does not stick out of the Entrance Wall)
* Add Room Transitions from this room to the others.
* Optionally, add a reward to the Room Spawner