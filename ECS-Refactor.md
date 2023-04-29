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
  * PlayerController - Controls and Animation
  * EnemyAI - Enemy decision making
  * HealthManager - Taking damage properly
  * KnockbackManager - Taking knockback properly
  * InvulnerabilityManager - Invulnerability after getting hit
* Message System ideas:
  * ~~"Direct calls" through public methods~~
  * Unity UI's Message System
  * ~~Custom Signal System using UnityEvent~~

All components implement certain MessageHandler interfaces:
* Health, Knockback and Invulnerability all implement IOnHitSubscriber
* When a hurtbox detects a hitbox, it checks the tags and sends a corresponding message to the target. 

# Process
## We tried using AI text-generation (ChatGPT) to help the refactoring process.

### Prompt:
I have the following Unity script:
```c#
using System.Collections;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.Diagnostics;
using System.Security.Cryptography;
using System.Threading;
using UnityEngine;

public enum PlayerState
{
    idle,
    moving,
    attacking,
    staggered,
}

public class PlayerController : MonoBehaviour
{

    public float speed;
    public float knockbackAmount;

    private PlayerState currentState;
    private Rigidbody2D playerRigidbody;
    private Vector3 change;
    private Animator animator;
    private HealthManager healthManager;
    void Start()
    {
        animator = GetComponent<Animator>();
        playerRigidbody = GetComponent<Rigidbody2D>();
        healthManager = GameObject.Find("HealthContainers").GetComponent<HealthManager>();

        //We want the player to face the camera by default
        animator.SetFloat("moveX", 0);
        animator.SetFloat("moveY", -1);
    }

    //This works better in Update than it does in FixedUpdate
    void Update()
    {
        if (Input.GetButtonDown("Attack") && currentState != PlayerState.attacking)
        {
            StartCoroutine(AttackSequence());
        }
    }

    void FixedUpdate()
    {
        change = Vector3.zero;
        //If the user uses a movement key, the value will change accordingly based on the axis. It can have 3 values (1,0,-1).
        change.x = Input.GetAxisRaw("Horizontal");
        change.y = Input.GetAxisRaw("Vertical");

        //Call the function to update the animation.
        if (currentState == PlayerState.idle || currentState == PlayerState.moving)
        {
            UpdateAnimationAndMove();
        }
    }

    void UpdateAnimationAndMove()
    {
        //We check if we have a movement input, if we do we change the position of the character.
        if (change != Vector3.zero)
        {
            MoveCharacter();
            change.x = Mathf.Round(change.x);
            change.y = Mathf.Round(change.y);
            animator.SetFloat("moveX", change.x);
            animator.SetFloat("moveY", change.y);
            animator.SetBool("moving", true);
            currentState = PlayerState.moving;
        }
        else
        {
            animator.SetBool("moving", false);
            currentState = PlayerState.idle;
        }
    }

    //This coroutine gets called when attacking:
    //we set our state to attacking and begin the attack animation
    //we wait for 1 frame, then disable the animation flag (otherwise it would infinitely repeat the first frame)
    //we then wait 0.4s before returning to idle
    IEnumerator AttackSequence()
    {
        currentState = PlayerState.attacking;
        animator.SetBool("attacking", true);
        yield return null;

        animator.SetBool("attacking", false);
        yield return new WaitForSeconds(0.32f);

        currentState = PlayerState.idle;

    }

    public virtual void TakeDamage(Vector3 hitDirection, int damage = 0)
    {
        healthManager.SubtractHealth(damage);

        currentState = PlayerState.staggered;

        change = Vector3.zero;
        Vector2 knockbackDireciton = transform.position - hitDirection;
        playerRigidbody.AddForce(knockbackDireciton.normalized * knockbackAmount, ForceMode2D.Impulse);

        StartCoroutine(StopKnockback(0.3f));
    }

    protected IEnumerator StopKnockback(float seconds)
    {
        yield return new WaitForSeconds(seconds);

        playerRigidbody.velocity = Vector3.zero;
        currentState = PlayerState.idle;
    }


    //Moves the RigidBody according to the change vector
    void MoveCharacter()
    {
        playerRigidbody.MovePosition(
          transform.position + change.normalized * speed * Time.deltaTime
            );
    }
}
```

Refactor it into the following components:
  * PlayerController - Controls and Animation
  * HealthManager - Taking damage properly
  * KnockbackManager - Taking knockback properly
The components should not communicate to each other.


All components should implement IOnHitSubscriber:
```c#
using UnityEngine;
using UnityEngine.EventSystems;

public interface IOnHitSubscriber : IEventSystemHandler
{
    void OnHit(OnHitPayload payload);
}

public class OnHitPayload
{
    public int damage;
    public Vector3 position;
}
```