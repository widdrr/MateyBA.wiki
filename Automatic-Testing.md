# Tools
* In order to write and run our tests, we used Unity Test Framework[1], the only testing framework/tool we could find for Unity.

* For code coverage statistics we used the Code Coverage[2] package.

# Test suites and techniques

## Exploding car tests
* The Car obstacle is supposed to explode if the player's damage is greater than a set threshold.
* This testing suite used Functional Testing, in particular Equivalence Class testing and Boundary Value testing:
  * One test for damage < threshold -> Car should not explode.
  * One for test damage = threshold, the boundary value -> Car **should** explode.
  * One for test damage >= threshold -> Car should explode.

## Item pickup tests
* The items pickup system allows for two orthogonal settings: price and reusability (reusable items can be picked up any number of times).
* This testing suite used Structural Testing, as we made sure to cover every line and branch.
* Tested code:
```cs
    //The pickup mechanic itself
    //Non-shop items should have price = 0 and no price display
    public void OnTriggerEnter2D(Collider2D other)
    {
        if (inventory.coins >= _price && other.gameObject.CompareTag("Player"))
        {
            var pickup = GameObject.FindWithTag("Pickup");
            var pickupSound = pickup.GetComponent<AudioSource>();
            pickupSound.Play();
            OnPickup(other.gameObject);
            inventory.coins -= _price;
            if (!_reusable) {
                _saveManager.AddPickup(this);
                Destroy(gameObject);
            }
            
        }
    }
```
* Test cases:
  * Enemy should not pick up items -> covers the second condition in the first if evaluating to false
  * Player cannot afford item -> covers the first condition in the first if evaluating to false
  * Player can afford non reusable item -> enters first if and second if
  * Player can afford reusable item -> enters first if but not second if, also makes sure the player can repeatedly purchase the item until they run out of money
  * Player can pick up free item -> redundant, but makes sure tests can catch bugs even if the way to set an item free in the code changes 
  * Player can pick up free reusable item multiple times -> same as above but for the reusable case

## Enemy tests
* The enemy and combat system is fairly complex and hard to test automatically
* In this test suite, we check the following:
  * Player does not deal contact damage to enemies
  * Enemies do not collide with each other
* This suite is an example of a Cartesian Product of Parameters, as we test each possible Player-Enemy and Enemy-Enemy pair.

## [AI-generated tests comparison](AI‐generated-Tests-Report)

## Save Manager Tests
* The game provides functionality to save the current game state at special designated locations called *Save Points*
* In order to test the save functionality, we would save, load and check if the state is the same as before the save.
* The aspects of the game state tested were:
  * Player position
  * Coins
  * Potions
* This test suite is an example of **Random Testing**, because we used random number generation for the save point position and coin and potion quantity.



# Links
### [Presentation](https://docs.google.com/presentation/d/1bvpu-YW0UCyNyvP6FI6-kN63xve-qJPLu3pMaA0_g1M/edit?usp=sharing)
### [Demo Video](https://youtu.be/OH-K6CgWCQI)
### [Test Suite Video](https://youtu.be/F9gPMQje5Jw)

# References
1. [Unity Testing Framework](https://docs.unity3d.com/Packages/com.unity.test-framework@1.1/manual/index.html) _(accessed 21/04/2024)_
2. [Code Coverage](https://docs.unity3d.com/Packages/com.unity.testtools.codecoverage@1.1/manual/index.html) _(accessed 21/04/2024)_