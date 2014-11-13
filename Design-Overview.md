N2D is built on top of [libgdx](http://libgdx.badlogicgames.com/), a high-level, cross-platform game development library written in Java. The use of libgdx allows us to not worry about the low level implementation of things such as rendering, sound playback, input management, etc… and instead focus on building the engine itself. Users will use a WYSIWYG interface written in java for creating their game worlds and managing their assets. The use of the java programming language means that we only need to maintain one code base and can deploy to all three of the target operating systems (PC, Mac, Linux, Android, iOS). To create their games logic, developers can use the javascript language. 

Various SDKs, such as the Android SDK and the OUYA ODK will also be used for their respective platform specific features.

### Component-Based Entity System
A robust CBES serves as the core of N2D. Each N2D project is composed of multiple _scenes_. A scene can be thought of as a single level, or zone in your game. A scene contains a list of _GameObjects_. GameObjects are the heart of N2D's CBES. Anything that has an existence in a scene is a GameObject. By themselves, GameObjects are no more than an empty shell that has a position, scale, and rotation. They do nothing, and are nothing. In order to give a GameObject functionality, we need to give it a list of _components_. A GameObject is defined by its components. Think of a computer. A computer has a motherboard, CPU, a storage drive, some RAM, a video card, probably an optical drive, etc... All of these components help define a modern computer. If you take away some of these components, it can no longer be defined as a computer. That is the philosophy behind a CBES.

N2D uses components for things such as rendering, audio playback, behavioral scripting, etc... Unlike many CBES, N2D has a predefined set of components to choose from, and relies on one of those components, the _Behavior_ component, to provide custom game logic and functionality.

The final piece to N2D's CBES is the concept of _layers_. Since a GameObject is updated by simply updating all of its components in turn, we need some means of forcing some order. It can be cumbersome to keep track of what component is added to what GameObject and in what order, so we use layers to organize our scene. A layer is just a collection of GameObjects and a given z-order. When a scene is updated, it updates its layers in order, from the layer with the lowest z order, to the layer with the highest z order. For example, if you had a scene with 2 layers, the first at z1, and the second at z2, and each layer had one GameObject with some form of a rendering component (We'll get to that later), then the object in z1 would be rendered before the object in z2, no matter what order they were added to the scene. This means that if both objects were rendered at the same spot, the object in z1 would be rendered underneath the object at z2. Convenient, eh? It should also be noted that GameObjects can themselves be children of other GameObjects. When a GameObject is transformed, all of its children are also transformed by the same delta. This allows for GameObject _groups_. An example of when this might be useful is if you had a multi-part player character, whose head was a separate entity from its body. Without GameObject groups, you would have to manually move the body, then manually move the head separately. If you made a parent GameObject called "Player" and made two more GameObjects, "Body" and "Head" and made them children of "Parent", then you could just move them to their initial positions, and update "Parent's" position to move everything as a group.

N2D's CBES is extremely flexible, yet concise and simple to understand. In the end, it is a giant tree looking something like this:

![Example Scene Graph](http://i60.tinypic.com/j93ot0.png)

This tree is known as a _scene graph_.

If you notice, some of the nodes in the example scene graph above have the same name. This is because the name of each node **must only be unique for its parent node**. The only exception to this is that All GameObjects, regardless of their parent, must have a name unique to their **Layer**.

N2D's CBES is relatively simple, but can take some time getting used to, especially if you are coming from a more traditional OOP background, but once you master it, the possibilities are endless, and the paths to get there are shorter.

### The game loop
When a scene is entered, the scene graph is traversed, calling the _start()_ method for each node. This event happens exactly once at the beginning of each scene, so if the scene is changed, it will happen again for the new scene. If the game only has one scene, then it will only happen once the entire game. This event is used to further initialize components. After the start phase, main execution of the scene begins. For the duration of the scene, the game loop will repeatedly updated the scene graph (by updating each of the nodes, recursively) and then render the scene graph (by rendering any nodes that contain a _Renderable_ component. After all components are rendered, the last step in the game loop executes--physics integration. Physics integration is handled by Box2D, so all we need to do is step the physics and Box2D will take care of the rest. After a scene is exited (For example, when the scene is changed), the _finish()_ callback is called for all Components in the scene. This allows us to take care of any last minute cleanup before leaving the scene. In pseudo code, this would look something like:

```
start()
while in scene:
    update()
    draw()
    integrate()
end
finish()
```

### Assets and asset loading

Out of the box, N2D features support for 3 basic asset types:

* **Images** - These can be static sprites, sprite sheets, tile maps, etc...
* **Audio** - N2D has audio support for WAV, MP3, and OGG audio files.
* **Scripts** - N2D uses javascript files for game logic.

Because these assets can be rather large in size, and there can be no guarantee on the number of assets either, they can't just all be loaded into memory at once. Instead, assets are loaded on a scene-by-scene basis. Whenever a game starts, the assets for the first scene are loaded into memory. Then, whenever the scene is to be changed, first, the current scene's assets are unloaded from memory. Then the current scene index is updated in the _SceneManager_. Lastly, the new scene's assets are loaded into memory. Once the new assets are loaded, the scene begins execution.