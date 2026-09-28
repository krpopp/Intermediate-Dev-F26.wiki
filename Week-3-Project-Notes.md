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


