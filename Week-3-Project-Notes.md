# Ball
### Components 
| Screenshot⠀| ? |
|  ------------- | ------------- |
| <img width="517" height="1066" alt="Screenshot 2026-09-28 at 8 45 36 AM" src="https://github.com/user-attachments/assets/fc955c59-7e70-447a-88e9-3abb987ab03f" />
         | **Player Control**  is a script we wrote to manage input and movement. See the code file to see comments. <br /><br /> **Composite Shadow Caster 2D** is a built in component that takes all the individual shadow components of my children and makes one composite shape. <br /><br /> **Box Collider 2D** is a built in component that gives my player its "shape" for overlaps and collisions.  <br /><br /> **Rigidbody 2D** is a built in component that gives my game object physics properties. While we are not using physics in this project, a rigidbody is needed for detecting an overlap between hit boxes. (Though only one of the objects needs to actually have a rigidbody. In this game, only the player has a rigidbody.) <br /> I set the "Body Type" field to "Kinematic" so that the player can't be acted on by outside forces (ex: pushed). |
