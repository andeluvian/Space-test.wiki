# Password puzzle.
This is where I tell you all about the Password puzzle.

## Dependency
A Password puzzle is a self-contained game from the main game. That said it is not depending on any external components to work.
It can work on its own as a standalone game.

### Contents
**Prefab status**: None

**Development Status**: Ready to be used

* Password puzzle script
* Puzzle script
* Puzzle controller script
* UI Canvas
* Password puzzle game object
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
   1. Create a password answer to the riddle
   1. Create two input fields for username and password input field 
   1. Attach a game object as a parent object to the canvases that will hold your scripts
   1. Change the tag of the object to interactive objects
4. Add the puzzle object (parent) to the puzzle script and puzzle controller
   1. Change the win mechanic and puzzle hierarchy
   1. Modify checks of previous puzzle
5. Deploy puzzle into the game world.


### Screenshots
* Password puzzle gameobject configuration

![gmae](https://i.ibb.co/b5WbFhq/passwordpuzzle.png)

* Ingame view of password puzzle

![PW](https://i.ibb.co/yqW0gj8/pwlogin.png)

* Puzzle hierarchy

![hier](https://i.ibb.co/RHjJbkb/pwhierarchy.png)

### Future updates

* The current game is not so user-friendly, in the future this puzzle will be created as a prefab and all components as well so the developers can simply drag and drop each component as they which.

* Like all puzzles this should be created on its own scene and have the scene manager load on trigger and randomize answers to the puzzles.

* Create clue objects that can be linked to the Keypad puzzle scene to load as clues in the main game.