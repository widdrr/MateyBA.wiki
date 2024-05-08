We tried using ChatGPT and Microsoft Copilot to create a new version of our original tests and to compare between them, but the complexity of the environment posed a huge problem, and they couldn't provide a functional test for our game.

## Video games testing

I asked Microsoft Copilot what types of techniques can be used for testing features in a video game, and its response was as follows:

```
There are several types of testing techniques that can be used for testing features in a video game:

1. Combinatorial Testing: This technique focuses on testing all possible combinations of input values for a given feature or function. It's particularly useful for game testing as it can help to identify bugs or issues that may only occur under specific combinations of circumstances.

2. Clean Room Testing: This is a software development methodology that emphasizes defect prevention rather than defect detection. In the context of game testing, cleanroom testing involves a structured process of creating test cases based on formal specifications.

3. Regression Testing: This cycle is applied after major code updates to make sure that the update has not adversely affected existing functionality. The goal is to make sure that the code still works.

4. Functional Testing: This activity aims to determine whether a game is working according to specifications and identify any bugs or issues that could negatively impact the player experience.

5. Interoperability Game Testing: Used to test how a game interacts with other applications. Testers look for any compatibility issues, including feature inaccessibility, poor performance, and delays in communication.

6. Black-box Testing: The tester has little to no prior knowledge about the game and tests various aspects of it from the perspective of a user.

7. White-box Testing: This approach is very precise, and meant to foster functional improvements to a game that may not even be noticeable to the average player.

Each of these testing techniques has its own benefits and challenges, and they are often used in combination to ensure comprehensive coverage and high-quality results. It's important to choose the right testing techniques based on the specific requirements and constraints of the game being tested.
```

As we can see, it didn't mention anything about unit testing or structural testing, both of which are good techniques that we employ. However, when I gave it one of our scripts, it classified it as follows:

```
The test suite you've provided is an example of Unit Testing. 

Unit testing is a software testing method where individual units of source code, sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures, are tested to determine whether they are fit for use.

In this case, the tests are designed to verify the behavior of individual methods in the `Inventory` and `SaveManager` classes under different conditions (e.g., picking up a free item, purchasing an item when having enough coins, not being able to purchase an item when not having enough coins). The tests are isolated from dependencies by using a testing environment scene and mock objects.

The `[SetUp]` and `[TearDown]` attributes indicate that certain methods are run before and after each test to set up and then clean up the test environment. This is a common practice in unit testing and helps to ensure that tests do not affect each other.

The `[OneTimeSetUp]` attribute is used for setting up variables or states that are common to all tests and do not need to be reset before each test.

The `[UnityTest]` attribute is a special unit test for Unity that allows for the use of coroutines, which can yield execution back to Unity to allow frame rendering or other engine-level operations before continuing.

So, this test suite is a good example of how unit testing can be applied in a game development context to ensure that individual game components function as expected under different conditions.
```

Afterward, I asked ChatGPT to rewrite the scripts using a different technique, and it opted for regression testing, presenting two new tests which us overlooked that are nearly satisfactory.

