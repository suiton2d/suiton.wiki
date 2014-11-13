### Scripting Basics
In N2D, you write your game's logic in javascript and attach it to a GameObject using a _Behavior_ component.

To get started, let's look at an example.

```java
function start(me) {
    me.getTransform().setRotation(90);
}

function update(me, dt) {
    me.getTransform().translate(2 * dt, 0);
}
```

The first thing that you may notice is that there are two functions declared, but neither of them are ever called. This is because scripting in N2D is done via callbacks. There are currently five callbacks that you can implement:
* **start** - Called exactly once at the start of the scene. Takes as its only argument a reference to the GameObject that the Behavior is attached to. This callback is used to perform any last-minute initialization.
* **update** - Called once per frame. This callback is where the bulk of your logic should reside. It takes as its arguments a reference to the GameObject that the Behavior is attached to and the elapsed time since the last frame.
* **finish** - Called exactly once at end of a scene. This should be used to perform any last-minute clean up. It takes as its only parameter a reference to the GameObject that the Behavior is attached to.
* **onCollisionBegin** - Called when either two RigidBody components or a RigidBody and a Collider component collide. It takes two parameters -- each is a reference to one of the members of the collision. This callback is not triggered each frame during a collision, but instead only once when the collision first begins.
* **onCollisionEnd** - Called when a collision event ends, this is the complement to _onCollisionBegin_ and will never occur without a _onCollisionBegin_ having occurred already. The parameters are identical to those of its complement. 

Although these callbacks are the only ones directly used by N2D, you can still create your own variables and functions as well.

So what exactly does the above script do, then?

First, when the scene is started, the GameObject that the Behavior component is attached to will have its rotation set to 90 degrees (Note that normally this would be done in the editor, but there is nothing stopping you from doing it in code as well). Then, every frame the associated GameObject will be moved to the right by 2 * dt units. In order to promote a similar experience across any device, it is preferable to multiply any value being used in a transformation by the delta time as a scaling factor. This allows the game to perform similarly on any machine, regardless of its performance capabilities.