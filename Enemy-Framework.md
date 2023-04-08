Every enemy is built upon the Generic Enemy abstract class.
 
This class implements the basic enemy loop and provides abstract and virtual methods.

There are 3 abstract methods that any extending class is required to implement:
* ConditionIsSatisfied() returns True when the enemy should attack.
* AttackSequence() starts the enemy's attack
* IdleBehaviour() implements what the enemy should do when not attacking (such as moving around, chasing, sleeping)

The Enemy Loop:

![Enemy Loop](https://drive.google.com/uc?export=view&id=1msZrFl6oDubFa6zgNZBwkaZfFB68X0KG)

UML Diagram WIP 