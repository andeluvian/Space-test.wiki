# Alarm Puzzle
This is where I tell you all about the Alarm puzzle.

## Dependency
Alarm puzzle is dependent on a few things, puzzle script and controller as well as the primary game object that will trigger it.
The script itself is like a switchboard you can control objects to disable, hitboxes to be disabled, other objects to be triggered or trigger objects on delay.

### Contents
**Prefab status**: None

**Development Status**: Ready to use

* Puzzle script
* Puzzle controller script
* puzzle game object
* Alarm script


### Requirements
To add this minigame to a game it will require:

* Puzzle system (controller and puzzle script)
* Interaction system
* A game object to be used as a trigger

### How to use
To create your own puzzle follow these steps

1. Create a game object in your game.
2. Add the following scripts puzzle, puzzle controller, intractable.
   1. Change the tag of the object to interactive objects
5. Attach alarmscript to the game object
   1. If the alarm puzzle needs to togge game objects on and off this needs to be configured.
   1. To turn on / off objects add them to the turn off list. (this will activate visibility the entire object or disable it. It will simply remove the object without destroying it)
   1. To turn on / off objects on delay add them to the delay list. (this is for objects that you don't want to instantly turn on, if you want to add a small delay for some reason)
   1. To activate / disable add them to the list (activate/disable list will simply remove hitbox, this is to prevent players to interact with old puzzles that have been solved)
5. Deploy puzzle into the game world.
5. Deploy puzzle into the game world.


### Screenshots
* Alarmpuzzle gameobject trigger

![alarm](https://i.ibb.co/Z16gdmg/puzzleexample.png)

* Alarmpuzzle configuration

![config](https://i.ibb.co/55nbYf0/config.png)

### Future updates

* Make this alarm more developer-friendly.
* This is the only puzzle that requires minimal improvements, that said it doesn't mean it is perfect just that the improvements made will be on the logic and structure. This puzzle works almost as designed.

* Create a prefab for this.