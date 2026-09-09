# Player

## Components 
| Player Component Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="355" height="731" alt="Screenshot 2026-09-09 at 11 52 39 AM" src="https://github.com/user-attachments/assets/e70d5d59-fbac-4a07-991b-af9fe9b7385a" />⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  | <div style="width:20px"> **Player Control**  is a script we wrote to manage input and movement. See the code file to see comments. <br /><br /> **Composite Shadow Caster 2D** is a built in component that takes all the individual shadow components of my children and makes one composite shape. <br /><br /> **Box Collider 2D** is a built in component that gives my player its "shape" for overlaps and collisions.  <br /><br /> **Rigidbody 2D** is a built in component that gives my game object physics properties. While we are not using physics in this project, a rigidbody is needed for detecting an overlap between hit boxes. (Though only one of the objects needs to actually have a rigidbody. In this game, only the player has a rigidbody.) <br /> I set the "Body Type" field to "Kinematic" so that the player can't be acted on by outside forces (ex: pushed). </div> |

## Sprites
I keep all individual parts of my dragonfly in separate game objects which are all children of the "main" player game object.

This is so that if I want to visually manipulate my sprites (squash, stretch, rotate), the animation or code will not interfere with my movement code.

<img width="436" height="218" alt="playersprites" src="https://github.com/user-attachments/assets/9f489394-1657-4f95-873a-d570f8c9f052" />

