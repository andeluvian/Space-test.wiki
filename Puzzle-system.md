
# Puzzle system.
This is where I tell you all about the Puzzle system.

## Dependency
A Puzzle system is dependant on the interaction handler to allow players to communicate with the puzzle system.


### Contents
**Prefab status**: None

**Development Status**: Ready to use

* Puzzle script
* Puzzle controller script


### Requirements
To add a puzzle to a game it will require:

* An interactive object or two.
* A camera to project the puzzle (if an external puzzle is used).
* Puzzle controller on a parent gameobject.
* Puzzle script on the puzzle object
* A minigame / puzzle script.

### How to use
To create your own puzzle follow these steps

1. Create a game object in your game.
2. Add the following scripts to the game object puzzle, puzzle controller, intractable.
   1. Change the tag of the object to interactive objects
   1. Increase interactive object count from 0 to 1.
4. In puzzle controller drag the current puzzle script as the previous script. This creates the first puzzle in the chain. The next puzzle is not mandatory.
5. Attach a puzzle that needs to be completed for the Puzzle script to trigger
6. Test the puzzle with the interaction system if everything is working.


### Screenshots

* Example Puzzle: Alarm puzzle configurations

![Example](https://i.ibb.co/Z16gdmg/puzzleexample.png)


### Future updates

* Puzzle system components require specific prefabs to be more useful. Current setup requires developers to create puzzles from 0 and can lead to misclicks and incorrect setup.
* Puzzle script and Puzzle controller need to be defined currently they are very hardcoded and need to be made more robust and flexible.
* Next iteration of the Puzzle system will be more user friendly.