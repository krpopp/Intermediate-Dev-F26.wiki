## Prompt
Program the logic for a Sokoban game! Your goal is to create a test environment that can successfully leverage each block’s unique behavior, without editing the provided scripts.

## Restrictions
* You may _not_ edit the provided scripts.
* You may _not_ remove my scripts from the provided block prefabs.
* You may extend my classes and request scope changes from me.
* You cannot use any physics-based events or Unity features (collision, triggers, raycasting, etc.) outside of what's already in the provided project.

## Requirements
* GAME CLUB: Play 2 Sokoban or Sokoban-likes from the provided list.
* 3 Sokoban puzzle levels
* Game design
   * At least one of the provided block prefabs are used at least once in your levels
   * At least one new block type whose class is extended from the existing block code base
   * Win/lose states
      * There must be a way to solve each level. Solving the puzzle triggers a win sequence and loads the next scene when prompted.
      * There must be a way to lose each level. This could be as robust as detecting when the puzzle is unsolvable or as simple as allowing the player to restart the level at any time or something else.
* Visuals
   * Replace all models with something from [Kenney.nl](https://kenney.nl/assets/category:3D)
      * You may create 2D assets
      * You may NOT create new 3D assets
      * You may use 3D primitive shapes
   * Levels must be clearly lit, including in the build
* Audio
   * Audio triggers when appropriate (when a block is pushed, puzzle is solved, etc.)

## Submission
### For milestone 1, October 28 
* GAME CLUB: Play two of the following Sokoban or Sokoban-likes.
  * Post a screenshot of your end state in each game and a few sentences analyzing the puzzle design in #game-club on Discord
  * Choose two: [Stephen's Sausage Roll](https://store.steampowered.com/app/353540/Stephens_Sausage_Roll/) (in GC library), [Make New Way](https://yuji-ap.itch.io/make-new-way) (free on itch), [Mole Mole](https://adamatomic.itch.io/mole-mole) (free on itch), [Baba Is You](https://store.steampowered.com/app/736260/Baba_Is_You/) (in GC library)
* Have your prototype pushed to the class Sokoban repo in a folder with your name. Showcase your prototype in class.

### For milestone 2, November 4
* Create a short GIF of your game and post it in #sokoban on Discord; no itch page
* Have pushed your final game to the class Sokoban repo
* Give me:
  * A short (150 to 200 words) devlog about your intentions for this project, what you learned, and how well you think you did

## Rubric
| Category  | Points| Graded|
| ------------- | ------------- | ------------- |
| Game Club  | 10  | P/F  |
| Milestone Showcase  | 5  | P/F  |
| 3 puzzles  | 12 (4 points each)  | P/F  |
| One provided block is used  | 5  | P/F |
| Full game loop  | 13  | P/F  |
| Win/lose states  | 15  | P/F  |
| All new visuals  | 10  | P/F  |
| Functional lighting  | 5  | P/F  |
| Audio | 5  | P/F  |
| Puzzle design  | 10  | Qualitative |
| Conveyance | 10  | Qualitative |