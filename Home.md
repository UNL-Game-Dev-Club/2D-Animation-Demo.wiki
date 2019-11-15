Welcome to the 2D-Animation-Demo wiki!

1. Go to Assets -> Sprites -> Player
2. For all sprites/spritesheets in this folder:
* Change Texture Type to "Sprite (2D and UI)."
* Change Pixels Per Unit to 16.
* If there are multiple sprites in a spritesheet, change Sprite Mode to "Multiple."
3. For each spritesheet:
* Click on the Sprite Editor to edit the spritesheet.
* Click on Slice, then when the window opens change the pivot to "Bottom," for the "idle" spritesheet.
* Click on the Slice button, then click on Apply.
4. Grab the "idle" spritesheet and drag it onto the scene. This will create an animation for it.
5. The animation name will default to "idle." Let's change this to "PlayerAnimationController"
6. Try running the game by clicking on the play button.
7. Notice how the animation works but it doesn't seem quite right.
8. Go to the PlayerAnimationController and change the Speed to 0.5.
9. Replace the Player sprite with "idle_0" and edit the collider to fit the sprite.
10. Move the Player to a sensible location on top of the building so that she's not floating in midair.
11. Now we can add more animations!
(Edit from here down!)
12. Create run animation by grabbing the spritesheet "run" and dragging it into the scene.
13. When you let go, it will ask you to save it, so save it in Assets -> Animations under PlayerRunRight.
14. This will create a new animation controller, but we can delete this since we already have an animation controller.
15. Next, we can go back to the original PlayerAnimationController and drag the PlayerRunRight animation to it.
16. Now we can add transitions.
17. Right click on the PlayerRunRight animation node to create a transition.
18. Make transitions from PlayerRunRight to PlayerIdle and from PlayerIdle to PlayerRunRight.
19. Now go to Parameters, and click on the "+" to add a Trigger.
20. Name the trigger "RightKeyPress."
21. Make two more Triggers called "LeftKeyPress" and "NoKeyPress."
22. Now open up the CharacterController2DScript from Assets -> Scripts.
23. Add the following code to instantiate the Animator and Sprite Renderer next to the other variables:

```cs
private Animator animator;
private SpriteRenderer sRender;
```

24. Add the following code in Awake

```cs
animator = gameObject.GetComponent<Animator>();
sRender = gameObject.GetComponent<SpriteRenderer>();
``

25. Add the following code in Update

```cs
        if (moveInput != 0)
        {
            velocity.x = Mathf.MoveTowards(velocity.x, speed * moveInput, walkAcceleration * Time.deltaTime);
            if(moveInput > 0)
            {
                animator.SetTrigger("RightKeyPress");
            } 
            else
            {
                animator.SetTrigger("LeftKeyPress");
                sRender.flipX = true;
            }
        }
        else
        {
            velocity.x = Mathf.MoveTowards(velocity.x, 0, groundDeacceleration * Time.deltaTime);
            sRender.flipX = false;
            animator.SetTrigger("NoKeyPress");
        }
```
26. Update transition from PlayerIdle to PlayerRunRight to include the parameter "RightKeyPress."
27. Update transition from PlayerRunRight to PlayerIdle to include the parameter "NoKeyPress."
28. Create a new state and add PlayerRunRight to Motion in the Inspector for the new state. Name the new state RunPlayerLeft.
29. Create the transitions from PlayerIdle to PlayerRunLeft and include the parameter "LeftKeyPress."
30. Create the transitions from PlayerRunLeft to PlayerIdle and include the parameter "NoKeyPress."
30. Also create transitions between PlayerRunLeft and PlayerRunRight and include the appropriate parameters.
31. Make sure that for each transition to uncheck the HasExitTime and drag the transition to make it 0 or by changing the settings in HasExitTime to set Transition = 0.