Welcome to the 2D-Animation-Demo wiki! 
1. Navigate to [https://github.com/UNL-Game-Dev-Club/2D-Animation-Demo.git](https://github.com/UNL-Game-Dev-Club/2D-Animation-Demo.git) on your browser
2. Clone or download the repository
3. Once the repository is cloned, we can start with the Player animations after opening it in Unity (version 2019.2+). Open the scene "SampleScene" in the folder Assets -> Scenes. If the view is in 3D mode, click on the 2D button in the the upper right corner of the Scene View.
![](https://i.gyazo.com/673550103808edbbde2b795808cf367b.png)
4. In the folder view, go to Assets -> Sprites -> Player
5. Select the "idle" sheet and go through these steps one at a time:
    * In the inspector, change Texture Type to "Sprite (2D and UI)."
    * Change Sprite Mode to "Multiple."
    * Change Pixels Per Unit to 16.
    * Change the Filter Mode to Point.
    * Click on "Sprite Editor" button to edit the spritesheet, a new window will pop up.
    * Click on Slice menu button in the upper left corner, then when the settings window opens, change the pivot to "Bottom."
    * Click on the Slice button within the menu, then click on Apply in the upper right corner of the sprite editor.
![](https://i.gyazo.com/7a634b1994f9b6e71f28677a34538371.png)
6. Select the "run" sheet and go through the same steps as above.
7. Select the "jump" sheet and go through the same steps as above.
8. Grab the now sliced "idle" spritesheet in the file view and drag it onto the Scene View Window on top of the first building. This will create an animation for it.
9.  Unity will ask you to save the animation. Create a new folder under Assets called "Animations" and save the animation there. It will create both an animation and animation controller. You can name it "PlayerIdle." The animation controller name will default to "idle_0." Let's change this to "PlayerAnimationController" in the animations folder.
![](https://i.gyazo.com/0fab06fed4fde762b831193178c81343.png)
10. Try running the game by clicking on the play button. Notice how the animation works but it doesn't seem quite right?
11. Go to the PlayerAnimationController, select the "PlayerIdle" animation state in the middle, and under the inspector, change the Speed to 0.5. This will make the animation cycle at half the speed.
![](https://i.gyazo.com/93bd65cccc9b473fac43ef79b8be7ea2.png)
12. Now we want to give the idle animation we created to the Player object.
    * Go back to the scene view.
    * Select the currently green player object "Player" in the hierarchy. Under the sprite renderer in the inspector, replace the "Player" sprite with "idle" from Assets -> Sprites -> Player by dragging the frame "idle_0" from the "idle" sprite on top of the previously named "Player" sprite.
    * Then edit the collider (green outline) to fit the sprite. This can be done by clicking on "Edit Collider" under the Box Collider 2D section in the inspector and dragging the edges of the green box to fit the player. We find an offset of (0, 1.5) and a size of (1.1, 3) to be sufficient.
    * Go to Assets -> Animations and click and drag the PlayerAnimationController into the player's components in the inspector.
![](https://i.gyazo.com/0f31ec7eee3496ecaccc7af6201b7a39.png)
13. Now that the player object as the animation and sprite we wanted, we can delete the "idle_0" animation object from the scene by selecting it in the hierarchy and hitting the delete key.
14. Move the Player to a sensible location on top of the building so that she's not floating in midair. Now we can add more animations!
15. Create the run right animation by grabbing the spritesheet "run" from Assets -> Sprites -> Player and dragging it into the scene.
16. When you let go, it will ask you to save it, so save it in Assets -> Animations as "PlayerRunRight."
17. This will create a new animation controller called "run_0" in the Animations folder, but we can delete this since we already have an animation controller. You can also delete the "run_0" animation from the hierarchy.
18. Next, open the PlayerAnimationController by double-clicking it. Drag the PlayerRunRight animation into the animation grid. This will create a new animation state in the controller.
![](https://i.gyazo.com/b4212d7492b6746fc7dc26c373c0fbfe.png)
19. Now we can add transitions.
20. Right click on the PlayerRunRight animation state and select "Make Transition." This will allow you to click on another state to link a transition between them.
21. Make transitions from PlayerRunRight to PlayerIdle and from PlayerIdle to PlayerRunRight.
![](https://i.gyazo.com/6e5d89bebf70e46a1e87a6829adf9fa4.png)
22. Now we need triggers to make the transitions happen under certain conditions. On the upper left corner of the animator window, select the Parameters tab (next to layers), and click on the "+", and click Trigger.
23. Name the trigger "RightKeyPress".
24. Make two more Triggers called "LeftKeyPress" and "NoKeyPress". 
![](https://i.gyazo.com/1f98979075efd2f4ac55b028f55dc6f9.png)
25. Now that we have triggers, we need to code them so that animations will trigger when we press certain keys.
26. Open up the CharacterController2DScript from Assets -> Scripts.
27. Modify the script as follows:
    
Add the following code to instantiate the Animator and Sprite Renderer objects so that we can reference them and control them from code. This can be added next to the other private variables near the top of the code:

```cs
private Animator animator;
private SpriteRenderer spriteRenderer;
```

Add the following code in Awake so that the references for the animator and rendered are made:

```cs
animator = gameObject.GetComponent<Animator>();
spriteRenderer = gameObject.GetComponent<SpriteRenderer>();
```

Modify the following code in Update:

```cs
if (moveInput != 0)
    velocity.x = Mathf.MoveTowards(velocity.x, speed * moveInput, walkAcceleration * Time.deltaTime);
else
    velocity.x = Mathf.MoveTowards(velocity.x, 0, groundDeacceleration * Time.deltaTime);
```
to

```cs
if (moveInput != 0)
{
    velocity.x = Mathf.MoveTowards(velocity.x, speed * moveInput, walkAcceleration * Time.deltaTime);
    // Right arrow key
    if(moveInput > 0)
    {
        // Set the current trigger to RightKeyPress
        animator.SetTrigger("RightKeyPress");
    } 
    // Left arrow key
    else
    {
        animator.SetTrigger("LeftKeyPress");
        // This allows us to reuse the same "right" animations
        // for left movement by telling the renderer to flip
        // on the x-axis
        spriteRenderer.flipX = true;
    }
}
else
{
    velocity.x = Mathf.MoveTowards(velocity.x, 0, groundDeacceleration * Time.deltaTime);
    // If there's no arrow key input, make sure the sprites
    // are rendered normally
    spriteRenderer.flipX = false;
    // Set the current trigger to NoKeyPress
    animator.SetTrigger("NoKeyPress");
}
```

28. Now that we gave our triggers some code we need to go back to the animation controller and give our transitions these triggers.
29. In the animation controller, select the transition from PlayerIdle to PlayerRunRight and in the inspector, click the plus button under "Conditions" and include the parameter "RightKeyPress." This will tell the animator to transition to the next state given the parameter is triggered.
30. Now that we have a condition, we need to make sure that the transition is instant and has no exit time since we want the animation to change the moment a keypress is given. In the inspector, uncheck "HasExitTime" and select the settings dropdown right above the timeline and set the "Transition Duration" parameter to 0.
![](https://i.gyazo.com/39e9069434218f4db98546d400f4edde.png)
31. Update the transition from PlayerRunRight to PlayerIdle to include the parameter "NoKeyPress" using the same previous two steps. Once again, uncheck "Has Exit Time" and set the Transition Duration to 0.
![](https://i.gyazo.com/094024f04f35d722ff929d49cbb30e85.png)
32. Now we need to create a new state for running left.
33. Right click PlayerRunRight and copy it. Right click elsewhere and paste it.
34. Rename the new state in the inspector as PlayerRunLeft.
![](https://i.gyazo.com/b92bbad33c30967d7975a0dd0b5ffb7c.png)
35. Create the transition like before from PlayerIdle to PlayerRunLeft and include the parameter "LeftKeyPress" as shown in previous steps. Also make sure to remove transition duration and exit time as previous.
![](https://i.gyazo.com/1a1d46331ef30667a93476b430240c7e.png)
36. Create the transitions from PlayerRunLeft to PlayerIdle and include the parameter "NoKeyPress". Also make sure to remove transition duration and exit time as previous.
![](https://i.gyazo.com/b30454008b4d1cb79c853fcbc9b89aa8.png)
37. Also create transitions between PlayerRunLeft and PlayerRunRight.
38. The transition to PlayerRunLeft from PlayerRunRight should include the parameter "LeftKeyPress" and the transition to PlayerRunRight from PlayerRunLeft should include the parameter "RightKeyPress."
39.  Make sure that for each transition has "HasExitTime" unchecked and no transition duration.
![](https://i.gyazo.com/4f902ea2c6ff8d7d17aea146d8f62e1b.png)
![](https://i.gyazo.com/e5f1b21ac34314fc5b55f7109da84257.png)
40. Now we can add the animations for jumping!
41. Now in the Sprites -> Player folder, drag the "jump" spritesheet onto the scene to get the jump animations.
42. Save it in Assets -> Animations under the name "PlayerJump."
43. This will create a PlayerJump animation and a "jump" animation controller.
![](https://i.gyazo.com/88b0071bd5119366edda30b7b5d9468e.png)
44. Return to the Animator window. Drag the PlayerJump animation into the PlayerAnimationController animation grid and delete the "jump_0" animation controller from the project folder and the hierarchy.
45. Place the PlayerJump state in the center of the triangle between PlayerIdle, PlayerRunRight and PlayerRunLeft.
![](https://i.gyazo.com/e33f3a6d9fbc2da27721fb3878a9ce8c.png)
46. Add transitions to PlayerJump from PlayerIdle, PlayerRunRight and PlayerRunLeft. Add them from PlayerJump back to those states as well.
![](https://i.gyazo.com/6cbe38d10fc9fdc35148452ca506ad39.png)
47. For all the transitions *to* PlayerJump, set Transition Duration to 0 and uncheck "Has Exit Time".
![](https://i.gyazo.com/5bb493c8fa0e99236e7dc2fb6b352ac7.png)
48. For all the transitions *from* PlayerJump, drag the Transition time handles to be from 0:00 to 0:10 and keep HasExitTime checked. This will ensure the player has enough time to complete the jump animation.
![](https://i.gyazo.com/a07400470afff131745ba5c825cf8e32.png)
49. Go to parameters, and add a Trigger called "SpaceKeyPress".
![](https://i.gyazo.com/de15a923e41ea6f7199243025cf3436a.png)
50. For all the transitions *to* PlayerJump, add the parameter "SpaceKeyPress."
![](https://i.gyazo.com/a138a350f121bdbfb121e1cee677b6fa.png)
51. For the transition from PlayerJump to PlayerRunLeft, add the parameter "LeftKeyPress". For the transition from PlayerJump to PlayerRunRight, add the parameter "RightKeyPress". For the transition from PlayerJump to Idle, add the parameter "NoKeyPress".
![](https://i.gyazo.com/b63e1eff1d9834f8eb1fd23fc118e408.png)
![](https://i.gyazo.com/516d546accb00ee136f05636d213c7a8.png)
![](https://i.gyazo.com/23e729b21a0fe74315fd589e484db4f1.png)
52. Now open up the CharacterController2DScript from Assets -> Scripts.
53. We need to add code to trigger the jump animation; Modify the code as follows:

In the Update method, change:
```cs
if (grounded)
{
	velocity.y = 0;

	if (Input.GetButtonDown("Jump")) 
            velocity.y = Mathf.Sqrt(2 * jumpHeight * Mathf.Abs(Physics2D.gravity.y));
}
```
to
```cs
if (grounded)
{
	velocity.y = 0;

	if (Input.GetButtonDown("Jump")) 
        {
                // Trigger the jump animation
                animator.SetTrigger("SpaceKeyPress");
                velocity.y = Mathf.Sqrt(2 * jumpHeight * Mathf.Abs(Physics2D.gravity.y));
        }
				
}
```

54. Save the code and now your character should be able to jump! Try it out by clicking the play button!
55. Next let's animate a turret.
56. Locate the turret sprite in Sprites -> Enemies -> Turret.
57. Since the turret spritesheet is set up a little differently, the steps to set it up are also different:
    * Select it, change the texture type to Sprite, and set the Filter Mode to Point.
    * Set the Sprite Mode to Multiple, and the Pixels Per Unit to 16.
    * Open the Sprite Editor to begin splicing it.
    * Click on the Slice menu.
    * Change the type to "Grid by cell count."
    * Set the Number of Columns to 6 and the Pivot to Bottom.
    * Click Slice and Apply then close out of the window.
![](https://i.gyazo.com/a88b1641ce160d787f2aa2ad5d074588.png)
58. Drag the now sliced turret spritesheet into the scene to create an animation.
59. Save the animation in Assets -> Animations as "Turret."
60. In the hierarchy for the scene, rename the new turret object in the hierarchy as "Turret" and drag it into the Prefabs folder.
![](https://i.gyazo.com/c214fadc0cad234e3d6099feff09b3b7.png)
61. Create a few of the turrets around the scene, preferably on building tops, by dragging them onto the scene from the Prefabs folder.
62. For the finishing touch, we'll create an animated banner!
63. Navigate to Assets -> Sprites -> Environment -> Animated Props and select the tilted-banner.
64. The banner is similar to the player sprites, so the steps from Step 5 apply:
    * Change the texture type to Sprite, and set the Filter Mode to Point.
    * Set the Sprite Mode to Multiple, and the Pixels Per Unit to 16.
    * Open the Sprite Editor to begin splicing it.
    * Open the Slice menu, change the type to automatic and the pivot to center, and click Slice.
    * Click apply and close out of the window.
![](https://i.gyazo.com/41677e203df1c972b2704fbbe6dedb01.png)
65. Drag the sprite into the scene to create an animation.
66. Save it in the animations folder and name it "Banner"
67. Rename the new banner object in the hierarchy as "Banner" and drag it into the Prefabs folder to make it a prefab.
68. If you zoom out of the scene, you'll be able to see multiple buildings. Create a few of the banners around the scene, probably on the sides of the buildings, by dragging them onto the scene from the Prefabs folder.
![](https://i.gyazo.com/1437e6c9cb9219a6845004bcc18f13b1.png)
69. Resize the banners to your liking by selecting them in the scene view and changing their x-y dimensions in the inspector, or by dragging the corners of the object in the scene view. 
70. Congratulations on completing the 2D Animation Demo! Feel free to implement more animations on your own. 😄 👍 

Credits:
* Sprites from [https://ansimuz.itch.io/warped-city](https://ansimuz.itch.io/warped-city) made by ansimuz.