# Player
### Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="355" height="731" alt="Screenshot 2026-09-09 at 11 52 39 AM" src="https://github.com/user-attachments/assets/e70d5d59-fbac-4a07-991b-af9fe9b7385a" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Player Control**  is a script we wrote to manage input and movement. See the code file to see comments. <br /><br /> **Composite Shadow Caster 2D** is a built in component that takes all the individual shadow components of my children and makes one composite shape. <br /><br /> **Box Collider 2D** is a built in component that gives my player its "shape" for overlaps and collisions.  <br /><br /> **Rigidbody 2D** is a built in component that gives my game object physics properties. While we are not using physics in this project, a rigidbody is needed for detecting an overlap between hit boxes. (Though only one of the objects needs to actually have a rigidbody. In this game, only the player has a rigidbody.) <br /> I set the "Body Type" field to "Kinematic" so that the player can't be acted on by outside forces (ex: pushed). |

### Sprites
I keep all individual parts of my dragonfly in separate game objects which are all children of the "main" player game object.

This is so that if I want to visually manipulate my sprites (squash, stretch, rotate), the animation or code will not interfere with my movement code.

<img width="436" height="218" alt="playersprites" src="https://github.com/user-attachments/assets/9f489394-1657-4f95-873a-d570f8c9f052" />

# Frog
### Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="347" height="741" alt="Screenshot 2026-09-09 at 12 11 24 PM" src="https://github.com/user-attachments/assets/188941b0-0dac-4bb1-b214-2f6037b2ffbe" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Frog Control**  is a script I wrote to manage animation and audio. See the code file to see comments. <br /><br /> **Animator** is a built in component that manages all the frog's animation states <br /><br /> **Circle Collider 2D** is a built in component that gives my drog its "shape" for overlaps and collisions. I have it set to "Is Trigger" because there's no collision in this game, but animation and audio trigger when the player gets close (overlaps).  <br /><br /> **Audio Source** is a built in component that manages audio clips this game object can play. Think of it like a record player and individual audio clips are records that the player will run. I made sure to turn off "Play On Awake", otherwise if there's a record in my record player it'll autoplay! |

### Animations
Animations are made up of two parts **Animators** and **Animation Clips**. Animators are the components that manage or run your animation clips. Animation clips are individual states of movement (ex: a walking animation vs a jumping animation would be different states). Both Animators and Animations are types of asset files.

<img width="562" height="346" alt="Screenshot 2026-09-09 at 12 23 10 PM" src="https://github.com/user-attachments/assets/ed940d49-64b1-4ad8-847b-510f01a79500" />

I set up the animation in the "Animation" tab (Window > Animation) while on my Frog object hit "Create". This made both my animator and animation clip. When I want to add a new animation to my frog, I can now click on the top left clip name and hit "Create New Clip".

<img width="692" height="312" alt="froganimation" src="https://github.com/user-attachments/assets/2b4b1b3e-8f8e-4d02-87ee-711f82acc593" />

There are a few ways to set up an animation clip. For my frame animation, I used **Record Mode** to "record" changes I make in the inspector. Each change makes a new key frame in my clip. (Note: Since this is a frame animation and my sprites are childed to my main frog object, I had to animate the _child_, not the parent.)

### Animator
Think of the Animator window as a state machine visualizer for now. Each animation clip is a state. Our frog only has two states: Idle (nothing) and Ribbit (a frame animation).

I set the default starting animation by right clicking on the clip and selecting "Set as Layer Default State". This makes sure that my frog doesn't automatically animate. I then made a transition from Idle to Ribbit and used a trigger condition to set when my animation should play. However! This does not actually make the animation fire - I still have to set that up in the code. See the Frog Control script for more detail.

The ribbit will only play when "doRibbit" fires from my Frog Control script. I also deselected "Has Exit Time", meaning that the Idle animation has no ending and thus the ribbit animation should play immediately. (ex: Say I have two more animations for jumping into the water and then swimming. "Has Exit Time" lets me set that the swimming animation shouldn't play until the jumping animation is done.

<img width="871" height="501" alt="frogstates" src="https://github.com/user-attachments/assets/0068b5c7-b6b4-4e13-ac44-a28243f7aa4c" />
