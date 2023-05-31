## Enemy Controller

Every enemy is built upon the GenericEnemyController abstract class.
 
This class implements the basic enemy loop and provides abstract and virtual methods.

There are 3 abstract methods that any extending class is required to implement:
* ConditionIsSatisfied() returns True when the enemy should attack.
* AttackSequence() starts the enemy's attack
* IdleBehaviour() implements what the enemy should do when not attacking (such as moving around, chasing, sleeping)

All other methods provided by GenericEnemyController are declared as virtual and provide a default implementation while allowing overwriting.

The Enemy Loop:

![Enemy Loop](https://drive.google.com/uc?export=view&id=1msZrFl6oDubFa6zgNZBwkaZfFB68X0KG)

## Hit Detection System:

Hit detection is built following the ECS paradigm. There are 3 main components:
* Hitbox - identifies the type of Hitbox(Player,Enemy,etc)
  * Putting the Hitbox component on a RigidBody registers all Colliders associated to be Hitboxes.
* Hurtbox - has a list of accepted Hitboxes, checks for collisions and sends messages to OnHitSubscribers
  * Same thing applies for Hurtboxes; a Collider can be both a Hurtbox and a Hitbox.
* OnHitSubscribers - when receiving a message, does something(subtracting health, applying knockback, etc)
  * OnHitSubscribers are components implementing the IOnHitSubscriber interface and overriding the OnHit() method.