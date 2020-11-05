# Door system
This is where I tell you all about the Door system.

## Description
Doors and switches in the escape room game work in a very simple way, there is a gameobject that will act as a switch and when the player interacts with it the switch will trigger a animation that is attached to door gameobject

### Contents
**Prefab status**: Partially

**Development Status**: Ready to use

* Door gameobject
* Switch gameobject
* Door animation and states
* Switch script
* Door script


### Requirements
To add this minigame to a game it will require:

* A gameobject to be the door
* A gameobject to be the switch
* Door script 
* Interaction system
* Switch script

### How to use
To create your own puzzle follow these steps

1. Create a gameobject in your game to be a door.
   1. Attach door controller
2. Create a gameobject in your game to be a switch
   1. Attach switch script
       1. Change active and inactive materials for switch
   1. Attach door controller script
   1. Attach interactable script
   1. Change tag to interactiveobject
3. Create animationset for door
   1. Create bool trigger for animations
4. Deploy puzzle into the game world.


### Screenshots
* Switch object Unity editor view.

![switch](https://i.ibb.co/SVF9sdq/switch.png)

* Door object Unity editor view.

![ddd](https://i.ibb.co/D76D8mr/doorview.png)

* Door animation view

![aa](https://i.ibb.co/ZdCZvpR/dooranimation.png)

### Future updates

* The current door and switch system works, but it is not perfect.
* Prefabs need to be modified for different doors and different switches