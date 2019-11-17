Welcome to the 2D-Animation-Demo wiki!
1. Clone or download the repository from https://github.com/UNL-Game-Dev-Club/2D-Animation-Demo.git
2. Create your own branch from master. Do not commit to master.
3. Once the repository is cloned, we can start with the Player animations!
4. Go to Assets -> Sprites -> Player
5. For the "idle," "run," and "jump" spritesheets in this folder, go through these steps one at a time:
* Change Texture Type to "Sprite (2D and UI)."
* Change Pixels Per Unit to 16.
* Change the Filter Mode to Point.
* Change Sprite Mode to "Multiple."
* Click on the Sprite Editor to edit the spritesheet.
* Click on Slice, then when the window opens change the pivot to "Bottom."
* Click on the Slice button, then click on Apply.
6. Grab the "idle" spritesheet and drag it onto the Scene View on top of the first building. This will create an animation for it.
7. Unity will ask you to save the animation. Create and new folder under Assets called "Animations" and save the animation there. You can name it "PlayerIdle." The animation controller name will default to "idle_0." Let's change this to "PlayerAnimationController."
8. Try running the game by clicking on the play button.
9. Notice how the animation works but it doesn't seem quite right.
10. Go to the PlayerAnimationController and change the Speed for the idle state to 0.5.
11. Replace the Player sprite with "idle_0" and edit the collider to fit the sprite.
12. Move the Player to a sensible location on top of the building so that she's not floating in midair.
13. Add an Animator to the player and set the Controller to be the PlayerAnimationController. Since we added the animation to the Player, we can delete the other animation from the Scene. Now we can add more animations!
14. Create the run right animation by grabbing the spritesheet "run" and dragging it into the scene.
15. When you let go, it will ask you to save it, so save it in Assets -> Animations under PlayerRunRight.
16. This will create a new animation controller called "run_0," but we can delete this since we already have an animation controller.
17. Next, we can go back to the original PlayerAnimationController and drag the PlayerRunRight animation to it.
18. Now we can add transitions.
19. Right click on the PlayerRunRight animation state to create a transition.
20. Make transitions from PlayerRunRight to PlayerIdle and from PlayerIdle to PlayerRunRight.
21. Now go to Parameters, and click on the "+" to add a Trigger.
22. Name the trigger "RightKeyPress."
23. Make two more Triggers called "LeftKeyPress" and "NoKeyPress."
24. Now open up the CharacterController2DScript from Assets -> Scripts.
25. Add the following code to instantiate the Animator and Sprite Renderer next to the other variables:

```cs
private Animator animator;
private SpriteRenderer sRender;
```

26. Add the following code in Awake

```cs
animator = gameObject.GetComponent<Animator>();
sRender = gameObject.GetComponent<SpriteRenderer>();
```

27. Modify the following code in Update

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
28. Update transition from PlayerIdle to PlayerRunRight to include the parameter "RightKeyPress."
29. Update transition from PlayerRunRight to PlayerIdle to include the parameter "NoKeyPress."
30. Create a new state and add PlayerRunRight to Motion in the Inspector for the new state. Name the new state RunPlayerLeft.
31. Create the transitions from PlayerIdle to PlayerRunLeft and include the parameter "LeftKeyPress."
32. Create the transitions from PlayerRunLeft to PlayerIdle and include the parameter "NoKeyPress."
33. Also create transitions between PlayerRunLeft and PlayerRunRight and include the appropriate parameters.
34. The transition to PlayerRunLeft should include the parameter "LeftKeyPress" and the transition to PlayerRunRight should include the parameter "RightKeyPress."
35. Make sure that for each transition between PlayerIdle, PlayerRunLeft and PlayerRunRight to uncheck the HasExitTime and drag the transition to make it 0 or by changing the settings in HasExitTime to set Transition = 0.
36. Now we can add the animations for jumping!
37. Drag the "jump" spritesheet onto the scene to get the jump animations.
38. Save it in Assets -> Animations under the name "PlayerJump."
39. This will create a PlayerJump animation and a "jump" animation controller.
40. Drag the PlayerJump animation into the PlayerAnimationController and delete the "jump" animation controller.
41. Place the PlayerJump state in the center of the triangle between PlayerIdle, PlayerRunRight and PlayerRunLeft.
42. Add transitions to and from PlayerIdle, PlayerRunRight and PlayerRunLeft.
43. For all the transitions to PlayerJump, set Transition to 0 and uncheck the HasExitTime.
44. For all the transitions from PlayerJump, drag the Transition time to be from 0 to 0.5 and keep HasExitTime checked. This will ensure the player has enough time to complete the jump animation.
45. Go to parameters, and add a Trigger called "SpaceKeyPress."
46. For all the transitions to PlayerJump, add the parameter "SpaceKeyPress."
47. For all the transitions from PlayerJump, add the parameter "NoKeyPress."
48. Now open up the CharacterController2DScript from Assets -> Scripts.
49. Add the following code to the Update method:

```cs
  if (Input.GetButtonDown("Jump"))
            {
                animator.SetTrigger("SpaceKeyPress");
                velocity.y = Mathf.Sqrt(2 * jumpHeight * Mathf.Abs(Physics2D.gravity.y));
            }
```
50. Now your character should be able to jump! Try it out!
51. Next let's animate a turret.
52. Locate the turret sprite in Sprites -> Enemies -> Turret.
53. Select it, change the texture type to Sprite, and set the Filter Mode to Point.
54. Set the Sprite Mode to Multiple, and the Pixels Per Unit to 16.
55. Open the Sprite Editor to begin splicing it.
56. Click on the Slice menu.
57. Change the type to "Grid by cell count."
58. Set the Number of Columns to 6 and the Pivot to Bottom.
59. Click Slice and Apply then close out of the window.
60. Drag the turret sprite into the scene to create an animation.
61. Save the animation in Assets -> Animations as "Turret."
62. In the hierarchy for the scene, rename the new GameObject "Turret" and drag it into the Prefabs folder.
63. Create a few of the turrets around the scene by dragging them onto the scene from the Prefabs folder.
64. For the finishing touch, we'll create an animated banner!
65. Navigate to Assets -> Sprites -> Environment -> Animated Props and select the tilted-banner.
66. Change the texture type to Sprite, and set the Filter Mode to Point.
67. Set the Sprite Mode to Multiple, and the Pixels Per Unit to 16.
68. Open the Sprite Editor to begin splicing it.
69. Open the Slice menu, leave all the options default and click Slice.
70. Close out of the window and click save if it asks you.
71. Drag the sprite into the scene to create an animation.
72. Save it in the animations folder and name it "Banner"
73. Rename the new GameObject "Banner" and drag it into the Prefabs folder.
74. Create a few of the banners around the scene by dragging them onto the scene from the Prefabs folder.
75. Congratulations on completing the 2D Animation Demo! Feel free to implement more animations on your own. 😄 👍 