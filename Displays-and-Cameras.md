# Objectives and Narration system
This is a section to describe cameras and displays


###Description

The security cameras ingame are built using render textures, ingame cameras that project onto these textures and the texture is attached to a game object.


### Contents
**Prefab status**: None

**Development Status**: Ready to use

* Camera object
* Render texture
* Gameobject

### How to use
To create your own puzzle follow these steps

1. Create a render texture.
2. Create a camera
3. Create a game object that uses the render texture.
   1. Attach the render texture to the camera via ingame settings.
   1. Adjust emissions to brighten up the object ingame.
5. Deploy puzzle into the game world.

### Screenshots

* Gameobject view and Unity Editor of all components

![](https://i.ibb.co/t2hdZD2/elevatorcam.png)


### Future updates

* Create prefabs for security cameras
* Currently this system works as intended but could always use improvements.