# interaction system
This is where I tell you all about the interaction system.

## Dependency
A cryptographic puzzle is a self-contained game from the main game. That said it is not depending on any external components to work.
It can work on its own as a standalone game.

### How it works

The interaction system uses the player camera to shoot a ray at a desired distance to check the property of the target object.
Target objects are handled by tags and depending on the tag of the object the interaction system will allow the player to perform specific actions.
Each component that is interactable will require a hitbox and a tag. If the player wants to perform specific tasks it needs a specific action script that performs the desired action. All interactions are handled by the interaction handler which is a simple interface that takes the commands from the player to the object or from a gameobject to another gameobject.

### Contents
**Prefab status**: None

**Development Status**: Ready to use

* Interactables (gameobject to interact)
* Interaction controller (player object)
* Interaction handler
* First person camera (player)

### Requirements
To add this minigame to a game it will require:

* A canvas to hold all the UI components of the game.
* A camera to project the puzzle.
* Puzzle system (controller and puzzle script)
* Interaction system
* A game object to be used as a trigger

### How to use
To create your own puzzle follow these steps

1. Attach the interaction controller to the player and select the player camera for the script.
2. Create a gameobject with a hitbox.
   1. Attach the interactables script to the gameobject.
   1. Change the gameobject tag to interactiveobject.
3. Add a debug message to the Interactable message.
4. Increase the number of objects with actions from 0 to 1
   1. Drag and drop the gameobject into the field so that it is active.
5. Start game and try to interact with the object using 'E' key.
6. Console will print out the debug message.


### Screenshots

* PlayerObject with camera added to the Controller script

![Playerobject with controller script](https://i.ibb.co/WxkdBD8/playerobject.png)

* Test object with Interactables script and interactiveobject tag created

![TestObject](https://i.ibb.co/WkxZKDK/cubeobject.png)

### Future updates

* The current interaction system is not user friendly and needs to be reconstructed so that player input keys can be assigned through an outside file.
* The current system also needs to be redesigned so that each component has a clear purpose, at the moment the current system overlaps too much with other systems
* The interaction handler should be split up or made it easier to use currently it has too much in one so it makes things too heavy.
