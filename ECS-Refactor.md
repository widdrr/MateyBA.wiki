## The reason:
* The GenericEnemy and PlayerController classes are quickly growing and contain functionalities that, while vaguely related, could easily be broken up.
* There is some duplicate code between them that could be part of generic, reusable components
------
### To prevent a lot of headaches down the line, I propose a refactor.
## The objective:
* Break up GenericEnemy and PlayerController into multiple components following the [ECS pattern](https://en.wikipedia.org/wiki/Entity_component_system).
* Things like collision detection, damage, knockback, animation ,invincibility frames, etc. can be generic components usable for both the player and enemies.
* The existing class hierarchy can still be used for AI and behavior.
-------
(24 APR 2023)
## Initial voting for the proposal(✓/X):
* [Andrei](https://github.com/widdrr) ✓
* [Petrica](https://github.com/Petrica81) ✓
* [Robert](https://github.com/RobertKeanu) ✓
* [Tiberiu](https://github.com/tiberiusss26) ✓
* [Matey](https://github.com/Denj1X)

Voting passed with 4 For and 1 Abstain.
----
### Assignees:
* [Andrei](https://github.com/widdrr)
* [Tiberiu](https://github.com/tiberiusss26)
----
# Design
* Decoupled components communicating through a Message/Event/Signal System.
  * KnockbackHandler
  * HealthManager
  * InvulnerabilityHandler
  * CollisionDetector
  * ...
* Message System ideas:
  * "Direct calls" through public methods
  * Unity UI's Message System
  * Custom Signal System using UnityEvent