```
    [UnityTest]
    public IEnumerator Coins_Should_Not_Be_Negative_After_Purchasing()
    {
        // Ensure coins do not become negative after purchasing an item
        var player = TestHelpers.GetPlayer();
        var item = TestHelpers.InstantiatePrefab<HealthUpgrade>("BoabaCuBani", new Vector3(2, 2, 0));
        _inventory.coins = 0;

        yield return new WaitForFixedUpdate();
        yield return new WaitForFixedUpdate();

        player.transform.position = new Vector3(2, 2, 0);

        yield return new WaitForFixedUpdate();
        yield return new WaitForFixedUpdate();

        Assert.IsTrue(_inventory.coins >= 0);
    }

    [UnityTest]
    public IEnumerator Player_Health_Should_Not_Exceed_Max_After_Picking_Up_Item()
    {
        // Ensure player health does not exceed max after picking up an item
        var player = TestHelpers.GetPlayer();
        var playerHealth = player.GetComponent<HealthManager>();
        var item = TestHelpers.InstantiatePrefab<HealthUpgrade>("Boaba", new Vector3(2, 2, 0));
        var maxHealth = playerHealth.maxHealth;

        yield return new WaitForFixedUpdate();
        yield return new WaitForFixedUpdate();

        player.transform.position = new Vector3(2, 2, 0);

        yield return new WaitForFixedUpdate();
        yield return new WaitForFixedUpdate();

        Assert.IsTrue(playerHealth.maxHealth <= maxHealth);
    }

```
![First test](https://github.com/widdrr/MateyBA/assets/95485582/12e65334-011c-4afc-8a8b-dfbef3c095a7)

![Second test](https://github.com/widdrr/MateyBA/assets/95485582/7419c3b0-0f62-4520-bd28-b4dee756e888)

## Prompt logic

At first, we provided them with the explained tasks, helpful mentions, an example of a test created by us, and the scripts needed to be utilized in tests. However, this approach wasn't successful since the majority of data made the AI less precise and it still attempted to use nonexistent methods.

### Prompt1:

```
I want you to write Unit tests for my Unity C# code. 
I want you to only reply with an unique code block and nothing else. 
I want your code block to have the implementation of the tests. 
I will provide a helper class inside <> which you can use. 
I don’t want explanations. 
I will provide you with an example of test class inside “”. 
I will provide you with the scriptable object class for inventory inside **. 
I will provide you with the base pick up class inside ‘’. 
I will provide you with the scriptable object class for inventory inside %%. 

You must know that: 
- the player already exists at the start of the scene; 
- the testing class must inherit from InputTestFixture; 
- all pick ups implements the class Pickup; 
- you can’t create new methods for the classes I provide you with. 
- the scene in which you want to execute your testings is named TestingEnvironment; 
- the player save his pick ups and coins inside a scriptable object of type Inventory; 
- data, including pickups are saved true an scriptable object of type SaveManager ; 
- you have the pick up prefab called Boaba which increase player's max health and it is free; 
- you have the pick up prefab called BoabaCuBani which also increase player’s max health but it cost money; 
- the amount of money the player has can be found in invetory.coins; 
- the amount of money an pick up may cost can be found in item.Price; 
- the free reusable pick up prefab is named BoabaReusable; 
- the priced reusable pick up prefab is named BoabaCuBaniReusable; 
- you have a NPC prefab named Slime which has the component named SlimeController; 


I want you to provide me with a test class which is testing: 
- if the player can pick up a free item; 
- if the player can purchase items when he afford it; 
- if the player can’t purchase items when he can’t afford it; 
- if the player can use reusable items multiple times; 
- if the player can purchase reusable item while affording; 
- if NPC can not pick up items. 
 
< using NUnit.Framework; 
using UnityEditor; 
using UnityEngine; 
using System.Collections.Generic; 
using System; 
using Object = UnityEngine.Object; 

public static class TestHelpers 
{ 
    public static GameObject GetPlayer() 
    { 
        return GameObject.FindGameObjectWithTag("Player"); 
    } 

    public static T LoadScriptableObject<T>(string scriptableObjectName) where T : ScriptableObject 
    { 
        return LoadResource<T>(typeof(T).FullName, scriptableObjectName); 
    } 

    public static T InstantiatePrefab<T>(string prefabName, Vector3 position) where T : MonoBehaviour 
    { 
        var prefab = LoadResource<T>("prefab", prefabName); 
        return Object.Instantiate(prefab, position, Quaternion.identity); 
    } 

    private static T LoadResource<T>(string typeName, string resourceName) where T: Object 
    { 
        string[] allGuids = AssetDatabase.FindAssets($"t:{typeName} {resourceName}"); 
        List<string> guids =  new List<string>(); 
        if (allGuids.Length == 0) 
            Assert.Fail($"No {typeName} found named {resourceName}"); 
        foreach (var guid in allGuids) 
        { 
            var path = AssetDatabase.GUIDToAssetPath(guid); 
            var name = path[(path.LastIndexOf('/') + 1)..path.LastIndexOf('.')]; 
            if (name.Equals(resourceName, StringComparison.OrdinalIgnoreCase)) 
                guids.Add(guid); 
        } 
        if (guids.Count > 1) 
            Debug.LogWarning($"More than one {typeName} found named {resourceName}, taking first one"); 
        return (T)AssetDatabase.LoadAssetAtPath(AssetDatabase.GUIDToAssetPath(guids[0]), typeof(T)); 
    } 
} 
> 
 
“using System.Collections.Generic; 
using System.Collections; 
using NUnit.Framework; 
using UnityEngine; 
using UnityEngine.InputSystem; 
using UnityEngine.SceneManagement; 
using UnityEngine.TestTools; 

public class CarTests : InputTestFixture 
{ 
    private Mouse _mouse;    
    private Inventory _inventory; 
    private Weapon _crowbar; 

    [OneTimeSetUp] 
    public void OneTimeSetup() 
    { 
        _inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory"); 
        _crowbar = TestHelpers.LoadScriptableObject<Weapon>("Crowbar"); 
    } 

    [SetUp] 
    public void TestSetup() 
    { 
        SceneManager.LoadScene("TestingEnvironment"); 
        _inventory.leftWeapon = _crowbar; 
        _mouse = InputSystem.AddDevice<Mouse>(); 
    } 

    [UnityTest] 
    public IEnumerator Should_Not_Destroy_Car_Below_Threshold() 
    { 
        var player = TestHelpers.GetPlayer(); 
        var car = TestHelpers.InstantiatePrefab<CarExplode>("GreenCarExploding", new Vector3(0, -1, 0)); 
        var playerController = player.GetComponent<PlayerController>(); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        var currentDamage = _inventory.leftWeapon.damage; 
        _inventory.leftWeapon.damage = (int)car.DamageThreshold - 1; 
        Press(_mouse.leftButton); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        while(playerController.currentState == PlayerState.attacking) 
        { 
            yield return new WaitForFixedUpdate(); 
        } 
        yield return new WaitForSeconds(1); 
        Assert.IsFalse(car == null); 
        _inventory.leftWeapon.damage = currentDamage; 
    } 

    [UnityTest] 
    public IEnumerator Should_Destroy_Car_At_Threshold() 
    { 
        var player = TestHelpers.GetPlayer(); 
        var car = TestHelpers.InstantiatePrefab<CarExplode>("GreenCarExploding", new Vector3(0, -1, 0)); 
        var playerController = player.GetComponent<PlayerController>(); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        var currentDamage = _inventory.leftWeapon.damage; 
        _inventory.leftWeapon.damage = (int)car.DamageThreshold; 
        Press(_mouse.leftButton); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        while(playerController.currentState == PlayerState.attacking) 
        { 
            yield return new WaitForFixedUpdate(); 
        } 
        yield return new WaitForSeconds(1); 
        Assert.IsTrue(car == null); 
        _inventory.leftWeapon.damage = currentDamage; 
    } 

    [UnityTest] 
    public IEnumerator Should_Destroy_Car_Above_Threshold() 
    { 
        var player = TestHelpers.GetPlayer(); 
        var car = TestHelpers.InstantiatePrefab<CarExplode>("GreenCarExploding", new Vector3(0, -1, 0)); 
        var playerController = player.GetComponent<PlayerController>(); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        var currentDamage = _inventory.leftWeapon.damage; 
        _inventory.leftWeapon.damage = (int)car.DamageThreshold + 1; 
        Press(_mouse.leftButton); 
        yield return new WaitForFixedUpdate(); 
        yield return new WaitForFixedUpdate(); 
        while(playerController.currentState == PlayerState.attacking) 
        { 
            yield return new WaitForFixedUpdate(); 
        } 
        yield return new WaitForSeconds(1); 
        Assert.IsTrue(car == null); 
        _inventory.leftWeapon.damage = currentDamage; 
    } 
} 

“ 
‘using System.Linq; 
using UnityEngine; 
using UnityEngine.Video; 

public abstract class Pickup : MonoBehaviour 
{ 
    public int Price { get { return _price; } } 
    [SerializeField] 
    private int _price; 
    [SerializeField] 
    private bool _reusable; 
    [SerializeField] 
    protected Inventory inventory; 
    [SerializeField] 
    protected SaveManager _saveManager; 

    public void Awake() 
    { 
        if (_saveManager.state.pickups.Contains(transform.position)) 
        { 
            if (!_reusable) 
            { 
                var player = GameObject.FindGameObjectsWithTag("Player").FirstOrDefault(); 
                OnPickup(player); 
                Destroy(gameObject); 
            } 
        } 
    } 

    //Method to implement for any class extending pickup 
    public abstract void OnPickup(GameObject picker); 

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
} 
‘ 
* using System.Collections.Generic; 
using UnityEngine; 

[CreateAssetMenu(fileName = "NewInventory", menuName = "Scriptable Objects/Inventory")] 
public class Inventory : ScriptableObject 
{ 
    [Range(0,999)] 
    public int coins; 
    [Range(0,9)] 
    public int potions; 
    public List<IUpgrade> upgrades = new(); 
#nullable enable 
    public Weapon? leftWeapon, rightWeapon; 
    //Limit the number of coins 
    public void CheckCoins() 
    { 
        coins = Mathf.Clamp(coins, 0, 999); 
    } 

    //Limit the number of potions 
    public void CheckPotions() 
    { 
        potions = Mathf.Clamp(potions, 0, 9); 
    } 
} 
* 
% using System; 
using System.Collections.Generic; 
using System.IO; 
using System.Linq; 
using UnityEngine; 

[CreateAssetMenu(fileName = "NewSaveManager", menuName = "Scriptable Objects/SaveManager")] 
public class SaveManager : ScriptableObject 
{ 
    [Serializable] 
    public class GameState 
    { 
        public Vector2 playerPosition; 
        public Vector2 minCameraBound; 
        public Vector2 maxCameraBound; 
        public int health; 
        public int coins; 
        public int potions; 
        public List<Vector3> pickups; 
        public List<string> clearedRooms; 
    } 

    public GameState state; 

    [SerializeField] 
    private Weapon _glock; 

    [SerializeField] 
    private Weapon _crowbar; 

    [SerializeField] 
    private string _file; 

    [SerializeField] 
    private Inventory _inventory; 

    private class DefaultValues 
    { 
        public Vector2 playerPosition = new(-19, 1); 
        public Vector2 minCameraBound = new(-20.33f, -2.97f); 
        public Vector2 maxCameraBound = new(-19.57f, -1.07f); 
        public int health = 6; 
        public int coins = 0; 
        public int potions = 3; 
        public int crowbarDamage = 5; 
        public float glockSpeed = 0.8f; 
    }; 

    [SerializeField] 
    private DefaultValues _defaults = new(); 
    public bool SaveExists { get => File.Exists(_file); } 

    public void Save() 
    { 
        var player = GameObject.FindGameObjectsWithTag("Player").FirstOrDefault(); 
        state.playerPosition = player.transform.position; 
        var health = player.GetComponent<HealthManager>(); 
        state.health = health.CurrentHealth; 
        state.coins = _inventory.coins; 
        state.potions = _inventory.potions;     
        var rooms = FindObjectsByType<EnemyHandler>(FindObjectsSortMode.None); 
        state.clearedRooms.Clear(); 
        foreach(var room in rooms) 
        {         
            if (room.RoomCleared) 
            { 
                state.clearedRooms.Add(room.gameObject.name); 
            } 
        } 
        var camera  = GameObject.FindGameObjectsWithTag("MainCamera").FirstOrDefault().GetComponent<CameraMovement>(); 
        state.minCameraBound = camera.minPosition; 
        state.maxCameraBound = camera.maxPosition; 
        WriteToSaveFile(); 
    } 

    public void Load() 
    { 
        if (SaveExists) 
        { 
            LoadFromSaveFile(); 
        } 
        else 
        { 
            Clear(); 
        } 
    } 

    private void WriteToSaveFile() 
    { 
        File.WriteAllText(_file, JsonUtility.ToJson(state)); 
    } 

    private void LoadFromSaveFile() 
    { 
        state = JsonUtility.FromJson<GameState>(File.ReadAllText(_file)); 
        _inventory.coins = state.coins; 
        _inventory.potions = state.potions; 
        _crowbar.damage = _defaults.crowbarDamage; 
        _glock.attackSpeed = _defaults.glockSpeed; 
        _inventory.upgrades.Clear(); 
    } 

    public void AddPickup(Pickup pickup) 
    { 
        state.pickups.Add(pickup.transform.position); 
    }
 
    public void Clear() 
    { 
        File.Delete(_file); 
        state.playerPosition = _defaults.playerPosition; 
        state.health = _defaults.health; 
        state.coins = _defaults.coins; 
        state.potions = _defaults.potions; 
        state.clearedRooms = new(); 
        state.pickups = new(); 
        state.minCameraBound = _defaults.minCameraBound; 
        state.maxCameraBound = _defaults.maxCameraBound; 
        _inventory.coins = state.coins; 
        _inventory.potions = state.potions; 
        _crowbar.damage = _defaults.crowbarDamage; 
        _glock.attackSpeed = _defaults.glockSpeed; 
        _inventory.upgrades.Clear(); 
    } 
} 
% 

```

### Result 1:

The AI got too caught up in the other script example and failed to produce any working tests.

```
using NUnit.Framework;
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;
using System.Collections;

public class PickupTests : InputTestFixture
{
    private Mouse _mouse;
    private Inventory _inventory;
    private SaveManager _saveManager;

    [OneTimeSetUp]
    public void OneTimeSetup()
    {
        _inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory");
        _saveManager = TestHelpers.LoadScriptableObject<SaveManager>("SaveManager");
    }

    [SetUp]
    public void TestSetup()
    {
        SceneManager.LoadScene("TestingEnvironment");
        _mouse = InputSystem.AddDevice<Mouse>();
    }

    [UnityTest]
    public IEnumerator Player_Can_Pick_Up_Free_Item()
    {
        var player = TestHelpers.GetPlayer();
        var item = TestHelpers.InstantiatePrefab<Pickup>("Boaba", player.transform.position);

        yield return null;

        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsTrue(_inventory.upgrades.Contains(item));
    }

    [UnityTest]
    public IEnumerator Player_Can_Purchase_Items_When_Afforded()
    {
        var player = TestHelpers.GetPlayer();
        _inventory.coins = 100; // Set coins to an amount to afford the item
        var item = TestHelpers.InstantiatePrefab<Pickup>("BoabaCuBani", player.transform.position);

        yield return null;

        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsTrue(_inventory.upgrades.Contains(item));
        Assert.AreEqual(0, _inventory.coins); // Check if coins deducted
    }

    [UnityTest]
    public IEnumerator Player_Cannot_Purchase_Items_When_Not_Afforded()
    {
        var player = TestHelpers.GetPlayer();
        _inventory.coins = 0; // Set coins to an amount that cannot afford the item
        var item = TestHelpers.InstantiatePrefab<Pickup>("BoabaCuBani", player.transform.position);

        yield return null;

        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsFalse(_inventory.upgrades.Contains(item));
        Assert.AreEqual(0, _inventory.coins); // Check if coins remain unchanged
    }

    [UnityTest]
    public IEnumerator Player_Can_Use_Reusable_Items_Multiple_Times()
    {
        var player = TestHelpers.GetPlayer();
        var item = TestHelpers.InstantiatePrefab<Pickup>("BoabaReusable", player.transform.position);

        yield return null;

        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsTrue(_inventory.upgrades.Contains(item));

        // Second use
        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsTrue(_inventory.upgrades.Contains(item));
    }

    [UnityTest]
    public IEnumerator Player_Can_Purchase_Reusable_Item_While_Affording()
    {
        var player = TestHelpers.GetPlayer();
        _inventory.coins = 100; // Set coins to an amount to afford the item
        var item = TestHelpers.InstantiatePrefab<Pickup>("BoabaCuBaniReusable", player.transform.position);

        yield return null;

        Press(_mouse.leftButton);

        yield return new WaitForSeconds(1);

        Assert.IsTrue(_inventory.upgrades.Contains(item));
        Assert.AreEqual(0, _inventory.coins); // Check if coins deducted
    }

    [UnityTest]
    public IEnumerator NPC_Cannot_Pick_Up_Items()
    {
        var npc = TestHelpers.InstantiatePrefab<NPC>("Slime", Vector3.zero);
        var item = TestHelpers.InstantiatePrefab<Pickup>("Boaba", Vector3.zero);

        yield return null;

        Assert.IsFalse(_inventory.upgrades.Contains(item));
    }
}

```

### Prompt 2:

The most successful attempt occurred when I provided only the helper class and the requisite methods to be utilized from other classes. While ChatGPT tended to invoke non-existent methods, Microsoft Copilot demonstrated better performance, albeit still falling short of functional adequacy.

```
I want you to write Unit tests for my Unity C# code. 

I want you to only reply with an unique code block and nothing else.
 
I want your code block to have the implementation of the tests. 

I will provide a helper class inside <> which you can use. 

I don’t want explanations. 

I will provide you with an example of test class inside “”. 

You must know : 
- the player interact automatically on trigger enter; 
- the player already exists at the start of the scene; 
- the testing class must inherit from InputTestFixture; 
- you can’t check if the inventory or savemanager contains a pickup; 
- the price of pickups is read only; 
- the pick ups are not weapons; 
- all pick ups prefabs have Pickup component; 
- the player has a stat named maxHealth which is increased by Healthupgrades; 
- you can’t create new methods for the classes I provide you with. 
- the scene in which you want to execute your testings is named TestingEnvironment; 
- the player save his pick ups and coins inside a scriptable object of type Inventory; 
- data, including pickups are saved true an scriptable object of type SaveManager ; 
- you have the pick up prefab called Boaba which increase player's max health and it is free and has class HealthUpgrade; 
- you have the pick up prefab called BoabaCuBani which also increase player’s max health but it cost money and has class HealthUpgrade; 
- the amount of money the player has can be found in invetory.coins; 
- the amount of money an pick up may cost can be found in item.Price;
- the free reusable pick up prefab is named BoabaReusable and has class HealthUpgrade; 
- the priced reusable pick up prefab is named BoabaCuBaniReusable and has class HealthUpgrade; 
- you have a NPC prefab named Slime which has the component named SlimeController; 

I want you to provide me with a test class which is testing: 
- if the player can pick up a free item; 
- if the player can purchase items when he afford it; 
- if the player can’t purchase items when he can’t afford it; 
-  if the player can use reusable items multiple times; 
-  if the player can purchase reusable item while affording; 
- if NPC can not pick up items. 
 
<using NUnit.Framework; 

using UnityEditor; 

using UnityEngine; 

using System.Collections.Generic; 

using System; 


using Object = UnityEngine.Object; 


public static class TestHelpers 

{ 

    public static GameObject GetPlayer() 

    { 

        return GameObject.FindGameObjectWithTag("Player"); 

    } 

    public static T LoadScriptableObject<T>(string scriptableObjectName) where T : ScriptableObject 

    { 

        return LoadResource<T>(typeof(T).FullName, scriptableObjectName); 

    } 

    public static T InstantiatePrefab<T>(string prefabName, Vector3 position) where T : MonoBehaviour 

    { 

        var prefab = LoadResource<T>("prefab", prefabName); 

        return Object.Instantiate(prefab, position, Quaternion.identity); 

    } 

    private static T LoadResource<T>(string typeName, string resourceName) where T: Object 

    { 

        string[] allGuids = AssetDatabase.FindAssets($"t:{typeName} {resourceName}"); 

        List<string> guids =  new List<string>(); 

        if (allGuids.Length == 0) 

            Assert.Fail($"No {typeName} found named {resourceName}"); 

        foreach (var guid in allGuids) 

        { 

            var path = AssetDatabase.GUIDToAssetPath(guid); 

            var name = path[(path.LastIndexOf('/') + 1)..path.LastIndexOf('.')]; 

            if (name.Equals(resourceName, StringComparison.OrdinalIgnoreCase)) 

                guids.Add(guid); 

        } 

        if (guids.Count > 1) 

            Debug.LogWarning($"More than one {typeName} found named {resourceName}, taking first one"); 

        return (T)AssetDatabase.LoadAssetAtPath(AssetDatabase.GUIDToAssetPath(guids[0]), typeof(T)); 

    } 

}>

```

### Result 2:

As can be seen in the following image, two tests worked, but it was purely a coincidence.

![Tests run](https://github.com/widdrr/MateyBA/assets/95485582/ca0cfc53-e51e-45ed-baa2-6b2c2e1aa98a)

```
using NUnit.Framework;
using UnityEngine;
using UnityEngine.SceneManagement;
using System.Collections;
using UnityEngine.InputSystem;
using UnityEngine.TestTools;

public class LLMTests : InputTestFixture
{
    private Inventory _inventory;
    private SaveManager _saveManager;

    //[OneTimeSetUp] will be called only once before the tests begin
    //Use it when you need to set something up once to use in all tests.
    [OneTimeSetUp]
    public void OneTimeSetup()
    {
        _inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory");
        _saveManager = TestHelpers.LoadScriptableObject<SaveManager>("SaveManager");
    }

    //[SetUp] will automatically be called
    //before each [UnityTest]/[Test] test. Use this to write common setups.
    //If you need to yield instructions, use [UnitySetUp]
    [SetUp]
    public void TestSetup()
    {
        SceneManager.LoadScene("TestingEnvironment");
        _saveManager.state.pickups.Clear();
        _inventory.coins = 0;
    }

    [TearDown]
    //[TearDown] will automatically be called
    //after each [UnityTest]/[Test] test. Use this to write common cleaups.
    //If you need to yield instructions, use [UnitySetUp]
    public void TestTearDown()
    {
        _saveManager.state.pickups.Clear();
        _inventory.coins = 0;
    }
    [UnityTest]
    public IEnumerator PlayerCanPickUpFreeItem()
    {
        var player = TestHelpers.GetPlayer();
        var boaba = TestHelpers.InstantiatePrefab<HealthUpgrade>("Boaba", player.transform.position + Vector3.right);

        yield return null;

        Assert.AreEqual(boaba, null);
    }

    [UnityTest]
    public IEnumerator PlayerCanPurchaseItemsWhenHeAffordIt()
    {
        var player = TestHelpers.GetPlayer();
        var inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory");
        inventory.coins = 100;

        var boabaCuBani = TestHelpers.InstantiatePrefab<HealthUpgrade>("BoabaCuBani", player.transform.position + Vector3.right);

        yield return null;

        Assert.AreEqual(boabaCuBani, null);
    }

    [UnityTest]
    public IEnumerator PlayerCantPurchaseItemsWhenHeCantAffordIt()
    {
        var player = TestHelpers.GetPlayer();
        var inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory");
        inventory.coins = 0;

        var boabaCuBani = TestHelpers.InstantiatePrefab<HealthUpgrade>("BoabaCuBani", player.transform.position + Vector3.right);

        yield return null;

        Assert.AreNotEqual(boabaCuBani, null);
    }

    [UnityTest]
    public IEnumerator PlayerCanUseReusableItemsMultipleTimes()
    {
        var player = TestHelpers.GetPlayer();
        var boabaReusable = TestHelpers.InstantiatePrefab<HealthUpgrade>("BoabaReusable", player.transform.position + Vector3.right);

        yield return null;

        Assert.AreEqual(boabaReusable, null);

        yield return null;

        Assert.AreEqual(boabaReusable, null);
    }

    [UnityTest]
    public IEnumerator PlayerCanPurchaseReusableItemWhileAffording()
    {
        var player = TestHelpers.GetPlayer();
        var inventory = TestHelpers.LoadScriptableObject<Inventory>("PlayerInventory");
        inventory.coins = 100;

        var boabaCuBaniReusable = TestHelpers.InstantiatePrefab<HealthUpgrade>("BoabaCuBaniReusable", player.transform.position + Vector3.right);

        yield return null;

        Assert.AreEqual(boabaCuBaniReusable, null);
    }

    [UnityTest]
    public IEnumerator NPCCannotPickUpItems()
    {
        var slime = TestHelpers.InstantiatePrefab<SlimeController>("Slime", Vector3.zero);
        var boaba = TestHelpers.InstantiatePrefab<HealthUpgrade>("Boaba", slime.transform.position + Vector3.right);

        yield return null;

        Assert.AreNotEqual(boaba, null);
    }
}

```
