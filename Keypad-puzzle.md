# Keypad puzzle
This is where I tell you all about the Keypad puzzle.

## Dependency
A Keypad puzzle is a self-contained game from the main game. That said it is not depending on any external components to work.
It can work on its own as a standalone game.

### Contents
**Prefab status**: None

**Development Status**: Ready to be used

* Keypad puzzle script
* Puzzle script
* Puzzle controller script
* UI Canvas
* Cryptographic puzzle game object
* Puzzle camera

### Requirements
To add this minigame to a game it will require:

* A canvas to hold all the UI components of the game.
* A camera to project the puzzle.
* Puzzle system (controller and puzzle script)
* Interaction system
* A game object to be used as a trigger

### How to use
To create your own puzzle follow these steps

1. Create a game object in your game.
2. Add the following scripts puzzle, puzzle controller, intractable.
   1. Change the tag of the object to interactive objects
3. Create a UI canvas to host the UI elements required for the puzzle.
   1. Create as many Single-digit Text blocks as there are numbers on your keypad
   1. Create the text fields to contain the display information of pressed numbers.
   1. Create an exit button using a UI button.
   1. Create clear all input buttons using a UI button.
   1. Attach a game object as a parent object to the canvases that will hold your scripts
   1. Change the tag of the object to interactive objects
4. Add the puzzle object (parent) to the puzzle script and puzzle controller
   1. Change the win mechanic and puzzle hierarchy
   1. Modify checks of previous puzzle
5. Deploy puzzle into the game world.


### Screenshots

### Future updates

* The current game is not so user-friendly, in the future this puzzle will be created as a prefab and all components as well so the designer and game programmers can simply drag and drop each component as they which.

* After the prefab stage is done, the next stage will be the create the puzzles on their individual screens with randomize difficulty levels. This will make it far easier to use the puzzles via the Unity tools sections. Designers and Programmers can simply click from the tool menu to create puzzle objects and difficulty. This will make the puzzles far less "mechanical" and require less manual modification and can be controlled through Unity editor.
