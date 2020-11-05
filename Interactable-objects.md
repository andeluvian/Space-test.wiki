# Interaction objects
This is where I tell you all about the interaction objects.

## Dependency
The interactive objects are dependant on interactables script, interactiveobject tag, and a hitbox.
Without these dependencies, the interactive object will not communicate with the player.

### Contents
**Prefab status**: None


### Requirements
* gameobject
* interactiveObject tag
* hitbox
* interactables script


### How to use
To create an interactive object.

1. Create a gameObject from Unity editor.
   1. Add a hitbox if there isn't one already.
   1. Change tag to interactiveObject.
   1. Add interactables script to the object.
   1. Increase interactive object count from 0 to 1.
   1. Attach the current gameobject to the field.
5. Test with debug message or with Puzzle script


### Screenshots
![Testobject](https://i.ibb.co/tqmgCZC/cubeobject.png)
### Future updates

* Create empty prefabs or prefabs of simple interactive objects.
* Currently developers need to create everything from 0. This means all developers are required to know the system by heart and it is not user friendly.