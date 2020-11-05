# Objectives and Narration system
This is where I tell you all about the Objectives and Narration system.

## Description
The objectives and narration within the game work on two different mechanics.
Interactive objects that contain clues to puzzles, Decal materials that are used to put clues on the game world e.g put numbers and words on walls for players to find. The objectives is a gameobject monitor that projects the progress of the game to the player while he completes puzzles and progresses through the game.

### Contents
**Prefab status**: None

**Development Status**: Ready to use

* UI Camera
* UI Canvas
* Render texture

### How to use
To create your own puzzle follow these steps

1. Create a render texture.
2. Create a UI camera
3. Create a gameobject that uses the render texture
   1. Attach the render texture to the camera via ingame settings
   1. Adjust emissions to brighten up the object ingame.
5. Deploy puzzle into the game world.


### Screenshots

* Gameobject view and Unity Editor of all components

![Gaa](https://i.ibb.co/z5r9TJR/alarmdisplay.png)

### Future updates

* The current game is not so user-friendly, in the future this puzzle will be created as a prefab and all components as well so the designer and game programmers can simply drag and drop each component as they which.

* After the prefab stage is done, the next stage will be the create the puzzles on their individual screens with randomize difficulty levels. This will make it far easier to use the puzzles via the Unity tools sections. Designers and Programmers can simply click from the tool menu to create puzzle objects and difficulty. This will make the puzzles far less "mechanical" and require less manual modification and can be controlled through Unity editor.
