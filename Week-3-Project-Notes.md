# Accessing Components in Code
The most important thing to take from this assignment is how we're using and changing our game objects' components in our scripts. Here are a couple of examples to (hopefully!) help explain what's happening.

### GetComponent
Whenever I call GetComponent by itself, I'm trying to get a reference to the component of that type that's attached to the same game object the script is on. So, on the ball:
<img width="1298" height="785" alt="getcom" src="https://github.com/user-attachments/assets/6ea972b3-e19e-4832-9f96-7856a37810df" />

This allows me to change the values or call functions from that RigidBody2D on the ball:
<img width="1298" height="479" alt="change" src="https://github.com/user-attachments/assets/407d0000-06cd-4c2d-b445-194bb7fe0521" />

### From the Inspector
Sometimes, a component is on another GameObject, but we still need to do something to it. For example, the game's scoring currently runs from the ball object. However, the score text has to be on a different object in the canvas. How can I set the score, visually, when the text component is not on the ball?

For now, I've been declaring public variables and setting the variable to object that has that component from the inspector:
<img width="1009" height="928" alt="text" src="https://github.com/user-attachments/assets/fcc84ab8-cf5d-4bbf-b2cf-bc36ac919a4b" />

When I access that variable component in script, I'm literally changing its values:
<img width="1298" height="671" alt="texttoo" src="https://github.com/user-attachments/assets/aa444088-636e-4086-bc18-1969bf0665e2" />


# Ball
### Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
|<img width="501" height="820" alt="Screenshot 2026-09-28 at 8 48 37 AM" src="https://github.com/user-attachments/assets/033100fa-b8c2-4be4-8bc8-c7a895415bc0" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Circle Collider**  is the ball's hit box. <br /><br /> **Rigidbody 2D** gives the ball physical properties. <br /><br /> **Ball Control** is the script I wrote that actually governs how the ball works: <br /><br /> _Press Max_ is the maximum time the player can hold down the launch button to build power. <br /> _The five colors_ are what the sprite's tint will change to when hitting certain bumpers. <br /> _Color points_ is how many points a color-related bumper is worth. <br /> _Launch multiplier, bumper multiplier, and wall multiplier_ all control how much force the ball will bounce with. <br /> _Score text_ is the text component that'll show my score on the screen. I click and dragged the text object to this field to set it. <br /> _Start Block_ is the game object that will block the player in the launch bay; I also click and dragged this into the field. <br /><br /> Not in the screenshot: Transform component, Sprite Renderer component. |

### "Click and Drag"
When I say that I click and dragged something in the Ball Control script, I mean that I literally took something from the Hierarchy and took it to the appropriate field in the Inspector. 

This is what it looks like in code, declaring a public TMP_Text variable:<br />
<img width="468" height="130" alt="Screenshot 2026-09-28 at 8 57 44 AM" src="https://github.com/user-attachments/assets/3b4c8bda-3528-4496-aeff-255e2263c470" />

So that I can do this in the inspector, bringing over a TMP_Text component:<br /> 
<img width="868" height="485" alt="clickndrag" src="https://github.com/user-attachments/assets/eea6b9e3-e8e4-40b9-96bb-0a41b4a6c7bd" />

# Flipper
### Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="378" height="1124" alt="Screenshot 2026-09-28 at 9 00 05 AM" src="https://github.com/user-attachments/assets/be7e6fa4-6830-4856-857e-dc01b6a9bb18" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Flipper Control** is the script I wrote to make the flippers flip.<br /><br />_Action Name_ is a string that will take the label I gave to controlling each flipper in the input system.<br />Flip multiplier controls how much force the flipper should add to the ball. <br /><br /> **Polygon Collider**  is the flipper's hit box. By default, this will try to create a hit box that is fit to my flipper's irregular shape. I adjusted it to make it a little less processing intensive. <br /><br /> **Rigidbody 2D** gives the flipper physical properties. <br /><br /> **Hinge Joint** is the joint that attaches the flipper to an anchored position in the game world.<br />I changed the anchor position to be on the thick area where I would want the flipper to turn from. Be careful not to get the anchor confused with the object's origin point.<br />I also set the limits to be between -20 and 31.6 degrees. If you're using torque to push your flipper, make sure your limits are within 360 degrees, otherwise your flipper will spin. |

# "New" Input System
I set up the three inputs needed for this game in the InputSystem_Actions asset, which you can find in the Settings folder:
<img width="738" height="611" alt="Screenshot 2026-09-28 at 9 30 57 AM" src="https://github.com/user-attachments/assets/0e0664cc-dc4f-4aa1-89ad-98d72e115e3d" />

I created a new action - this is like a category that'll contain different inputs. All inputs in that category will trigger the action:<br />
<img width="720" height="564" alt="input" src="https://github.com/user-attachments/assets/50e3a365-22a1-46f0-8685-27dac7f4c44e" />

In code, I need to use the "using UnityEngine.InputSystem" namespace in order to access my input actions. I also declare an InputAction variable to refer to that action:<br />
<img width="532" height="195" alt="Screenshot 2026-09-28 at 9 35 04 AM" src="https://github.com/user-attachments/assets/2172fd7a-0cf8-4e60-abba-d9230077b7a6" />

I set that variable by accessing the action name (for the flipper, I used a string variable so I can set the name in the inspector and not have to have separate scripts for each flipper):
<img width="821" height="239" alt="Screenshot 2026-09-28 at 9 36 27 AM" src="https://github.com/user-attachments/assets/b9a52571-79ae-44c6-801a-ee49820e70bc" />

I can then check if the flipper input is pressed:
<img width="563" height="215" alt="Screenshot 2026-09-28 at 9 36 32 AM" src="https://github.com/user-attachments/assets/65d215f1-3cde-4411-8741-defb338045a8" />

# Canvas and UI
In Unity, UI is contained within a canvas. The canvas manages how we want the UI to scale. For now, we want the UI to act like a HUD, as if it's glued to the screen.

To get this kind of scaling, we need to set:
* Render mode to "Screen Space - Camera". This sets the UI to scale based on the camera's size.
* Render camera to the Main Camera. In theory, a game could have multiple cameras, so we want to specify which one to scale based on.
* UI scale mode to scale with screen size.

<img width="500" height="903" alt="canvas" src="https://github.com/user-attachments/assets/e279557f-c022-4510-bec4-5e9905f93a47" />





