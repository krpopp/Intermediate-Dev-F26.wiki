# Player
## Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="355" height="731" alt="Screenshot 2026-09-09 at 11 52 39 AM" src="https://github.com/user-attachments/assets/e70d5d59-fbac-4a07-991b-af9fe9b7385a" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Player Control**  is a script we wrote to manage input and movement. See the code file to see comments. <br /><br /> **Composite Shadow Caster 2D** is a built in component that takes all the individual shadow components of my children and makes one composite shape. <br /><br /> **Box Collider 2D** is a built in component that gives my player its "shape" for overlaps and collisions.  <br /><br /> **Rigidbody 2D** is a built in component that gives my game object physics properties. While we are not using physics in this project, a rigidbody is needed for detecting an overlap between hit boxes. (Though only one of the objects needs to actually have a rigidbody. In this game, only the player has a rigidbody.) <br /> I set the "Body Type" field to "Kinematic" so that the player can't be acted on by outside forces (ex: pushed). |

## Sprites
I keep all individual parts of my dragonfly in separate game objects which are all children of the "main" player game object.

This is so that if I want to visually manipulate my sprites (squash, stretch, rotate), the animation or code will not interfere with my movement code.

<img width="436" height="218" alt="playersprites" src="https://github.com/user-attachments/assets/9f489394-1657-4f95-873a-d570f8c9f052" />

# Frog
## Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="347" height="741" alt="Screenshot 2026-09-09 at 12 11 24 PM" src="https://github.com/user-attachments/assets/188941b0-0dac-4bb1-b214-2f6037b2ffbe" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | **Frog Control**  is a script I wrote to manage animation and audio. See the code file to see comments. <br /><br /> **Animator** is a built in component that manages all the frog's animation states <br /><br /> **Circle Collider 2D** is a built in component that gives my drog its "shape" for overlaps and collisions. I have it set to "Is Trigger" because there's no collision in this game, but animation and audio trigger when the player gets close (overlaps).  <br /><br /> **Audio Source** is a built in component that manages audio clips this game object can play. Think of it like a record player and individual audio clips are records that the player will run. I made sure to turn off "Play On Awake", otherwise if there's a record in my record player it'll autoplay! |
